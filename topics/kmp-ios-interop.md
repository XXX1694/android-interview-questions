# KMP and Swift Interop interview questions

ObjC bridge, suspend and Flow to Swift, SKIE, XCFramework, SPM, linking, Swift export. Senior · 15 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kmp-ios-interop/)** · [All Android topics](../README.md#all-topics)

### 1. How do Kotlin types look in Swift through the Objective-C bridge: numbers, nullable primitives, collections, nullability?

Every Kotlin type is first mapped to its Objective-C counterpart and then imported into Swift, so non-null primitives and `String` come through cleanly, while nullable primitives and collections of numbers arrive boxed.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68308)

### 2. What happens to Kotlin generics when they cross the Objective-C bridge, and why does a shared `Result<T>` interface reach Swift as `Any`?

Objective-C only has lightweight generics on classes, so a type parameter on a Kotlin class survives as a compile-time hint, while generic interfaces, generic functions and `kotlin.Result` lose it and Swift sees `Any`.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68302)

### 3. How does the iOS team call each of these Kotlin declarations from Swift?

```kotlin
// Greeting.kt in the shared framework
object Analytics {
  fun track(event: String, params: Map<String, String> = emptyMap()) {}
}

data class User(val id: Long, val name: String)

class Loader {
  fun load(id: Long): User = TODO()
  fun load(id: String): User = TODO()
}

fun greet(user: User): String = "Hi, ${user.name}"
```

Four things look un-Swift: the default argument disappears, `copy()` becomes `doCopy()`, the second overload gets an underscore and the top-level function hangs off a `GreetingKt` class, because Objective-C has no default arguments, no overloading and no free functions.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68303)

### 4. Why does a Swift `switch` over a Kotlin sealed class need a `default` branch, and how do you get exhaustiveness back?

The framework header is Objective-C, which has no closed hierarchies: a sealed type arrives as an ordinary class or protocol with subclasses, so Swift cannot know the list of cases is complete and demands `default`.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68301)

### 5. What does a Kotlin `suspend fun` look like from Swift, and what happens when Swift cancels the `Task` that awaits it?

It is exported as an Objective-C method with a completion handler, which Swift imports as `async throws`. Cancelling the Swift `Task` does not reach Kotlin: the coroutine runs to the end and its result is thrown away.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68304)

### 6. Find the bug: when the server returns 404, the iOS app crashes instead of showing the error from the Swift `catch` block.

```kotlin
class ApiException(val code: Int) : Exception("HTTP $code")

class ProfileRepository(private val client: HttpClient) {
    // Swift: do { try await repo.loadProfile(id: 42) } catch { show(error) }
    suspend fun loadProfile(id: Long): Profile {
        val response = client.get("profiles/$id")
        if (!response.status.isSuccess()) {
            throw ApiException(response.status.value)
        }
        return response.body()
    }
}
```

`loadProfile` has no `@Throws`, so the `ApiException` never becomes an `NSError`: the Kotlin/Native runtime treats it as unhandled and terminates the app, and the Swift `catch` never runs. A dropped connection crashes it the same way.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68317)

### 7. How do you consume a Kotlin `Flow` from Swift, and what do KMP-NativeCoroutines and SKIE give you over a hand-written wrapper?

A raw `Flow` reaches Swift as an opaque protocol with a single method `collect(collector:completionHandler:)`, so you either wrap it in a callback-plus-handle API yourself, or let KMP-NativeCoroutines or SKIE turn it into an `AsyncSequence`.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68305)

### 8. What does SKIE actually generate, and what does adding it cost your build?

SKIE is a Touchlab compiler plugin that generates a Swift layer on top of the Objective-C framework and ships it inside the same framework, so Swift gets enums, `async` and `AsyncSequence` without installing anything on the iOS side.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68306)

### 9. Under Swift 6 strict concurrency, how do you hold a shared Kotlin ViewModel in SwiftUI and keep its updates on the main thread?

Own the Kotlin object from one `@MainActor` model, make Kotlin deliver every callback on the main thread, and never pass exported Kotlin objects between actors: they are Objective-C classes and are not `Sendable`.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68314)

### 10. This model collects a shared Kotlin `StateFlow` through SKIE. Why do neither it nor the Kotlin ViewModel ever deallocate?

```swift
@MainActor
final class FeedModel: ObservableObject {
  @Published var posts: [Post] = []
  private let vm = FeedViewModel()   // Kotlin, exported via SKIE

  init() {
    Task { [weak self] in
      guard let self else { return }
      for await list in self.vm.posts {
        self.posts = list
      }
    }
  }
}
```

`guard let self` turns the weak capture into a strong one for the whole loop, and the loop never ends because a `StateFlow` never completes. The task holds the model, the model holds the Kotlin ViewModel, and the Kotlin collector keeps running.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68313)

### 11. How do you design the shared module's public API so the SwiftUI code on top of it reads like Swift?

Treat the exported surface as a designed API with one consumer: everything `public` in the shared module ends up in the header, so export only screen-level facades with simple, concrete types.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68315)

### 12. How does the shared framework reach an iOS team that has its own repo and no JDK, and what does each distribution option cost?

Either the iOS build compiles Kotlin itself through Gradle, or it consumes a versioned XCFramework through Swift Package Manager. That choice, not the packaging format, is what the iOS team feels every day.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68309)

### 13. Static or dynamic framework for the shared module: what changes for launch time, app size, extensions and crash symbols?

A static framework is linked into every binary that uses it; a dynamic one is a separate image that dyld loads at launch. For a single app target static is simpler and launches slightly faster; with an app plus extensions, static copies Kotlin into every target, so dynamic is often smaller.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68310)

### 14. A breakpoint in a `.kt` file never hits from Xcode and Kotlin values show as opaque objects. What has to be true to debug across the boundary?

LLDB can stop inside Kotlin because the Kotlin/Native compiler emits DWARF debug info, but only in a debug framework whose recorded source paths exist on your machine; readable values additionally need the `xcode-kotlin` LLDB formatters.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68312)

### 15. What does Kotlin's Swift export change compared with the Objective-C bridge, and would you ship a release on it today?

Swift export makes the Kotlin compiler generate Swift bindings directly, so the API no longer has to fit Objective-C first. It removes most naming and boxing pain, but it is still pre-stable and does not cover everything, so in 2026 it is for prototypes, not releases.

[Full answer →](https://irbisa.com/topic/kmp-ios-interop/#q-68316)
