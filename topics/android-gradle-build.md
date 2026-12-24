# Gradle & Modularization interview questions

Gradle KTS, version catalogs, convention plugins, KSP, build variants, configuration cache, modules. Senior · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-gradle-build/)** · [All Android topics](../README.md#all-topics)

### 1. Which Gradle files make up an Android project, and what does each one do?

`settings.gradle.kts` declares which modules exist and where plugins and libraries are downloaded from, each module's `build.gradle.kts` configures that module, and the Gradle wrapper pins one Gradle version for every machine.

[Full answer →](https://irbisa.com/topic/android-gradle-build/which-gradle-files-make-up-an-android-project/)

### 2. What is Android Lint, and how do you make it fail the build instead of producing a report nobody reads?

Android Lint is the static analyzer built into AGP: it checks code, resources and the manifest for real bugs, such as calling an API above `minSdk`, a missing permission or an unused resource. It becomes a quality gate when CI runs it and errors fail the build.

[Full answer →](https://irbisa.com/topic/android-gradle-build/what-is-android-lint/)

### 3. What is multidex, why did it exist, and do you still need it?

One `classes.dex` file can reference at most 65,536 methods, so larger apps are split into `classes2.dex`, `classes3.dex` and so on. With `minSdk` 21 or higher, ART loads all of them natively, so multidex now works without any setup.

[Full answer →](https://irbisa.com/topic/android-gradle-build/what-is-multidex-why-did-it-exist/)

### 4. What does `./gradlew hello` print for this build script, and what does `./gradlew help` print?

```kotlin
// build.gradle.kts
println("1: script body")

tasks.register("hello") {
    println("2: configuring hello")
    doLast { println("3: running hello") }
}

tasks.register("cleanup") {
    println("4: configuring cleanup")
}

println("5: end of script")
```

`./gradlew hello` prints 1, 5, 2, 3 and `./gradlew help` prints only 1 and 5. The script body runs in the configuration phase of every build, a `register` block runs only when its task is needed, and `doLast` runs only when the task executes.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68201)

### 5. What is the difference between `implementation`, `api`, `compileOnly` and `runtimeOnly`?

They decide which classpaths a dependency lands on. `implementation` is visible only to this module's code, `api` is also on every consumer's compile classpath, `compileOnly` exists only while compiling, and `runtimeOnly` only in the packaged app.

[Full answer →](https://irbisa.com/topic/android-gradle-build/what-is-the-difference-between-implementation-api-compileonly-and-runtimeonly/)

### 6. What is a version catalog, and why do you still need a BOM next to it?

A version catalog (`gradle/libs.versions.toml`) is one shared list of libraries, plugins and versions with type-safe accessors such as `libs.retrofit`. It only declares versions; a BOM added with `platform(...)` actually aligns versions in the resolved graph, transitive ones included.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68203)

### 7. What is the difference between build types and product flavors, and how do you ship a staging app with its own API URL and icon next to production?

Build types describe how the app is built (debuggable, signed, minified), product flavors describe which app is built (free or paid, staging or prod), and a variant is one combination. Staging gets its own `applicationIdSuffix`, a `buildConfigField` for the URL and a `src/staging/res` overlay.

[Full answer →](https://irbisa.com/topic/android-gradle-build/what-is-the-difference-between-build-types-and-product-flavors/)

### 8. How many build variants does this configuration produce, and which source sets does `freePlayDebug` compile?

```kotlin
android {
    flavorDimensions += listOf("tier", "store")
    productFlavors {
        create("free") { dimension = "tier" }
        create("paid") { dimension = "tier" }
        create("play") { dimension = "store" }
        create("huawei") { dimension = "store" }
    }
    buildTypes {
        getByName("debug")
        getByName("release")
        create("qa") { initWith(getByName("release")) }
    }
}
```

Twelve: 2 tiers × 2 stores × 3 build types, each with its own set of tasks. `freePlayDebug` uses `src/freePlayDebug`, `src/debug`, `src/freePlay`, `src/free`, `src/play` and `src/main`, from highest priority to lowest.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68204)

### 9. What happens between `./gradlew assembleRelease` and a signed APK?

Sources compile to `.class` files, D8 (or R8 when `isMinifyEnabled = true`) turns them into `classes.dex`, AAPT2 compiles the resources and the merged manifest, and the result is zipped, aligned and signed.

[Full answer →](https://irbisa.com/topic/android-gradle-build/what-happens-between-gradlew-assemblerelease-and-a-signed-apk/)

### 10. What is the difference between kapt and KSP, and what do you gain by migrating?

kapt runs Java annotation processors by first generating Java stubs for every Kotlin file and compiling them with javac; KSP is a Kotlin API that reads the compiler's symbols directly. Skipping the stubs makes annotation processing up to about twice as fast.

[Full answer →](https://irbisa.com/topic/android-gradle-build/what-is-the-difference-between-kapt-and-ksp/)

### 11. How does Gradle resolve dependency version conflicts, and how do you track down a "Duplicate class" error?

When two paths request different versions of the same module, Gradle picks the highest one, unlike Maven's nearest-wins rule. "Duplicate class" is a different problem: two different modules contain the same class, so there is no version conflict for Gradle to resolve.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68212)

### 12. What does a Java toolchain do in an Android build, and what does "Inconsistent JVM-target compatibility" mean?

A toolchain pins the JDK that compiles your code, whatever JDK happens to run Gradle. The error means Java (`compileOptions`) and Kotlin (`jvmTarget`) in one module target different bytecode versions; set both to the same value, ideally once in a convention plugin.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68216)

### 13. Why does every edit in `buildSrc` reconfigure the whole project, and what changes when convention plugins live in an included build?

`buildSrc` is on the classpath of every build script, so any change to it makes every compiled script stale and forces full reconfiguration. An included build such as `build-logic` publishes plugins by id, and only modules that apply a changed plugin are affected.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68207)

### 14. This code generation task reruns on every build and fails once the configuration cache is on: what is wrong with it, and how do you fix it?

```kotlin
tasks.register("generateConfig") {
    doLast {
        val dir = project.layout.buildDirectory.dir("generated/config").get().asFile
        dir.mkdirs()
        val url = System.getenv("API_URL") ?: "https://api.example.com"
        File(dir, "Config.kt").writeText("package com.example\n\nconst val API_URL = \"$url\"\n")
    }
}

tasks.named("preBuild") { dependsOn("generateConfig") }
```

The task declares no inputs or outputs, so Gradle cannot ever consider it up to date, and its action reaches for `project` at execution time, which the configuration cache does not allow. A typed task class with declared inputs and outputs fixes both.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68208)

### 15. What is the difference between the build cache and the configuration cache, and what stops each of them from hitting?

The configuration cache stores the finished task graph and skips the whole configuration phase; the build cache stores task outputs keyed by task inputs and skips the tasks themselves. A no-op build that still takes 40 seconds is configuration time, and only the configuration cache removes it.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68209)

### 16. A Gradle build is slow: how do you find out why, and which changes usually give the biggest win?

Measure before changing anything: a build scan or Android Studio's Build Analyzer on a realistic incremental build shows whether time goes to configuration, to a few slow tasks, or to a long chain of modules waiting on each other. Each has a different fix.

[Full answer →](https://irbisa.com/topic/android-gradle-build/a-gradle-build-is-slow/)

### 17. When does splitting a module into `:api` and `:impl` speed up the build, and when is it just ceremony?

It pays off when many modules use a service whose implementation changes often: consumers compile against a small, stable `:api` module, so editing the implementation recompiles only `:impl` and `:app`. For small or rarely changed modules it only doubles the module count.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68211)

### 18. How do you make dependency resolution reproducible, so the same commit resolves the same artifacts next month?

Ban moving versions, lock the resolved graph and verify artifact checksums. Then a dependency change can only arrive as a reviewed pull request with a lockfile diff, never as a side effect of building on a different day.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68213)

### 19. What do you have to get right when publishing an Android library module as an AAR to a Maven repository?

Beyond applying `maven-publish`: publish an explicit variant so consumers get the right artifact and metadata, ship consumer R8 rules inside the AAR, and guard the public API so you notice a breaking change before your consumers do.

[Full answer →](https://irbisa.com/topic/android-gradle-build/#q-68214)

### 20. How does a dynamic feature module change the dependency graph, and how does the base app open a screen from it?

The arrow is reversed: the dynamic feature depends on `:app`, not the other way round, so the base cannot import any feature class. It installs the module through `SplitInstallManager` and then opens the screen by class name or an intent.

[Full answer →](https://irbisa.com/topic/android-gradle-build/how-does-a-dynamic-feature-module-change-the-dependency-graph/)
