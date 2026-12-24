# Kotlin Coroutines interview questions

Suspending functions, scopes, dispatchers, structured concurrency, cancellation, exception handling. Middle · 17 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kotlin-coroutines/)** · [All Android topics](../README.md#all-topics)

### 1. What are coroutines, how do they differ from threads, and why are they called lightweight?

A coroutine is a computation that can suspend: at a suspension point it releases its thread and resumes later, possibly on another thread. A thread is an OS resource with its own stack; a suspended coroutine is a small object on the heap, so 100,000 of them fit on a handful of threads.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-are-coroutines-how-do-they-differ-from-threads/)

### 2. What do `runBlocking` and `GlobalScope` do, and why don't they belong in Android app code?

`runBlocking` starts a coroutine and blocks the current thread until it finishes; `GlobalScope` launches coroutines with no parent that live as long as the process. The first freezes the thread it runs on, the second leaks work that nobody can cancel.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-do-runblocking-and-globalscope-do/)

### 3. What is the difference between `launch` and `async`, and how do they handle exceptions differently?

`launch` starts fire-and-forget work and returns a `Job`; `async` computes a value and returns a `Deferred<T>` that you `await()`. A failure in `launch` goes to the parent at once; in `async` it is also stored in the `Deferred` and rethrown by `await()`.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-is-the-difference-between-launch-and-async/)

### 4. What is structured concurrency, and why does it matter on Android?

Structured concurrency means every coroutine starts inside a scope and becomes a child of that scope's `Job`: the parent does not complete until its children do, cancelling the parent cancels them, and a child's failure is reported to the parent. Nothing outlives the scope that owns it.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-is-structured-concurrency/)

### 5. What is the difference between `CoroutineScope` and `CoroutineContext`, and which elements does a context hold?

`CoroutineContext` is an indexed set of elements that configure a coroutine; `CoroutineScope` is an interface that holds one context and is the receiver of `launch` and `async`, so new coroutines inherit it. Usual elements: `Job`, a dispatcher, `CoroutineExceptionHandler`, `CoroutineName`.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-is-the-difference-between-coroutinescope-and-coroutinecontext/)

### 6. Which dispatcher do you pick for CPU work, blocking I/O and UI updates, and how do `Dispatchers.Default` and `Dispatchers.IO` differ?

`Dispatchers.Main` for the UI, `Dispatchers.Default` for CPU-bound work (as many threads as cores), `Dispatchers.IO` for blocking calls (up to 64 threads by default). `Default` and `IO` share one thread pool, so switching between them often does not even change the thread.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/which-dispatcher-do-you-pick-for-cpu-work-blocking-i-o-and-ui-updates/)

### 7. What does the `suspend` keyword actually do, and what does the compiler turn a suspend function into?

`suspend` marks a function that may pause without blocking its thread. The compiler rewrites it in continuation-passing style: it gets a hidden `Continuation` parameter, returns either the result or `COROUTINE_SUSPENDED`, and its body becomes a state machine with one state per suspension point.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-does-the-suspend-keyword-actually-do/)

### 8. When do you use `withContext` and when `async`/`await`, and how do you run three independent network calls in parallel?

`withContext` runs one block in another context and suspends until it returns, so it is sequential. `async` starts a concurrent child: start all of them first, then `await`. Three `async` calls inside `coroutineScope { }` take as long as the slowest call, not the sum.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/when-do-you-use-withcontext-and-when-async-await/)

### 9. Will the `try/catch` in this code catch the exception, and how do you handle exceptions in coroutines correctly?

```kotlin
fun load() {
  try {
    viewModelScope.launch {
      val feed = api.feed()       // throws IOException
      _state.value = FeedState.Ready(feed)
    }
  } catch (e: IOException) {
    _state.value = FeedState.Error(e)
  }
}
```

No. `launch` only schedules the coroutine and returns at once; the exception is thrown later, inside the coroutine, after the `try` block has exited. It propagates to the scope and, with no handler, crashes the app.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/#q-4006)

### 10. How does coroutine cancellation work, why is it cooperative, and why must you never swallow `CancellationException`?

`cancel()` only marks the `Job` as cancelling; the code stops when it next reaches a suspension point such as `delay` or `withContext`, which checks the job and throws `CancellationException`. Code that never suspends keeps running, and so does code that catches that exception and carries on.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/how-does-coroutine-cancellation-work-why-is-it-cooperative/)

### 11. How do `viewModelScope`, `lifecycleScope` and `repeatOnLifecycle` differ, and why was `launchWhenStarted` deprecated?

`viewModelScope` lives until `onCleared()`, `lifecycleScope` until the Activity or Fragment is destroyed, and `repeatOnLifecycle(STARTED)` starts its block at STARTED and cancels it at STOPPED. `launchWhenStarted` only paused the block, so the upstream kept producing in the background.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/how-do-viewmodelscope-lifecyclescope-and-repeatonlifecycle-differ/)

### 12. How do you wrap a callback-based API in a suspend function or a `Flow`?

For one result use `suspendCancellableCoroutine`: start the call, resume the continuation from the callback, and cancel the underlying call in `invokeOnCancellation`. For a stream of callbacks use `callbackFlow`: `trySend` each value and unregister the listener in `awaitClose`.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/how-do-you-wrap-a-callback-based-api-in-a-suspend-function-or-a-flow/)

### 13. A thousand coroutines each increment the same counter a thousand times and the total comes out below a million - why, and how do you fix it without blocking a thread?

`counter++` is a read-modify-write, and `Dispatchers.Default` runs those coroutines on several threads at once, so updates overwrite each other. Fix it with an atomic, a `Mutex`, or by confining the state to a single thread.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/a-thousand-coroutines-each-increment-the-same-counter-a-thousand-times/)

### 14. Coroutines and Flow vs RxJava: what are the trade-offs, and how do their thread pools differ?

Coroutines give sequential-looking code, cancellation tied to scopes and plain `try/catch`. RxJava is mature and Java-friendly with a larger operator set, but you manage `Disposable`s by hand and the learning curve is steeper.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/coroutines-and-flow-vs-rxjava/)

### 15. What do `SupervisorJob` and `supervisorScope` change, and why does `scope.launch(SupervisorJob()) { }` break cancellation?

Under a `SupervisorJob` or `supervisorScope`, a failing child does not cancel its parent or its siblings. But a `Job` passed to `launch` becomes the new coroutine's parent instead of the scope's job, so `scope.launch(SupervisorJob())` creates an orphan that `scope.cancel()` cannot reach.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/what-do-supervisorjob-and-supervisorscope-change/)

### 16. `api.promo()` throws and `promo.await()` is never called. Does this code crash, and what happens to the feed?

```kotlin
fun refresh() {
  viewModelScope.launch {
    val promo = async { api.promo() }   // throws IOException
    val feed = api.feed()
    _state.value = FeedState.Ready(feed)
    // promo.await() is never called
  }
}
```

Yes, it crashes. `async` starts immediately, and as a child of the `launch` it reports its failure to the parent at once, without waiting for `await()`. The `launch` is cancelled, so the feed is never shown, and the uncaught `IOException` reaches the crash handler.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/#q-64023)

### 17. Find the bug: the first API call that needs a token hangs forever, and so does every call after it.

```kotlin
class TokenProvider(private val auth: AuthApi) {
  private val mutex = Mutex()
  private var token: Token? = null

  suspend fun validToken(): Token = mutex.withLock {
    val current = token
    if (current != null && !current.isExpired()) current else refresh()
  }

  suspend fun refresh(): Token = mutex.withLock {
    auth.refresh().also { token = it }
  }
}
```

`validToken()` holds the `Mutex` and calls `refresh()`, which tries to lock it again. `Mutex` is not reentrant, so the coroutine suspends waiting for itself: the first call with no token yet (or with an expired one) deadlocks the provider, and every later caller queues behind it forever.

[Full answer →](https://irbisa.com/topic/kotlin-coroutines/#q-64025)
