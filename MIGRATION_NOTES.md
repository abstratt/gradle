# Migration Notes

Curated analysis of `scan_usages.py` hits for distro pair `g951-to-PAPI-20260609`.

## Scope decision: this repository is `gradle/gradle` itself

`abstratt/gradle` is a fork of `gradle/gradle` — the source of the very Provider API
being renamed. That makes it different from a normal consumer repo, so the scan must be
read with the consumer/implementation split in mind:

- **build-logic / build-logic-commons / build-logic-settings** convention plugins apply
  `kotlin-dsl` / use `gradleApi()`, so they compile against the **daemon's preview
  distribution** (the renamed API). These are real API *consumers* and are in scope.
- **Build scripts** (`platforms/**/build.gradle.kts`) are daemon-evaluated and in scope.
- **Product source** under `platforms/**` and `subprojects/**` (e.g.
  `platforms/software/testing-base/.../DefaultTestLogging.java`) depends only on sibling
  `projects.*` — the **in-repo API with the old names** — never `gradleApi()`. It compiles
  against itself and is the *implementation* of the renamed API. It must **not** be migrated;
  rewriting it would desync it from the in-repo type definitions it compiles against. The
  ~2800 scanner hits under `platforms/`/`subprojects/` `.java`/`.kt`/`.groovy` files (776
  `[CONFIRMED]`) are therefore all out of scope.
- Doc-snippet and test-fixture `.gradle` scripts (`**/src/snippets/**`,
  `**/src/testFixtures/resources/**`, `**/src/integTest/resources/**`, `**/src/templates/**`)
  are inert sample/fixture data, not compiled by the Gradle build — out of scope.

The audit in step 5 was run **scoped to in-scope files** (see commit message). Every in-scope
flagged file is accounted for below.

## In-scope result

`apply_migrations.py` auto-applied **0** rewrites: there are no safe single-match Cat-A
sites. Every `[CONFIRMED]`/`[unconfirmed]` Cat-A/B/C hit in the in-scope files is a false
positive (the scanner matched a property *name* to an unrelated Gradle class, but the actual
receiver is not a migrated Gradle type). The genuine breakages in this repo are `prop = value`
assignments and other patterns the scanner cannot see by regex (its documented blind spot) and
are handled against the compiler in tasks 07/08.

### Cat-B false positives — receiver is `java.io.File` (JDK `File.getName()`, not Gradle)

- `documentation/.../DecorateReleaseNotes.java:95` — `destinationFile.getName()`
- `documentation/.../FindBrokenInternalLinks.java:109,175,242,255,280` — `file/sourceFile/currentFile.getName()`
- `documentation/.../GenerateDocInfo.java:64` — `adocFile.getName()`
- `documentation/.../GradleJavadocsPlugin.java:146,184` — `f.getName()` / `file.getName()` over a `FileTree`/`File`
- `documentation/.../GradleKotlinDslRuntimeGeneratedSources.java:108` — `file.getName()`
- `documentation/.../GradleBuildDocumentationPlugin.java:76` — `dir.getAsFile().getName()` (`File`)
- `documentation/.../Docbook2Xhtml.groovy:118` — `fvd.getFile().getName()` (`FileVisitDetails.getFile()` → `File`); also matched `PublicationArtifact.file` falsely
- `binary-compatibility/.../ExtractGradleApiInfoTask.java:77` — `file.getName()` over an artifact `FileCollection`

### Cat-B false positives — documentation plugin's own model types (`PropertyMetaData`, `ClassMetaData`, `MethodMetaData`, `TypeMetaData`, `ClassDoc`, `PropertyDoc`, `ClassLinkMetaData`)

These are the doc-generation plugin's domain model, not Gradle types. `getName`/`getType`/`getPackageName`/`getDescription` here are those classes' own accessors.

- `documentation/.../dsl/docbook/ClassDocExtensionsBuilder.java:85,89,97,101,103`
- `documentation/.../dsl/docbook/ClassDocPropertiesBuilder.java:75,88,100,122,123`
- `documentation/.../dsl/docbook/JavadocConverter.java:71`
- `documentation/.../dsl/links/ClassLinkMetaData.java:41,62,112,116,121,125`
- `documentation/.../dsl/source/ClassMetaDataUtil.java:51`
- `documentation/.../dsl/source/GenerateDefaultImports.java:56`
- `documentation/.../dsl/source/TypeNameResolver.java:74,134`
- `documentation/.../dsl/source/model/AbstractLanguageElement.java:58` — `Deprecated.class.getName()`
- `documentation/.../dsl/source/model/ClassMetaData.java:158,187,204,267` — `Method.getName()` / own `getType()`
- `documentation/.../dsl/source/model/MethodMetaData.java:147` — `param.getType()` (own model)
- `documentation/.../dsl/source/model/PropertyMetaData.java:64` — own `getType()/getName()`
- `documentation/.../dsl/source/ExtractDslMetaDataTask.groovy:51` — `super.getSource()` override of a `SourceTask` subclass (FileTree, not renamed)
- `documentation/.../Docbook2Xhtml.groovy:48` — `super.getSource()` override (SourceTask), not `MinimalJavadocOptions.source`

### Cat-B false positives — japicmp / javassist / reflection model types (`JApiMethod`, `CtBehavior`, `java.lang.reflect.Method`, Gson `TypeToken`)

- `binary-compatibility/.../upgrades/UpgradedProperties.java:63` — Gson `TypeToken.getType()`
- `binary-compatibility/.../upgrades/UpgradedProperties.java:124,127,141,147,159` — `jApiMethod.getName()` / `replacedAccessor.getName()`
- `binary-compatibility/.../rules/NullabilityBreakingChangesRule.groovy:204,259,319` — `field/behavior.getName()` (javassist)
- `binary-compatibility/.../rules/AbstractGradleViolationRule.groovy:134` — `it.getType()` over a japicmp compatibility-change
- `binary-compatibility/.../JapicmpTaskWithKotlin.java:55` — `project.getConfigurations()` (see Project group)

### Cat-B false positives — `org.gradle.api.Project` methods not lazy-migrated (`getConfigurations()`, `getVersion()`, `getRootDir()`)

`Project.getConfigurations()` returns `ConfigurationContainer`; `getVersion()` returns `Object`; `getRootDir()` returns `File`. None are renamed lazy properties.

- `documentation/.../GradleBuildDocumentationPlugin.java:104,105` — `project.getConfigurations()`
- `documentation/.../GradleDslReferencePlugin.java:66,77,78` — `project.getConfigurations()`, `project.getVersion()` (`task.getVersion().convention(...)` is already a `Property`, left as-is)
- `documentation/.../GradleJavadocsPlugin.java:75,76,80,94` — `project.getConfigurations()`, `bucket.getName()` (`Configuration.getName()`), `project.getVersion()`
- `documentation/.../GradleUserManualPlugin.java:171,302` — `project.getVersion()`
- `documentation/.../GradleKotlinDslReferencePlugin.java:133` — `project.getRootDir()`
- `documentation/.../GradleReleaseNotesPlugin.java:85` — `moduleIdentity.getVersion().map(...)` already a `Provider`

### Cat-B false positives — `Task` identity accessors (`getName()`, `getPath()`) and other non-migrated Gradle accessors

`Task.getName()`/`getPath()` are Task-only identity accessors (not lazy-migrated, per the leave-alone list). Others are `SourceSet.getOutput()`, `FileCopyDetails.getName()`, build-logic's own extension getters, an already-`Provider` Dokka getter.

- `documentation/.../GradleUserManualPlugin.java:103` — `main.getOutput()` (`SourceSet.getOutput()`)
- `documentation/.../GradleUserManualPlugin.java:112,181` — `task.getName()`; `getDestinationDirectory().convention(...)` already a `Property`
- `documentation/.../GradleUserManualPlugin.java:191` — `fcd.getName()` (`FileCopyDetails`)
- `documentation/.../GradleBuildDocumentationPlugin.java:118,120,123,125` — `PublicApi.INSTANCE.getIncludes()/getExcludes()` (build-logic Kotlin object constants, `List<String>`)
- `documentation/.../GradleJavadocsPlugin.java:150` — `extension.getClasspath()` (build-logic's own javadocs extension; `task.setClasspath(...)` is `Javadoc.setClasspath`, not a flagged removed accessor)
- `documentation/.../GradleKotlinDslReferencePlugin.java:60` — `((DokkaGeneratePublicationTask) t).getOutputDirectory()` (third-party Dokka type; already `flatMap`-ped to `Provider<Directory>`)
- `documentation/.../GradleKotlinDslReferencePlugin.java:104,113` — `extension.getClasspath()` (own extension; `spec.getClasspath().from(...)` already a `ConfigurableFileCollection`)
- `documentation/.../ServeDocs.java:57,65` — `getPath()` inherited from `Task` (task path), not declared on `ServeDocs`
- `build-update-utils/.../runtimes/CheckTargetRuntimes.kt:351` — `toURI().getPath()` (`java.net.URI`)
- `build-update-utils/.../refactoring/tasks/SplitProjectTask.kt:527` — `toURI().getPath()` (`java.net.URI`)
- `integration-testing/.../tasks/DistributionTest.kt:165,199,217` — `override fun getName()` declarations (Named override)
- `jvm/.../argumentproviders/CiEnvironmentProvider.kt:32` — `override fun getName()` (CommandLineArgumentProvider name)
- `performance-testing/.../generator/tasks/BuildBuilderGenerator.groovy:89` — `getName()` on the task itself (`Task.getName()`)
- `performance-testing/.../tasks/PerformanceTest.groovy:71` — `getName()` on the task itself; `getProject().getBuildDir()` not flagged

### Cat-B false positives — `build-logic-commons`

- `module-identity/.../provider/BuildTimestampValueSource.kt:82` — `override fun getDisplayName(): String` declaration (a `ValueSource` description override, not `PluginDeclaration.displayName`)
- `module-identity/.../provider/BuildTimestampFromBuildReceiptValueSource.kt:45` — same `ValueSource.getDisplayName()` override

### Cat-C false positives — local Groovy variables, not Gradle lazy properties

- `performance-testing/.../generator/tasks/AbstractProjectGeneratorTask.groovy:246,256,265,266` — `args += ...` where `args` is a local `def args = [:]` Map (not `ExecSpec.args`)
- `performance-testing/.../generator/tasks/NativeProjectWithDepsGeneratorTask.groovy:214,220,249` — `includes << ...` where `includes` is a local `def includes = []` List (not `JacocoTaskExtension.includes`)

### Cat-A false positives — string literals in test data

- `binary-compatibility/src/test/kotlin/.../UpgradedPropertiesChangesTest.kt:266,275` — `isFailOnError` appears inside expected-japicmp-message **string literals** (`"Method com.example.Task.isFailOnError(): ..."`), not a call site.

### Product `build.gradle.kts` false positives

- `platforms/core-configuration/java-api-extractor/build.gradle.kts:28`,
  `platforms/core-configuration/kotlin-dsl-provider-plugins/build.gradle.kts:66`,
  `platforms/core-configuration/kotlin-dsl-tooling-builders/build.gradle.kts:73`,
  `platforms/core-configuration/kotlin-dsl-tooling-models/build.gradle.kts:21`,
  `platforms/core-configuration/kotlin-dsl/build.gradle.kts:232,246`,
  `platforms/core-runtime/installation-beacon/build.gradle.kts:23`,
  `platforms/extensibility/test-kit/build.gradle.kts:65`,
  `platforms/ide/problems/build.gradle.kts:83`,
  `platforms/jvm/java-compiler-plugin/build.gradle.kts:34` —
  `configurations.remove(configurations.<name>.get())`: `configurations` is the project's
  `ConfigurationContainer` (a `Collection`); `.remove()` is the normal container removal,
  not a lazy-property `.remove`. (Gradle's own build idiom for dropping `apiStubElements` /
  `shadowRuntimeElements`.)
- `platforms/enterprise/enterprise-plugin-performance/build.gradle.kts:85` —
  `jvmArgumentProviders += ...`: Kotlin DSL `+=` survives the migration (the rules say not to
  rewrite `+=` in `.kts`).

## Cat-D — detect-only, deferred to tasks 07/08

Import-confirmed `prop = value` assignments on real Gradle types. Per the workflow, Cat-D is
detect-only and not rewritten here: in `.kt` build-logic (which applies `kotlin-dsl`, enabling
the `kotlin-assignment` operator) and in Groovy these forms are generally valid. If any break
against the preview compiler they are fixed in tasks 07/08.

- `integration-testing/.../shared-configuration.kt:192` — `classpath = sourceSet.runtimeClasspath`
- `performance-testing/.../PerformanceTestPlugin.kt:216,230` — `mainClass = "..."`
- `performance-testing/.../PerformanceTestPlugin.kt:249,250,251,453,454,468` — `testClassesDirs = ...`, `classpath = ...`, `maxParallelForks = 1`
- `performance-testing/.../reporter/PerformanceReporter.groovy:69,82` — `spec.debug = ...`, `spec.ignoreExitValue = true`
