# Kotlin OOP & Functional interview questions

Classes, data classes, sealed classes, objects, extension functions, scope functions. Junior · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kotlin-oop/)** · [All Android topics](../README.md#all-topics)

### 1. What is a `data class`, what does the compiler generate for it, and what are its limits?

A `data class` is a class meant to hold values: from the properties of its primary constructor the compiler generates `equals()`/`hashCode()`, `toString()`, `copy()` and `componentN()` for destructuring.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-a-data-class-what-does-the-compiler-generate-for-it/)

### 2. What are sealed classes and sealed interfaces, and how do they make `when` exhaustive?

A sealed class or interface has a closed set of direct subtypes known at compile time, so a `when` over it covers every case without `else`, and the compiler flags every such `when` the day you add a new subtype.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-are-sealed-classes-and-sealed-interfaces/)

### 3. What is an `enum class`, can its constants hold data, and when is a sealed class the better choice?

An `enum class` is a fixed set of named instances of one type; constants can have constructor properties, methods and even per-constant overrides, but they all share one shape and each exists exactly once.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-an-enum-class-can-its-constants-hold-data/)

### 4. What is the difference between an abstract class and an interface in Kotlin, and why are classes final by default?

An abstract class can hold state and has a constructor, but you extend only one; an interface holds no state, but a class can implement many, and both may contain implemented methods.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-the-difference-between-an-abstract-class-and-an-interface-in-kotlin/)

### 5. What are the four OOP principles, and what is the difference between overloading and overriding?

The four principles are encapsulation, abstraction, inheritance and polymorphism; overloading is one name with different parameters, chosen at compile time, overriding is a subclass replacing a method, chosen at runtime by the real type.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-are-the-four-oop-principles/)

### 6. Which visibility modifiers does Kotlin have, and what does `internal` actually cover?

Kotlin has `public` (the default), `private`, `protected` and `internal`; `internal` means visible anywhere in the same module (one set of files compiled together, such as a Gradle module's `main` source set).

[Full answer →](https://irbisa.com/topic/kotlin-oop/which-visibility-modifiers-does-kotlin-have/)

### 7. What are extension functions and properties, how are they compiled, and can they access private members?

An extension adds a function or property to an existing type without changing its source; it compiles to a static method that takes the receiver as its first parameter, so it sees only the receiver's public and internal members, never private ones.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-are-extension-functions-and-properties-how-are-they-compiled/)

### 8. What is an `infix` function, and what rules must it follow?

An `infix` function is a member or extension with exactly one parameter that can be called without the dot and parentheses: `a to b` instead of `a.to(b)`.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-an-infix-function/)

### 9. What is the difference between the scope functions `let`, `run`, `with`, `apply` and `also`?

They all run a block on an object and differ in two things: whether the object is `this` or `it` inside the block, and whether the call returns the object itself or the block's result.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-the-difference-between-the-scope-functions-let-run-with-apply-and-also/)

### 10. What is the `equals`/`hashCode` contract, and why must you override both together?

Equal objects must return equal `hashCode` values; override only `equals` and a `HashSet` or `HashMap` usually looks in the wrong bucket and fails to find an object equal to one already stored.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-the-equals-hashcode-contract/)

### 11. What is the difference between a nested class and an `inner` class in Kotlin, and how can `inner` leak a Fragment?

A nested class has no reference to an outer instance (Java's `static` nested class), while an `inner` class stores a hidden reference to it, so it can use outer members but also keeps the outer object alive.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-the-difference-between-a-nested-class-and-an-inner-class-in-kotlin/)

### 12. What does this code print, and what does each of `apply`, `also`, `let` and `run` return?

```kotlin
val list = mutableListOf(1, 2)

val a = list.apply { add(3) }
val b = list.also { it.add(4) }.size
val c = list.let { it.add(5) }
val d = list.run { size }

println(a)
println("$b $c $d")
```

It prints `[1, 2, 3, 4, 5]` and then `4 true 5`: `apply` and `also` return the receiver, while `let` and `run` return the last expression of the block.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63821)

### 13. What is the difference between `class`, `object` and `companion object`, and is an `object` singleton thread-safe?

A `class` is a blueprint you instantiate as often as you like, an `object` is a singleton declared and created in one step, and a `companion object` is a singleton attached to a class that holds what Java would make `static`.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-the-difference-between-class-object-and-companion-object/)

### 14. In what order do the companion object, property initializers, `init` blocks and a secondary constructor run?

The companion object is initialized once, when the class is first loaded; for each instance the superclass is built first, then property initializers and `init` blocks run in the order they appear in the class body, and a secondary constructor's own body runs last.

[Full answer →](https://irbisa.com/topic/kotlin-oop/in-what-order-do-the-companion-object-property-initializers-init-blocks/)

### 15. What does this code print, and what does it tell you about `copy()` on a `data class`?

```kotlin
data class Cart(val owner: String, val items: MutableList<String>)

val original = Cart("ann", mutableListOf("tea"))
val copy = original.copy(owner = "bob")
copy.items += "milk"

println(original.items)
println(original == copy)
println(original.items === copy.items)
```

It prints `[tea, milk]`, `false`, `true`: `copy()` is shallow, so both carts point to the same `MutableList`, and adding to the copy's list changes the original.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63819)

### 16. What does this code print, and how are extension functions dispatched compared to member functions?

```kotlin
open class Shape { open fun name() = "Shape" }
class Circle : Shape() { override fun name() = "Circle" }

fun Shape.label() = "shape"
fun Circle.label() = "circle"
fun Circle.name() = "extension"

fun main() {
  val s: Shape = Circle()
  println(s.name())
  println(s.label())
  println(Circle().name())
}
```

It prints `Circle`, `shape`, `Circle`: members are dispatched by the runtime type, extensions by the declared type, and a member always beats an extension with the same signature.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63820)

### 17. Find the bug: finished downloads never leave `active`, and `activeCount()` only grows.

```kotlin
data class Download(val url: String, var progress: Int = 0)

class DownloadTracker {
    private val active = HashSet<Download>()

    fun start(url: String): Download =
        Download(url).also { active += it }

    fun onProgress(d: Download, percent: Int) { d.progress = percent }
    fun finish(d: Download) { active.remove(d) }
    fun activeCount() = active.size
}
```

`progress` is a constructor `var` of a `data class`, so it is part of `hashCode`; once `onProgress` changes it, `remove(d)` looks under a different hash, finds nothing, and every finished download stays in `active` forever.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63824)

### 18. Why does `for (d in downloads) if (d.done) downloads.remove(d)` throw `ConcurrentModificationException` on one thread, and how do you fix it?

The list's iterator remembers a modification count when the loop starts and checks it on every `next()`; removing through the list itself changes that count, so the next step of the loop usually throws.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63809)

### 19. What is a callable reference (`::`), and what does a bound reference like `viewModel::onSubmit` capture?

`::` turns an existing function, property or constructor into a function value; a bound reference (`obj::method`) captures that object when the reference is created, while an unbound one (`Type::method`) takes the receiver as its first parameter.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63814)

### 20. How does operator overloading work in Kotlin, and how do you make `+`, `[]` and `in` work on your own type?

Each operator maps to a function with a fixed name, and marking that function `operator` is the whole opt-in: `a + b` calls `a.plus(b)`, `a[i]` calls `a.get(i)`, `x in a` calls `a.contains(x)`.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63806)

### 21. What is the difference between a `Sequence` pipeline and a `List` pipeline, and when does `asSequence()` hurt?

A `Sequence` runs each element through the whole chain lazily, only when a terminal operation like `toList()` or `first()` runs, while a `List` chain finishes every step for all elements and allocates an intermediate list per step.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63822)

### 22. What is SAM conversion, and what does `fun interface` add for Kotlin interfaces?

SAM conversion lets you pass a lambda where an interface with a single abstract method is expected; Java interfaces get it automatically, a Kotlin interface needs the `fun interface` modifier.

[Full answer →](https://irbisa.com/topic/kotlin-oop/#q-63823)

### 23. Why is composition often preferred over inheritance, and how does Kotlin's `by` interface delegation support it?

Inheritance ties a subclass to its parent's implementation, so a change in the base class can break subclasses; composition keeps the collaborator behind an interface, and `class LoggingRepo(inner: Repo) : Repo by inner` makes the compiler write every forwarding method for you.

[Full answer →](https://irbisa.com/topic/kotlin-oop/why-is-composition-often-preferred-over-inheritance/)

### 24. What are the SOLID principles? Give an Android example of each and one violation.

SOLID is five rules for classes that stay easy to change: single responsibility, open/closed, Liskov substitution, interface segregation and dependency inversion.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-are-the-solid-principles/)

### 25. Is Singleton an anti-pattern on Android, and how do you keep one instance without a global `object`?

Singleton is not an anti-pattern by itself, but a global `object` that code calls directly is hidden global state: callers do not declare it, tests cannot swap it, and it lives for the whole process.

[Full answer →](https://irbisa.com/topic/kotlin-oop/is-singleton-an-anti-pattern-on-android/)
