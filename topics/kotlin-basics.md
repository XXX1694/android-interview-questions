# Kotlin Basics interview questions

val/var, types, null safety, control flow, functions, lambdas. Junior · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kotlin-basics/)** · [All Android topics](../README.md#all-topics)

### 1. What are the advantages of Kotlin over Java for Android, and what are its drawbacks?

Kotlin removes whole classes of Java bugs and boilerplate (nullability in the type system, data classes, coroutines) while running on the same JVM and calling Java directly; the price is build time, some hidden runtime costs and a weak spot at the Java boundary.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-are-the-advantages-of-kotlin-over-java-for-android/)

### 2. What is the difference between `val`, `var` and `const val` in Kotlin?

`val` is a read-only reference assigned once, `var` can be reassigned, and `const val` is a compile-time constant whose value the compiler copies into every place that uses it.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-is-the-difference-between-val-var-and-const-val-in-kotlin/)

### 3. How does null safety work in Kotlin: nullable types, `?.`, `?:`, `!!` and `let`?

Nullability is part of the type: a `String` can never hold null, a `String?` can, and the compiler will not let you use a `String?` as a `String` until you have handled the null case.

[Full answer →](https://irbisa.com/topic/kotlin-basics/how-does-null-safety-work-in-kotlin/)

### 4. What does `describe(null)` print here, line by line?

```kotlin
fun describe(name: String?) {
    println(name?.length)
    println(name?.length ?: -1)
    println(name.isNullOrEmpty())
    println("Hello, $name")
    println(name!!.length)
}

fun main() {
    describe(null)
}
```

It prints `null`, `-1`, `true` and `Hello, null`, and then the last line throws NullPointerException: only `!!` crashes, every other operator here handles null on purpose.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63717)

### 5. `lateinit` vs `by lazy`: when do you use each, and how do you check that a `lateinit` property is initialized?

`lateinit var` is for a non-null value that something else assigns later, such as Hilt or `onCreate`; `by lazy` is for a `val` that computes itself on first read and caches the result. `::prop.isInitialized` checks a `lateinit`.

[Full answer →](https://irbisa.com/topic/kotlin-basics/lateinit-vs-by-lazy/)

### 6. What is the difference between `==` and `===` in Kotlin?

`==` checks structural equality by calling `equals()`, while `===` checks referential identity: whether both references point to the very same object.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-is-the-difference-between-and-in-kotlin/)

### 7. How does `when` work as an expression in Kotlin, and when must it be exhaustive?

`when` is Kotlin's `switch`, but it is an expression that returns the value of the matching branch; when you use that value, the branches must cover every input, through `else` or by listing every case of an enum, sealed type or `Boolean`.

[Full answer →](https://irbisa.com/topic/kotlin-basics/how-does-when-work-as-an-expression-in-kotlin/)

### 8. How do ranges work in Kotlin: `..`, `..<`, `until`, `downTo` and `step`?

A range `start..end` includes both ends; `..<` and `until` exclude the end, `downTo` counts backwards, and `step` changes the stride.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63708)

### 9. What are lambdas and higher-order functions in Kotlin, and what does a lambda compile to?

A lambda is a function literal such as `{ x: Int -> x * 2 }` that you can store or pass around; a higher-order function takes a function as a parameter or returns one, like `filter`, `map` or your own `retry(block: () -> Boolean)`.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-are-lambdas-and-higher-order-functions-in-kotlin/)

### 10. What does this counter code print, and where does `count` live after `makeCounter()` returns?

```kotlin
fun makeCounter(): () -> Int {
    var count = 0
    return { ++count }
}

fun main() {
    val first = makeCounter()
    val second = makeCounter()
    println(first())
    println(first())
    println(second())
}
```

It prints `1`, `2`, `1`: each call to `makeCounter()` creates its own `count`, and the returned lambda captures it, so `first` and `second` keep separate counters that outlive the function call.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63718)

### 11. How do default and named arguments work in Kotlin, and how do they replace the Builder pattern?

A parameter can declare a default value, so callers pass only what differs, and any argument can be passed by name; together they replace telescoping constructors and most hand-written Builders.

[Full answer →](https://irbisa.com/topic/kotlin-basics/how-do-default-and-named-arguments-work-in-kotlin/)

### 12. What is the difference between `List` and `MutableList`, and between a `val` mutable list and a `var` read-only list?

`List` is a read-only interface with no `add` or `remove`, `MutableList` adds them; `val` vs `var` is a separate choice: it decides whether the variable can point to another list, not whether the list can change.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-is-the-difference-between-list-and-mutablelist-and-between-a-val-mutable/)

### 13. What do `map`, `flatMap`, `fold`, `reduce`, `groupBy`, `associateBy`, `partition` and `zip` do on a Kotlin collection?

They are standard-library extensions that build a new collection or value without changing the original: `map` converts each element, `fold`/`reduce` combine all elements into one value, and the rest regroup elements into lists, maps or pairs.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-do-map-flatmap-fold-reduce-groupby-associateby-partition-and-zip/)

### 14. When do you use an `Array` instead of a `List`, and why does `arrayOf(1, 2) == arrayOf(1, 2)` return false?

Arrays are fixed-size JVM arrays that compare by reference, so `==` is false for two arrays with the same contents; use `List` by default and arrays only where an API, `vararg` or primitive performance needs them.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63713)

### 15. How do destructuring declarations work in Kotlin?

`val (a, b) = obj` calls `obj.component1()` and `obj.component2()` in order; the names you write do not matter, only the position.

[Full answer →](https://irbisa.com/topic/kotlin-basics/how-do-destructuring-declarations-work-in-kotlin/)

### 16. Why is building a string with `+=` in a loop slow, and what do you use instead?

`String` is immutable, so each `+=` allocates a new string and copies every character so far: n appends cost O(n²); `StringBuilder`, usually through `buildString { }` or `joinToString()`, appends into one growing buffer.

[Full answer →](https://irbisa.com/topic/kotlin-basics/why-is-building-a-string-with-in-a-loop-slow/)

### 17. What are smart casts in Kotlin, when does the compiler refuse them, and how do `as` and `as?` differ?

After a check such as `x is String` or `x != null`, the compiler treats `x` as the narrower type in that branch without an explicit cast, but only when it can prove the value cannot change between the check and the use.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-3706)

### 18. Find the bug: a signed-in user who opens the profile for the first time also sees the guest banner.

```kotlin
data class User(val id: String, val name: String)

class ProfileScreen {
    private val lastSeenName = mutableMapOf<String, String>()

    fun render(user: User?) {
        user?.let { lastSeenName.put(it.id, it.name) } ?: showGuestBanner()
        showGreeting(user?.name ?: "guest")
    }

    private fun showGuestBanner() = println("Sign in to sync your progress")
    private fun showGreeting(name: String) = println("Hello, $name")
}
```

`?.let { } ?: showGuestBanner()` checks the result of the lambda, not `user`: `lastSeenName.put()` returns the previous value, which is null on a first visit, so a signed-in user sees the guest banner too.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63719)

### 19. Can a `val` property return a different value each time you read it?

Yes, `val` only means there is no setter; a `val` with a custom getter has no backing field and runs the getter on every read, so it can return a new value each time.

[Full answer →](https://irbisa.com/topic/kotlin-basics/can-a-val-property-return-a-different-value-each-time-you-read-it/)

### 20. Find the bug: after one user logs out and another signs in, every request fails with 401 until the app is restarted.

```kotlin
data class Request(val path: String, val headers: Map<String, String>)

class Session {
    var token: String? = null              // replaced on every login
}

class ApiClient(private val session: Session) {  // one instance for the app
    private val authHeader by lazy { "Bearer ${session.token}" }

    fun request(path: String): Request =
        Request(path, headers = mapOf("Authorization" to authHeader))
}
```

`by lazy` computes `authHeader` once, on the first request, and caches it for the life of the single `ApiClient`, so after a re-login every request still sends the previous user's token and the server answers 401.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63720)

### 21. Does Kotlin have primitive types, and when does an `Int` get boxed?

Kotlin has no separate primitive types in the language (`Int` looks like any class), but the compiler stores a non-null `Int`, `Long`, `Double` or `Boolean` as a JVM primitive wherever it can and boxes it only when an object is required.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63704)

### 22. What are `Any`, `Unit` and `Nothing` in Kotlin, and how many instances of each can exist?

`Any` is the root of all non-null types with any number of instances, `Unit` has exactly one instance and plays the role of Java's `void`, and `Nothing` has no instances at all: it is the type of an expression that never completes.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-are-any-unit-and-nothing-in-kotlin/)

### 23. Does Kotlin have checked exceptions, and how do you signal and handle failures instead?

No, nothing in a Kotlin signature forces the caller to catch, so expected failures go into the return type (a sealed result or `Result<T>`), and exceptions are kept for bugs and truly exceptional conditions.

[Full answer →](https://irbisa.com/topic/kotlin-basics/does-kotlin-have-checked-exceptions/)

### 24. What does this `forEach` code print, and how do you make it skip only the blank item?

```kotlin
fun printVisible(items: List<String>) {
    items.forEach {
        if (it.isBlank()) return
        println(it)
    }
    println("done")
}

fun main() {
    printVisible(listOf("a", " ", "b"))
}
```

It prints only `a`: `forEach` is an inline function, so a bare `return` inside its lambda returns from `printVisible` itself, and neither `b` nor `done` is printed. Writing `return@forEach` skips just the current item.

[Full answer →](https://irbisa.com/topic/kotlin-basics/#q-63711)
