# Kotlin Multiplatform (KMP) interview questions

expect/actual, source sets, sharing logic, ktor, SQLDelight, iOS interop. Senior · 16 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kmp/)** · [All Android topics](../README.md#all-topics)

### 1. What is Kotlin Multiplatform and what do you share between Android and iOS?

KMP compiles the same Kotlin code for several targets (JVM bytecode for Android, a native binary through LLVM for iOS), so business logic is written once while each platform keeps its own UI.

[Full answer →](https://irbisa.com/topic/kmp/what-is-kotlin-multiplatform-and-what-do-you-share-between-android-and-ios/)

### 2. What are `expect` and `actual` declarations in KMP, and when is an interface the better choice?

`expect` declares an API in `commonMain` without a body, and each platform source set supplies the `actual` implementation; the build fails if any target is missing one.

[Full answer →](https://irbisa.com/topic/kmp/what-are-expect-and-actual-declarations-in-kmp/)

### 3. How are KMP source sets organised (`commonMain`, `iosMain`, `appleMain`), and how do Gradle targets map to them?

Every Gradle target gets its own leaf source set, and the default hierarchy template stacks shared sets above them (`iosMain`, `appleMain`, `nativeMain`) up to `commonMain`, which compiles for every target.

[Full answer →](https://irbisa.com/topic/kmp/#q-64901)

### 4. Android and `iosArm64` build fine, but `iosSimulatorArm64` fails with a missing `actual`: what is wrong with this setup?

```kotlin
// shared/build.gradle.kts
kotlin {
  androidTarget()
  iosArm64()
  iosSimulatorArm64()
}

// src/commonMain/kotlin/Platform.kt
expect fun deviceModel(): String

// src/androidMain/kotlin/Platform.android.kt
actual fun deviceModel(): String = android.os.Build.MODEL

// src/iosArm64Main/kotlin/Platform.ios.kt
actual fun deviceModel(): String = UIDevice.currentDevice.model
```

The `actual` sits in the leaf source set `iosArm64Main`, so only the device target has it; the simulator target also compiles `commonMain`, finds the `expect` and has no `actual` to match it.

[Full answer →](https://irbisa.com/topic/kmp/#q-64915)

### 5. Which libraries make up a typical KMP shared module, and what must a library provide to be usable from `commonMain`?

The usual stack is Ktor Client with kotlinx.serialization, SQLDelight or Room for storage, Koin for DI, plus coroutines and `kotlinx-datetime`; a library is usable from `commonMain` only if it publishes artifacts for every target you build.

[Full answer →](https://irbisa.com/topic/kmp/which-libraries-make-up-a-typical-kmp-shared-module/)

### 6. How do you test a shared KMP module, and why can't you use MockK in `commonTest`?

Tests in `commonTest` compile and run on every target, so the same assertions execute on the JVM, on the iOS simulator and on desktop, and that is exactly why JVM-only tools such as MockK and Mockito are off the table.

[Full answer →](https://irbisa.com/topic/kmp/#q-64903)

### 7. KMP, Flutter or React Native: when would you pick which?

Pick KMP when you want native UI and shared logic, especially if the Android app is already Kotlin; pick Flutter or React Native when one team should ship one UI to both platforms as fast as possible.

[Full answer →](https://irbisa.com/topic/kmp/#q-64914)

### 8. Shared code needs an iOS API such as Keychain: when do you call it from Kotlin, when do you need cinterop, and when should Swift implement an interface?

Apple system frameworks are callable from `iosMain` through bindings that Kotlin/Native ships; a third-party C or Objective-C library needs a cinterop `.def` file; a Swift-only API, or code the iOS team owns, goes behind a Kotlin interface implemented in Swift.

[Full answer →](https://irbisa.com/topic/kmp/#q-64905)

### 9. Find the bug: a 404 shows an error message on Android, but on iOS the same response crashes the app despite `do`/`catch`.

```kotlin
// commonMain: Swift calls it as `try await repo.loadProfile(id: id)` inside do/catch
class ApiException(val code: Int) : Exception("HTTP $code")

class ProfileRepository(private val client: HttpClient) {
  suspend fun loadProfile(id: String): Profile {
    val response = client.get("users/$id")
    if (!response.status.isSuccess()) {
      throw ApiException(response.status.value)
    }
    return response.body()
  }
}
```

`loadProfile` has no `@Throws`, so Kotlin/Native lets only `CancellationException` cross into Swift as an error. The `ApiException` reaches the Objective-C bridge as an unhandled Kotlin exception and the app terminates; Swift's `catch` never runs.

[Full answer →](https://irbisa.com/topic/kmp/#q-64918)

### 10. How does Swift consume a KMP module, and where does the Objective-C bridge hurt?

Kotlin/Native compiles the shared code into an Apple framework with an Objective-C header, and Swift imports it like any other framework; the pain comes from everything Kotlin can express and Objective-C cannot.

[Full answer →](https://irbisa.com/topic/kmp/#q-4903)

### 11. How high up the stack can KMP sharing reach: can ViewModels and navigation be shared, or should they stay native?

ViewModels can be shared today with the multiplatform `androidx.lifecycle` artifacts, but navigation is worth sharing only when the UI itself is Compose Multiplatform; with SwiftUI on iOS, navigation stays native.

[Full answer →](https://irbisa.com/topic/kmp/#q-4905)

### 12. Find the bug in this helper that exposes a shared `Flow` to Swift, and fix it.

```kotlin
// commonMain: lets Swift observe a Flow through a plain callback
class FlowWatcher<T : Any>(private val flow: Flow<T>) {
  fun watch(onEach: (T) -> Unit) {
    val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
    scope.launch {
      flow.collect { onEach(it) }
    }
  }
}

// Swift: CartViewModel, called from the screen's onAppear
// func onAppear() { cartWatcher.watch { items in self.items = items } }
```

`watch` starts a collection in a scope nobody can cancel. When the screen closes the coroutine keeps running and keeps the Swift closure alive, and every `onAppear` adds another collector, so each update reaches the callback twice, three times and so on.

[Full answer →](https://irbisa.com/topic/kmp/#q-64919)

### 13. Why do multi-module KMP projects ship one umbrella framework to iOS, and what does `export()` control?

Each Kotlin/Native framework embeds its own runtime and its own copy of every library it links, so two frameworks mean duplicated, incompatible types; one umbrella module that depends on all feature modules gives iOS a single runtime and one consistent API.

[Full answer →](https://irbisa.com/topic/kmp/#q-64912)

### 14. What does KMP add to the iOS app's build time and binary size, and how do you keep both under control?

Kotlin/Native compiles ahead of time and links the shared module, its runtime and every library into one framework, so the iOS build gains a link step that is not incremental and the app gains several megabytes.

[Full answer →](https://irbisa.com/topic/kmp/#q-64910)

### 15. Your team ships the same product on Android and iOS. How do you decide whether KMP is worth adopting?

KMP pays off when a large, long-lived business-logic layer would otherwise be written twice, and it costs more than it saves when the shared part would be thin or the iOS team is not on board.

[Full answer →](https://irbisa.com/topic/kmp/#q-4906)

### 16. How would you introduce KMP into two existing native apps without a big rewrite?

Start with one self-contained, logic-heavy slice (the API client and models, or a pricing engine), move it into a shared module, ship it inside both apps, and only then grow the shared layer step by step.

[Full answer →](https://irbisa.com/topic/kmp/#q-64917)
