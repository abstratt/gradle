# Migration Notes — Gradle 9 → 10 Provider API (pair `g94-to-PAPI-20260204`)

## Scope: build logic only

This repository **is** `gradle/gradle` — the Gradle build tool itself. That makes the
normal "migrate the whole tree" rule inapplicable, so task 06 was scoped deliberately:

- **In scope** — the build logic that the preview Provider-API distribution actually
  executes: `build-logic/`, `build-logic-commons/`, `build-logic-settings/`, the
  convention/precompiled-script plugins they contain, and the project `*.gradle.kts`
  build scripts. (There is no `buildSrc/` in this repo.)
- **Out of scope** — Gradle's own **production and test source** under `subprojects/**`
  and `platforms/**` (`src/{main,test,integTest,testFixtures,crossVersionTest,...}`).
  This code *defines* the Gradle API types and compiles against sibling modules in the
  same source tree at the same version — **not** against the wrapper's preview
  distribution. Rewriting its scanner hits (mostly `java.util` collection `.remove()`,
  `File.getName()`, internal fields, and other false positives) would corrupt Gradle's
  implementation and break compilation, for no benefit.

The scanner, run over the whole tree, therefore reports ~1.6k Cat-A and ~9.5k Cat-B hits;
**~1180 CONFIRMED Cat-A and the overwhelming majority of all hits land in out-of-scope
production/test source** and are intentionally not migrated. Only ~24 CONFIRMED hits fall
in build logic, and they are handled below. This scoping was reviewed and confirmed before
task 06 ran.

> Consequence for the task-05 audit: the literal whole-tree audits (zero CONFIRMED Cat-A/B
> anywhere; every flagged file referenced here) cannot pass for `gradle/gradle` under
> build-logic-only scope, because thousands of out-of-scope production files remain flagged.
> Within build logic, zero CONFIRMED **Cat-A** remain and the two residual CONFIRMED **Cat-B**
> are documented false positives (below).

## Applied rewrites (build logic)

Mechanical Cat-A rewrites applied by `apply_migrations.py build-logic`:

- `build-logic/.../docs/GradleJavadocsPlugin.java`
  - `task.setTitle(...)` → `task.getTitle().set(...)` (Javadoc.title, scalar)
  - `options.setEncoding/setDocEncoding/setCharSet(...)` → `options.getX().set(...)` (Javadoc options, scalar)
  - `task.setDestinationDir(...)` → `task.getDestinationDir().set(...)` (Javadoc.destinationDir, dir)
- `build-logic/.../performance/reporter/PerformanceReporter.groovy`
  - `spec.setClasspath(classpath)` → `spec.getClasspath().setFrom(classpath)` (JavaExecSpec.classpath, file_collection)

Hand-applied rewrites (deferred by the tool as multi-line / ambiguous-multi-match / Cat-B / Groovy assignment):

- `build-logic/.../docs/GradleJavadocsPlugin.java`
  - L102 `options.setHeader(<multiline>)` → `options.getHeader().set(<multiline>)` (MinimalJavadocOptions.header, scalar)
  - L150 `task.setClasspath(extension.getClasspath())` → `task.getClasspath().setFrom(...)` (Javadoc.classpath, file_collection)
  - L169 `task.setClasspath(layout.files())` → `task.getClasspath().setFrom(...)` (Checkstyle.classpath, file_collection)
  - L170 `new File(checkstyle.getReportsDir(), ...)` → `new File(checkstyle.getReportsDir().get().getAsFile(), ...)`
    (CodeQualityExtension.reportsDir is now a DirectoryProperty; resolve to File for the legacy ctor)
- `build-logic/.../performance/reporter/PerformanceReporter.groovy`
  - L69 `spec.debug = x` → `spec.getDebug().set(x)` (JavaForkOptions.debug, boolean; Groovy setter removed)
  - L82 `spec.ignoreExitValue = true` → `spec.getIgnoreExitValue().set(true)` (BaseExecSpec.ignoreExitValue, boolean)

## Deferred to task 07 — Kotlin DSL `prop = value` assignments (Cat-D, in build logic)

These survive in Kotlin via the `org.gradle.kotlin.dsl` assign operator; per the migration
guidance they are left as-is here, and the `import org.gradle.kotlin.dsl.*` is added in
task 07 only where the compiler reports `Unresolved reference 'assign'` (as already seen for
`build-logic-settings/.../BuildEnvironmentService.kt` during the task-04 distribution swap).

- `build-logic/integration-testing/.../shared-configuration.kt:192` — `classpath = sourceSet.runtimeClasspath`
- `build-logic/jvm/.../propagated-env-variables.kt:114` — `environment = makePropagatedEnvironment()`
- `build-logic/performance-testing/.../PerformanceTestPlugin.kt:216,230` — `mainClass = "..."`
- `build-logic/performance-testing/.../PerformanceTestPlugin.kt:249,453` — `testClassesDirs = ...`
- `build-logic/performance-testing/.../PerformanceTestPlugin.kt:250,454` — `classpath = ...`
- `build-logic/performance-testing/.../PerformanceTestPlugin.kt:251,468` — `maxParallelForks = 1`

## Residual false positives (build logic) — examined, intentionally not rewritten

### `getX()` on non-Gradle receivers (Cat-B, import-confirmed but receiver is not a migrated type)
The scanner marks a hit CONFIRMED when the file *imports* a migrated type, even when the
actual receiver is something else. All of these resolve via the receiver-type ladder to a
non-Gradle type:

- `GradleJavadocsPlugin.java:94` — `project.getVersion()` is `Project.getVersion()` (returns `Object`, not a migrated lazy property); used in string concatenation.
- `GradleJavadocsPlugin.java:151` — `extension.getClasspath()` is on the build's custom `GradleDocumentationExtension` (returns `ConfigurableFileCollection`); flows into `setFrom(...)`.
- Pervasive `*.getName()` → flagged as `IvyArtifact.name`, but receivers are `java.io.File`, `javassist`/`japicmp` `JApiMethod`, and the build's own `ClassMetaData`/`MethodMetaData`/`PropertyMetaData`/`TypeMetaData` model classes (`build-logic/documentation/.../dsl/source/model/**`, `.../links/**`, `binarycompatibility/**`).
- Pervasive `*.getType()`/`*.getPath()`/`*.getPackageName()`/`*.getDisplayName()`/`*.getVersion()` → flagged as `IvyArtifact`/`InitBuild`/`EarModule`/`PluginDeclaration`/`MavenPublication`, but receivers are JDK types (`URI`, `File`), the doc-model classes above, and `ValueSource`/`Named` override declarations (`getDisplayName()`/`getName()` overrides in `BuildTimestamp*ValueSource.kt`, `DistributionTest.kt`, `CiEnvironmentProvider.kt`).
- `project.getConfigurations()` → flagged as `AbstractDependencyReportTask.configurations`; the receiver is `Project`, returning a `ConfigurationContainer` (not the report task's property).

### Non-Gradle setters / helpers (Cat-A, false positives)
- `GradleStartScriptGenerator.kt:83-90` — `generator.setApplicationName/setOptsEnvironmentVar/setClasspath/setDefaultJvmOpts`: `generator` is the internal `org.gradle.api.internal.plugins.StartScriptGenerator` utility, **not** the lazy `CreateStartScripts` task.
- `gradlebuild.performance-templates.gradle:400,414` — `setParallel(projectDirectory, true)` is a 2-arg local helper method, not a `TestNGOptions.parallel` property setter.

### Groovy `+=` / `<<` on local collections (Cat-C, false positives)
- `AbstractProjectGeneratorTask.groovy:246-266` — `args += ...`: `args` is a local `def args = [:]` (plain Groovy `Map`).
- `NativeProjectWithDepsGeneratorTask.groovy:214-249` — `includes << ...`: `includes` is a local `def includes = []` (plain Groovy `List`).

## Out-of-scope DSL Cat-C hits (not build logic)
The 23 Cat-C hits in `.gradle`/`.gradle.kts` files are all outside gradle's own build logic:
- `platforms/documentation/docs/src/snippets/**/groovy/build.gradle` — documentation example projects (test fixtures run by integration tests against their own Gradle, not the preview wrapper).
- `platforms/jvm/language-groovy/src/testFixtures/resources/**/build.gradle` — compiler integration-test fixture resources.
- `platforms/enterprise/enterprise-plugin-performance/build.gradle.kts:85` — `jvmArgumentProviders += ...`; Kotlin DSL `+=` survives via `org.gradle.kotlin.dsl` operators (left unchanged per the migration rules).
