# Android Interview Questions and Answers

[Русская версия](README.ru.md)

835 Android, Kotlin and Jetpack Compose interview questions across 40 topics, from junior to senior, each with a short answer. Every question links to its full answer and code on **[irbisa.com](https://irbisa.com/android/)**, where you can also practice them with spaced repetition, timed mock interviews and a 5-minute diagnostic that finds your weak topics.

**By level:** [Junior Android](https://irbisa.com/android/junior/) · [Middle Android](https://irbisa.com/android/middle/) · [Senior Android](https://irbisa.com/android/senior/)

## Contents

- [Most asked questions](#most-asked-questions)
- [All topics](#all-topics)
- [Practice](#practice)

## Most asked questions

The Android questions that come up most often in real interviews.

### 1. What is the difference between `val`, `var` and `const val` in Kotlin?

`val` is a read-only reference assigned once, `var` can be reassigned, and `const val` is a compile-time constant whose value the compiler copies into every place that uses it.

[Full answer →](https://irbisa.com/topic/kotlin-basics/what-is-the-difference-between-val-var-and-const-val-in-kotlin/) · [Kotlin Basics](topics/kotlin-basics.md)

### 2. What is a `data class`, what does the compiler generate for it, and what are its limits?

A `data class` is a class meant to hold values: from the properties of its primary constructor the compiler generates `equals()`/`hashCode()`, `toString()`, `copy()` and `componentN()` for destructuring.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-a-data-class-what-does-the-compiler-generate-for-it/) · [Kotlin OOP & Functional](topics/kotlin-oop.md)

### 3. What are sealed classes and sealed interfaces, and how do they make `when` exhaustive?

A sealed class or interface has a closed set of direct subtypes known at compile time, so a `when` over it covers every case without `else`, and the compiler flags every such `when` the day you add a new subtype.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-are-sealed-classes-and-sealed-interfaces/) · [Kotlin OOP & Functional](topics/kotlin-oop.md)

### 4. What are the four OOP principles, and what is the difference between overloading and overriding?

The four principles are encapsulation, abstraction, inheritance and polymorphism; overloading is one name with different parameters, chosen at compile time, overriding is a subclass replacing a method, chosen at runtime by the real type.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-are-the-four-oop-principles/) · [Kotlin OOP & Functional](topics/kotlin-oop.md)

### 5. What is the difference between the scope functions `let`, `run`, `with`, `apply` and `also`?

They all run a block on an object and differ in two things: whether the object is `this` or `it` inside the block, and whether the call returns the object itself or the block's result.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-the-difference-between-the-scope-functions-let-run-with-apply-and-also/) · [Kotlin OOP & Functional](topics/kotlin-oop.md)

### 6. What is the difference between `class`, `object` and `companion object`, and is an `object` singleton thread-safe?

A `class` is a blueprint you instantiate as often as you like, an `object` is a singleton declared and created in one step, and a `companion object` is a singleton attached to a class that holds what Java would make `static`.

[Full answer →](https://irbisa.com/topic/kotlin-oop/what-is-the-difference-between-class-object-and-companion-object/) · [Kotlin OOP & Functional](topics/kotlin-oop.md)

### 7. What is Jetpack Compose, and how is it different from the View system?

Jetpack Compose is Android's declarative UI toolkit: you write `@Composable` Kotlin functions that describe the UI for the current state, and Compose calls them again when that state changes.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-jetpack-compose/) · [Jetpack Compose Fundamentals](topics/compose-fundamentals.md)

### 8. What is recomposition, when does it happen, and how does Compose decide what to re-run?

Recomposition is Compose calling composable functions again when state they read has changed, so the UI matches the new state. Only the scopes that read the changed state re-run, and children whose arguments did not change are skipped.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-recomposition-when-does-it-happen/) · [Jetpack Compose Fundamentals](topics/compose-fundamentals.md)

### 9. What are the four main Android app components, and why is `Application` not one of them?

Activity, Service, BroadcastReceiver and ContentProvider. Each is declared in the manifest and is an entry point the system itself can start into your app; `Application` is not an entry point, only the process-wide object created before any of them.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-are-the-four-main-android-app-components/) · [Android Fundamentals](topics/android-fundamentals.md)

### 10. Walk through the Activity lifecycle: why does `setContentView()` go in `onCreate()`, and when is `onDestroy()` called without `onPause()`/`onStop()`?

`onCreate → onStart → onResume` bring an Activity up, `onPause → onStop → onDestroy` take it down. `onCreate` runs once per instance, so one-time setup such as `setContentView()` belongs there. A routing Activity that calls `finish()` in `onCreate` goes straight to `onDestroy`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/walk-through-the-activity-lifecycle/) · [Android Fundamentals](topics/android-fundamentals.md)

### 11. What happens to an Activity on screen rotation, and where do you keep state so it survives: `ViewModel`, `onSaveInstanceState` or `rememberSaveable`?

Rotation is a configuration change: the Activity is destroyed and recreated with the new resources, so its fields are lost. A `ViewModel` survives the recreation, and the saved-state `Bundle` (`onSaveInstanceState`, `SavedStateHandle`, `rememberSaveable`) also survives process death.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-happens-to-an-activity-on-screen-rotation/) · [Android Fundamentals](topics/android-fundamentals.md)

### 12. What is an `Intent`: explicit vs implicit, how does the system resolve an implicit one, and how do you get a result back?

An `Intent` is a message asking the system to start a component. An explicit intent names the exact class; an implicit one names an action and data, and the system finds an app whose `<intent-filter>` matches.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-an-intent/) · [Android Fundamentals](topics/android-fundamentals.md)

### 13. What is a Fragment, how is its lifecycle tied to the host Activity, and why does it have a separate `viewLifecycleOwner`?

A Fragment is a reusable piece of UI with its own lifecycle that lives inside an Activity. Its state can never be ahead of the host's, and its view can be destroyed while the Fragment object lives on, so the view has its own lifecycle: `viewLifecycleOwner`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-a-fragment-how-is-its-lifecycle-tied-to-the-host-activity/) · [Android Fundamentals](topics/android-fundamentals.md)

### 14. Why do you pass objects between screens as `Parcelable` rather than `Serializable`, and why can a big `Bundle` throw `TransactionTooLargeException`?

Extras and saved state are flattened into a `Parcel` and sent through Binder; `Parcelable` is the explicit, fast format, `Serializable` is reflection-based and slower. Binder's buffer is about 1 MB per process, so a big Bundle throws `TransactionTooLargeException`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/why-do-you-pass-objects-between-screens-as-parcelable-rather-than-serializable/) · [Android Fundamentals](topics/android-fundamentals.md)

### 15. Give me a quick overview of your Android experience and what you are working on right now.

Cover the **app you work on today**, the earlier experience that shaped you as an Android developer, and why this role is the step you want, in about two minutes.

[Full answer →](https://irbisa.com/topic/android-behavioral-interview/give-me-a-quick-overview-of-your-android-experience-and-what-you-are-working/) · [Behavioral Interview](topics/android-behavioral-interview.md)

### 16. What is pushing you to change jobs, and why this Android team in particular?

Explain the move with one **forward-looking reason** and two concrete things about this team, so the interviewer believes you would not leave them for the same cause.

[Full answer →](https://irbisa.com/topic/android-behavioral-interview/what-is-pushing-you-to-change-jobs/) · [Behavioral Interview](topics/android-behavioral-interview.md)

### 17. Describe an Android project you are proud of and the part you personally built.

Pick a project where **Android's constraints shaped the design**, such as process death, background limits or flaky networks, and show the decisions that were yours and the result.

[Full answer →](https://irbisa.com/topic/android-behavioral-interview/describe-an-android-project-you-are-proud-of-and-the-part-you-personally-built/) · [Behavioral Interview](topics/android-behavioral-interview.md)

### 18. What salary do you have in mind for this Android role?

Name a **range you have researched** for Android engineers at your level, state the basis (gross or after tax, monthly or yearly), and say the final number rests on the whole offer.

[Full answer →](https://irbisa.com/topic/android-behavioral-interview/what-salary-do-you-have-in-mind-for-this-android-role/) · [Behavioral Interview](topics/android-behavioral-interview.md)

### 19. What does `inline` do in Kotlin, what are `noinline` and `crossinline` for, and when is `inline` a bad idea?

An `inline` function's body and its lambda arguments are copied into each call site, so no `Function` object is allocated and no extra call happens; `noinline` keeps one lambda as a real object, and `crossinline` forbids a non-local `return` from a lambda run in another context.

[Full answer →](https://irbisa.com/topic/kotlin-advanced/what-does-inline-do-in-kotlin-what-are-noinline-and-crossinline-for/) · [Kotlin Advanced](topics/kotlin-advanced.md)

### 20. What are coroutines, how do they differ from threads, and why are they called lightweight?

A coroutine is a computation that can suspend: at a suspension point it releases its thread and resumes later, possibly on another thread. A thread is an OS resource with its own stack; a suspended coroutine is a small object on the heap, so 100,000 of them fit on a handful of threads.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-are-coroutines-how-do-they-differ-from-threads/) · [Kotlin Coroutines](topics/kotlin-coroutines.md)

### 21. What does the `suspend` keyword actually do, and what does the compiler turn a suspend function into?

`suspend` marks a function that may pause without blocking its thread. The compiler rewrites it in continuation-passing style: it gets a hidden `Continuation` parameter, returns either the result or `COROUTINE_SUSPENDED`, and its body becomes a state machine with one state per suspension point.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-does-the-suspend-keyword-actually-do/) · [Kotlin Coroutines](topics/kotlin-coroutines.md)

### 22. What is the difference between `remember` and `rememberSaveable`: what survives recomposition, rotation and process death?

`remember` keeps a value across recompositions only; `rememberSaveable` also writes it into saved instance state, so it survives a configuration change and process death.

[Full answer →](https://irbisa.com/topic/compose-state/what-is-the-difference-between-remember-and-remembersaveable/) · [Compose State](topics/compose-state.md)

### 23. What is state hoisting, what is the difference between stateful and stateless composables, and where should state live?

State hoisting moves state out of a composable into its caller: the composable becomes stateless, receiving the current `value` and an `onValueChange` callback, while a stateful one owns its state with `remember` inside.

[Full answer →](https://irbisa.com/topic/compose-state/what-is-state-hoisting-what-is-the-difference-between-stateful-and-stateless/) · [Compose State](topics/compose-state.md)

### 24. What are side effects in Compose, and when do you use `LaunchedEffect`, `DisposableEffect`, `SideEffect` and `produceState`?

A side effect is anything that changes the world outside the composable; because a composable body can re-run at any time, effects go through effect APIs that start, restart and clean up in step with the composition.

[Full answer →](https://irbisa.com/topic/compose-state/what-are-side-effects-in-compose/) · [Compose State](topics/compose-state.md)

### 25. MVC, MVP, MVVM and MVI on Android: what actually differs, and which one does a Compose app end up with?

They differ in how the UI learns that something changed: MVC and MVP push changes into the view through method calls, MVVM exposes observable state, and MVI narrows that to one immutable state object changed only through declared actions.

[Full answer →](https://irbisa.com/topic/android-architecture/mvc-mvp-mvvm-and-mvi-on-android/) · [Android Architecture](topics/android-architecture.md)

### 26. What is Clean Architecture on Android: which layers does it have, what is the dependency rule, and where do UseCases live?

Code is split into presentation, domain and data layers, and dependencies point only inward: the UI depends on the domain, the data layer implements interfaces the domain declares, and the domain imports nothing from Android, Retrofit or Room.

[Full answer →](https://irbisa.com/topic/android-architecture/what-is-clean-architecture-on-android/) · [Android Architecture](topics/android-architecture.md)

### 27. What ways are there to store data on Android, and when do you use each?

Pick by the shape of the data: DataStore for small settings, Room for structured data you query, app-private files for blobs and documents, MediaStore or the system picker for files the user should see, and the Keystore for the keys that encrypt the rest.

[Full answer →](https://irbisa.com/topic/android-persistence/what-ways-are-there-to-store-data-on-android/) · [Android Persistence](topics/android-persistence.md)

### 28. What is Room, what are its main parts, and why use it instead of raw SQLite?

Room is the Jetpack layer over SQLite: you describe tables with `@Entity`, queries with `@Dao` and the database with `@Database`, and Room generates the code and checks your SQL at compile time.

[Full answer →](https://irbisa.com/topic/android-persistence/what-is-room-what-are-its-main-parts/) · [Android Persistence](topics/android-persistence.md)

### 29. What is dependency injection, and how does it relate to Dependency Inversion, IoC and a service locator?

Dependency injection means a class receives its dependencies from outside, usually through the constructor, instead of creating them or fetching them from a global.

[Full answer →](https://irbisa.com/topic/android-di/what-is-dependency-injection/) · [Android Dependency Injection](topics/android-di.md)

### 30. What is a `Service`, how do started, bound and foreground services differ, and on which thread does a Service run?

A `Service` is an app component for work without a UI. It runs on the main thread and creates no thread of its own. A started service runs until it is stopped, a bound one lives while clients are bound, and a foreground service is a started one with a visible notification.

[Full answer →](https://irbisa.com/topic/android-background-work/what-is-a-service-how-do-started-bound-and-foreground-services-differ/) · [Background Work & Services](topics/android-background-work.md)

## All topics

| Topic | Level | Questions |
|---|---|---:|
| [Kotlin Basics](topics/kotlin-basics.md) | Junior | 24 |
| [Kotlin OOP & Functional](topics/kotlin-oop.md) | Junior | 25 |
| [Jetpack Compose Fundamentals](topics/compose-fundamentals.md) | Junior | 23 |
| [Android Fundamentals](topics/android-fundamentals.md) | Junior | 26 |
| [Git & Team Workflow](topics/android-git-workflow.md) | Junior | 18 |
| [Behavioral Interview](topics/android-behavioral-interview.md) | Junior | 17 |
| [Kotlin Advanced](topics/kotlin-advanced.md) | Middle | 23 |
| [Kotlin Coroutines](topics/kotlin-coroutines.md) | Middle | 17 |
| [Compose State](topics/compose-state.md) | Middle | 20 |
| [Android Architecture](topics/android-architecture.md) | Middle | 23 |
| [Android Networking](topics/android-networking.md) | Middle | 25 |
| [Android Persistence](topics/android-persistence.md) | Middle | 24 |
| [Android Dependency Injection](topics/android-di.md) | Middle | 24 |
| [Android Testing](topics/android-testing.md) | Middle | 20 |
| [Background Work & Services](topics/android-background-work.md) | Middle | 22 |
| [Views, Layouts & RecyclerView](topics/android-views-recyclerview.md) | Middle | 26 |
| [Android Navigation](topics/android-navigation.md) | Middle | 21 |
| [Notifications & Push](topics/android-notifications.md) | Middle | 19 |
| [Release & Store Review](topics/mobile-release-store.md) | Middle | 16 |
| [Analytics & Experiments](topics/mobile-analytics.md) | Middle | 20 |
| [KMP Shared Module in Practice](topics/kmp-shared-module.md) | Middle | 21 |
| [Android Accessibility & Localization](topics/android-accessibility-localization.md) | Middle | 21 |
| [Compose Animation & Gestures](topics/compose-animation-gestures.md) | Middle | 24 |
| [In-App Purchases & Subscriptions](topics/mobile-payments.md) | Middle | 23 |
| [Permissions & Privacy](topics/mobile-permissions-privacy.md) | Middle | 19 |
| [Kotlin Flow](topics/kotlin-flow.md) | Middle | 20 |
| [Java Concurrency & Collections](topics/jvm-concurrency-collections.md) | Middle | 18 |
| [Live Coding Round in Kotlin](topics/kotlin-coding-round.md) | Middle | 18 |
| [OOP, SOLID & Design Patterns](topics/android-design-patterns.md) | Middle | 19 |
| [Android Performance & Memory](topics/android-performance.md) | Senior | 25 |
| [Kotlin Multiplatform (KMP)](topics/kmp.md) | Senior | 16 |
| [Compose Multiplatform](topics/compose-multiplatform.md) | Senior | 22 |
| [Mobile System Design](topics/mobile-system-design.md) | Senior | 21 |
| [Mobile Security (Cross-platform)](topics/mobile-security.md) | Senior | 24 |
| [Mobile CI/CD (Cross-platform)](topics/mobile-cicd.md) | Senior | 19 |
| [Compose Performance & Stability](topics/compose-performance.md) | Senior | 19 |
| [Gradle & Modularization](topics/android-gradle-build.md) | Senior | 20 |
| [KMP and Swift Interop](topics/kmp-ios-interop.md) | Senior | 15 |
| [Offline Sync & Conflicts](topics/offline-sync.md) | Senior | 21 |
| [AI Features in Mobile Apps](topics/mobile-ai-features.md) | Senior | 17 |

## Practice

Reading answers is not the same as giving one. On [irbisa.com](https://irbisa.com/android/) you answer first, then check yourself against the answer; the questions you miss come back until they stick.

---

Questions and answers are written and kept up to date at [irbisa.com](https://irbisa.com/). This list is generated from the same source.
