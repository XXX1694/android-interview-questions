# OOP, SOLID & Design Patterns interview questions

OOP and SOLID in Kotlin, DRY, KISS and YAGNI, coupling and cohesion, dependency injection, GoF patterns and where Android and its libraries use them, anti-patterns. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-design-patterns/)** · [All Android topics](../README.md#all-topics)

### 1. What do DRY, KISS and YAGNI mean, and when does applying DRY make code worse?

DRY says each piece of knowledge has one home, KISS says pick the simplest design that works, and YAGNI says do not build for requirements you do not have yet. DRY backfires when you merge code that only looks alike but changes for different reasons.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75601)

### 2. What are coupling and cohesion, and why do you aim for low coupling and high cohesion?

Coupling is how much one class depends on how another works; cohesion is how closely the parts of one class belong together. Low coupling lets you change a class without editing its neighbours, high cohesion gives each class one clear job.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75602)

### 3. What is the Observer pattern, and which forms of it do you use on Android?

Observer lets an object (the subject) notify any number of dependents when it changes, without knowing who they are. On Android that is every listener and callback, `LiveData`, and `Flow`, where collecting is subscribing and cancelling the coroutine is unsubscribing.

[Full answer →](https://irbisa.com/topic/android-design-patterns/what-is-the-observer-pattern/)

### 4. What is the Strategy pattern, and how do you write one in Kotlin?

Strategy puts each variant of an algorithm behind one interface, so the caller picks or swaps it at runtime instead of branching. In Kotlin a stateless one-method strategy is often just a function type, and `Comparator` or `TimeInterpolator` are strategies you already pass around.

[Full answer →](https://irbisa.com/topic/android-design-patterns/what-is-the-strategy-pattern/)

### 5. What does this code print, and which SOLID principle does `Square` break?

```kotlin
open class Rectangle {
    open var width = 0
    open var height = 0
    val area get() = width * height
}

class Square : Rectangle() {
    override var width: Int
        get() = super.width
        set(value) { super.width = value; super.height = value }
    override var height: Int
        get() = super.height
        set(value) { super.width = value; super.height = value }
}

fun resize(r: Rectangle) { r.width = 5; r.height = 4; println(r.area) }
fun main() { resize(Rectangle()); resize(Square()) }
```

It prints `20` and then `16`. `Square` breaks the Liskov substitution principle: code written against `Rectangle` relies on width and height changing independently, and a `Square` passed in silently breaks that.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75605)

### 6. How does Interface Segregation apply to Android listeners and repositories, and do default methods fix a fat interface?

No client should depend on methods it does not use: split a fat interface into small role interfaces, which one class can still implement together. Default methods only spare implementers the empty overrides; callers still depend on the whole interface.

[Full answer →](https://irbisa.com/topic/android-design-patterns/how-does-interface-segregation-apply-to-android-listeners-and-repositories/)

### 7. Should every class have an interface? When is an interface with a single implementation worth it?

No. An interface earns its place where the implementation must be swappable: a fake in tests, another platform, a module boundary that must not see the real class. An `IUserRepository` mirrored by one `UserRepositoryImpl` that nothing ever replaces is ceremony that doubles files and navigation.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75607)

### 8. What is the difference between a factory function, Factory Method and Abstract Factory, and where does Android use each?

A factory function hides how one object is built behind a name; Factory Method lets a subclass decide what to create by overriding a method the framework calls; Abstract Factory is one object that creates a whole family of related objects that must match each other.

[Full answer →](https://irbisa.com/topic/android-design-patterns/what-is-the-difference-between-a-factory-function-factory-method-and-abstract/)

### 9. Named and default arguments replace most Builders in Kotlin. When is a Builder still the right choice, and why do OkHttp and Retrofit keep one?

A Builder still pays off when an object is configured step by step in different places, when `build()` must validate options together, when you derive variants from an existing object, and when a library API must stay binary compatible; OkHttp and Retrofit hit all four.

[Full answer →](https://irbisa.com/topic/android-design-patterns/named-and-default-arguments-replace-most-builders-in-kotlin/)

### 10. Find the bug: image requests to a third-party CDN carry the user's access token.

```kotlin
val base = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(20, TimeUnit.SECONDS)

val apiClient = base
    .addInterceptor(AuthInterceptor(tokens))
    .build()

// meant to be: the same timeouts, without auth
val cdnClient = base.build()
```

`OkHttpClient.Builder` is mutable: `addInterceptor` adds to `base` itself and returns the same builder, so `base.build()` later creates a second client that also carries `AuthInterceptor`, and every image request sends `Authorization` to the CDN.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75610)

### 11. Adapter, Decorator, Proxy and Facade all wrap another object. How do you tell them apart, and is `RecyclerView.Adapter` a real Adapter?

By intent: an Adapter changes the interface so incompatible code fits together, a Decorator keeps the interface and adds behaviour, a Proxy keeps the interface and controls access to the real object, and a Facade puts one simpler interface in front of a whole subsystem.

[Full answer →](https://irbisa.com/topic/android-design-patterns/adapter-decorator-proxy-and-facade-all-wrap-another-object/)

### 12. What are Flyweight and Object Pool, and why do `Drawable.mutate()` and `Message.obtain()` exist?

Flyweight shares one heavy state between many light objects; Object Pool reuses mutable objects instead of allocating new ones. Drawables from one resource share their state, so `mutate()` must come before changing one, and `Message.obtain()` takes a recycled message from a pool.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75612)

### 13. How does Chain of Responsibility work, and how would you build one in Kotlin, for example to route deep links?

A request travels along an ordered list of handlers and each one either handles it or passes it on, so the sender does not know who answers. OkHttp interceptors and touch dispatch are the platform versions; a list of `DeepLinkHandler`s tried in order is one you write yourself.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75613)

### 14. What is the Template Method pattern, why must an `Activity` call `super.onCreate()`, and what replaced overriding in newer Android APIs?

Template Method fixes the steps of an algorithm in a base class and lets subclasses fill in hooks. `Activity` is one: the framework runs its own work around your `onCreate`, so skipping `super` crashes. Jetpack now passes behaviour in as callbacks and observers instead of asking you to override.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75614)

### 15. What is the Command pattern, and how would you use it to implement undo in an editor?

Command turns a request into an object that can be stored, queued, logged or reversed. A `Runnable` posted to a `Handler`, a `WorkRequest` and an MVI action are commands, and undo is a stack of commands that each know how to revert themselves.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75615)

### 16. How do you write a state machine in Kotlin with sealed classes, and how does the State pattern differ from Strategy?

Make each state a sealed subtype that carries only its own data, and put every transition in one function `(State, Event) -> State` that the compiler checks exhaustively. State differs from Strategy in who switches: a state machine moves itself on events, a strategy is chosen from outside.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75616)

### 17. Open/Closed in Kotlin: when is a sealed hierarchy with `when` a better design than a polymorphic interface, and why does Kotlin rarely need Visitor?

An interface whose methods each type implements is open to new types and closed to new operations; a sealed hierarchy with `when` is the reverse, since a new operation is just a new function and a new subtype breaks every `when` at compile time. Choose by which axis changes more often.

[Full answer →](https://irbisa.com/topic/android-design-patterns/open-closed-in-kotlin-when-is-a-sealed-hierarchy-with-when-a-better-design-than/)

### 18. Every screen in your app extends a `BaseActivity` that is five levels deep. What goes wrong, and how do you refactor it into composition?

Every level adds behaviour all screens inherit whether they need it or not, the `super` call order becomes hidden coupling, and one change can break any screen. Move each concern into something a screen opts into: a lifecycle observer, an extension function, a ViewModel or a shared composable.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75618)

### 19. What anti-patterns do you look for when you inherit an Android codebase, and in what order do you refactor them?

The usual suspects are the god Activity, `Utils` and `Manager` dumping grounds, global mutable singletons and copy-pasted logic. Refactor where changes and crashes concentrate, behind characterization tests, one small move per commit, never as a rewrite.

[Full answer →](https://irbisa.com/topic/android-design-patterns/#q-75619)
