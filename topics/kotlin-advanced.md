# Kotlin Advanced interview questions

Generics, inline/reified, delegates, DSL builders, type aliases. Middle · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kotlin-advanced/)** · [All Android topics](../README.md#all-topics)

### 1. What is a `typealias`, what does it compile to, and why does it not make your code type-safe?

A `typealias` is just a second name for an existing type: the compiler substitutes the real type everywhere, so nothing new appears in the bytecode and `UserId` stays fully interchangeable with `Long`.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-is-a-typealias-what-does-it-compile-to/)

### 2. How does variance work in Kotlin generics (`out`, `in`, star projection), and how does it map to Java's PECS?

Generic types are invariant by default; `out T` makes a type covariant because it only produces `T`, and `in T` makes it contravariant because it only consumes `T`. This is Kotlin's version of Java's Producer-Extends, Consumer-Super.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/how-does-variance-work-in-kotlin-generics-out-in-star-projection/)

### 3. Why does one `Loading` object fit every `UiState<T>` in this code, and what breaks if you remove `out`?

```kotlin
sealed interface UiState<out T> {
    data object Loading : UiState<Nothing>
    data class Success<T>(val data: T) : UiState<T>
    data class Error(val cause: Throwable) : UiState<Nothing>
}

val users: UiState<List<User>> = UiState.Loading
val profile: UiState<User> = UiState.Loading
```

`Nothing` is a subtype of every type, and with `out T` that subtyping carries over to the container, so `UiState<Nothing>` is a subtype of every `UiState<T>` and one `Loading` singleton serves all screens.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63906)

### 4. What is type erasure, and why does the `is` check here not compile while the cast compiles and crashes later?

```kotlin
fun handle(payload: Any) {
    if (payload is List<String>) {           // compile error
        println(payload.first().length)
    }
    val names = payload as List<String>      // warning: unchecked cast
    println(names.first().length)            // ClassCastException here
}

handle(listOf(1, 2, 3))
```

On the JVM generic arguments are erased: at runtime the object only knows it is a `List`, so `is List<String>` cannot be checked and is a compile error, while `as List<String>` checks only the `List` part and lets wrong elements through.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63908)

### 5. What does `inline` do in Kotlin, what are `noinline` and `crossinline` for, and when is `inline` a bad idea?

An `inline` function's body and its lambda arguments are copied into each call site, so no `Function` object is allocated and no extra call happens; `noinline` keeps one lambda as a real object, and `crossinline` forbids a non-local `return` from a lambda run in another context.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-does-inline-do-in-kotlin-what-are-noinline-and-crossinline-for/)

### 6. This `inline` helper does not compile: what is the compiler protecting you from, and what are the two ways to fix it?

```kotlin
inline fun runOnUi(block: () -> Unit) {
    Handler(Looper.getMainLooper()).post {
        block()
    }
}

fun save() {
    runOnUi { if (isFinishing) return }
}
```

The lambda is inlined into `save()`, where a bare `return` means "return from `save`", but `post` runs it later inside a `Runnable`, when `save` has long returned, so the compiler rejects it: "Can't inline 'block' here: it may contain non-local returns".

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63917)

### 7. What is `reified`, why does it only work with `inline` functions, and can Java call such a function?

`reified` makes a type parameter available at runtime: because the inline body is copied into each call site, the compiler substitutes the concrete type there, so `T::class`, `is T` and `as T` work.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-is-reified-why-does-it-only-work-with-inline-functions/)

### 8. How do property delegates work, and when would you use `lazy`, `observable`, `vetoable`, `notNull` or `by map`?

`val x by d` hands the property's getter and setter to the object `d`: the compiler stores `d` in a hidden field and turns every read into `d.getValue(this, ::x)` and every write into `d.setValue(this, ::x, value)`.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/how-do-property-delegates-work/)

### 9. Is `by lazy` thread-safe, and what do the `LazyThreadSafetyMode` options change?

Yes by default: `lazy { }` uses `SYNCHRONIZED`, so the initializer runs exactly once even if several threads read the property at the same moment; the other two modes trade that guarantee for less locking.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/is-by-lazy-thread-safe/)

### 10. Find the bug: `add()` puts the item in the cart, but the screen never re-renders; only `clear()` updates it.

```kotlin
class CartStore(private val onChange: (List<String>) -> Unit) {
    var items: MutableList<String> by Delegates.observable(mutableListOf()) { _, _, new ->
        onChange(new)
    }
        private set

    fun add(item: String) {
        items.add(item)
    }

    fun clear() {
        items = mutableListOf()
    }
}
```

`Delegates.observable` fires only when the property is reassigned, and `items.add(item)` mutates the same list through the getter, so the callback never runs and the screen misses every addition; `clear()` works only because it assigns a new list.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63920)

### 11. What is a value class in Kotlin, and in which cases does it still allocate a wrapper object?

`@JvmInline value class UserId(val raw: Long)` is a distinct type at compile time, but at runtime the compiler uses the underlying `Long` directly wherever it can, so you get type safety without an object per value.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-is-a-value-class-in-kotlin-and-in-which-cases-does-it-still-allocate/)

### 12. What do `@JvmStatic`, `@JvmOverloads`, `@JvmField` and `@JvmName` do for Java callers of your Kotlin code?

They change the JVM shape of a Kotlin declaration so Java can call it naturally: a real static method, the overloads that default arguments imply, a plain field, or a different JVM name.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-do-jvmstatic-jvmoverloads-jvmfield-and-jvmname-do-for-java-callers-of-your/)

### 13. A property declared as non-null `String` held null at runtime and crashed: how did the null get past the compiler?

Kotlin's null safety covers only code the Kotlin compiler checked; nulls slip in through Java platform types, reflection-based deserialization, `!!` and `lateinit`, unchecked generics and initialization order.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/a-property-declared-as-non-null-string-held-null-at-runtime-and-crashed/)

### 14. How do annotations and code generation work in Kotlin: what does retention control, and why move from kapt to KSP?

An annotation is metadata on a declaration; its retention decides where it survives (source only, the class file, or runtime reflection), and annotation processors read it at compile time to generate code, which is how Room, Hilt and Moshi codegen work.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/how-do-annotations-and-code-generation-work-in-kotlin/)

### 15. Why does the compiler demand `@OptIn(...)` before some API calls, and how do you declare an opt-in marker of your own?

Opt-in marks an API as experimental or dangerous: its author annotates it with a marker, and every caller must acknowledge that marker in code, so a breaking change can only hit people who accepted the risk.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63904)

### 16. You made a public library function `inline`: it no longer compiles against an internal helper, and old callers keep running the previous body. Why?

The body of an inline function is copied into every call site, so it becomes part of your published binary surface: it may only touch declarations the caller can see, and callers keep the copy they were compiled against until they are rebuilt.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63911)

### 17. Find the bug: after a while, every other thread that calls `refresh()` blocks on this lock forever.

```kotlin
inline fun <T> ReentrantLock.guarded(block: () -> T): T {
    lock()
    return block().also { unlock() }
}

class TokenCache(private val api: Api) {
    private val lock = ReentrantLock()
    private var token: String? = null

    fun refresh() {
        lock.guarded {
            if (token != null) return // already fresh
            token = api.fetchToken()
        }
    }
}
```

`guarded` unlocks only after `block` returns normally. The early `return` in `refresh()` is a non-local return from an inlined lambda: it leaves `refresh()` directly, skips `unlock()` and the lock stays held for good. An exception from `fetchToken()` does the same.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63921)

### 18. Your `inline fun <reified T> fromJson(s: String): T` returns a list of `LinkedTreeMap` for `fromJson<List<User>>()`: where exactly does `reified` stop?

`reified` captures the call site's class, not its type arguments: for `T = List<User>`, `T::class` is just `List`, so Gson is told to build a list and fills it with its default `LinkedTreeMap`s, and the `ClassCastException` lands wherever you first read a field.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63914)

### 19. Two properties in one class declared `by shared` end up holding the same value: what does `by` actually store, and how should a delegate know which property it serves?

`by expr` evaluates the expression once per property and stores the result in a hidden field, so two properties handed the same delegate object share every field that object holds; the only thing that tells them apart at call time is the `KProperty` passed to `getValue`/`setValue`.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63912)

### 20. How do you build a type-safe DSL in Kotlin, and what does `@DslMarker` protect you from?

A Kotlin DSL is ordinary code built on lambdas with receiver: a function takes `block: Builder.() -> Unit`, creates the builder, runs the block with the builder as `this`, and returns the result, while `@DslMarker` stops nested blocks from silently calling an outer builder.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-3904)

### 21. Why does a smart cast survive `if (!s.isNullOrEmpty())` but disappear through an identical helper you wrote yourself?

The standard library function declares a contract (a promise to the compiler about what its return value implies about its arguments), while your helper is an opaque call, so the compiler cannot know that `false` means "not null" and drops the smart cast.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/#q-63903)

### 22. What are context parameters in Kotlin, and what problem do they solve that an extra function argument does not?

A context parameter is a dependency a function declares but nobody passes explicitly: the compiler fills it from a matching context already in scope, so ambient things like a logger or a transaction stop being threaded through every signature.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-are-context-parameters-in-kotlin/)

### 23. What changed with the K2 compiler and Kotlin 2.x, and what does it mean for an Android project?

Kotlin 2.0 made K2, a rewritten compiler frontend, the default: faster analysis and smarter smart casts with almost no source changes, and the 2.x releases since then use it to ship new language features on a regular cadence.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-changed-with-the-k2-compiler-and-kotlin-2-x/)
