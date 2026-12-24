# Kotlin Flow interview questions

Cold and hot streams, operators, StateFlow and SharedFlow, Channels, flowOn, backpressure, stateIn and shareIn, error handling. Middle · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kotlin-flow/)** · [All Android topics](../README.md#all-topics)

### 1. What is `Flow`, and what is the difference between a cold and a hot stream?

`Flow` is an asynchronous stream of values built on suspend functions. A cold flow does nothing until `collect` is called and runs its producer again for every collector; a hot stream (`StateFlow`, `SharedFlow`, `Channel`) emits whether or not anyone is listening.

[Full answer →](https://irbisa.com/topic/kotlin-flow/what-is-flow-and-what-is-the-difference-between-a-cold-and-a-hot-stream/)

### 2. What is the difference between `Flow` and `Sequence`, and why can't you call `delay` inside a `sequence { }` builder?

Both produce values lazily, one at a time, but a `Sequence` is synchronous: the consumer pulls each value with `next()` and its thread runs the producer until the next `yield`. A `Flow` is built on suspend functions, so its producer can wait on a timer or the network without blocking a thread.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74201)

### 3. Which Flow operators are terminal, why does a chain that ends in `onEach { }` do nothing, and what does `launchIn(scope)` return?

Terminal operators start the collection: `collect`, `first`, `toList`, `fold` and the like are suspend functions, and `launchIn` collects in a new coroutine. `map`, `filter` and `onEach` only wrap the flow in a new one, so a chain that ends in `onEach { }` runs nothing.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74202)

### 4. What is the difference between `StateFlow` and `SharedFlow`, and when do you use each?

Use `StateFlow` for screen state: it always holds one current value, needs an initial value and skips equal values. Use `SharedFlow`, a configurable broadcast with no current value, for events every subscriber should see.

[Full answer →](https://irbisa.com/topic/kotlin-flow/what-is-the-difference-between-stateflow-and-sharedflow/)

### 5. Find the bug: tapping "Add" puts the item into the cart, but the list on screen never updates.

```kotlin
class CartViewModel : ViewModel() {
  private val items = mutableListOf<Item>()
  private val _cart = MutableStateFlow<List<Item>>(items)
  val cart: StateFlow<List<Item>> = _cart.asStateFlow()

  fun add(item: Item) {
    items.add(item)
    _cart.value = items
  }
}
```

`StateFlow` drops a new value that equals the current one, and `_cart.value = items` assigns the very list it already holds. Nothing is emitted, so the screen keeps showing the old cart.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-64024)

### 6. Find the bug: the screen shows the user's name, but the unread count collected right below it never appears.

```kotlin
class InboxFragment : Fragment(R.layout.fragment_inbox) {
  private val vm: InboxViewModel by viewModels()

  override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    val binding = FragmentInboxBinding.bind(view)
    viewLifecycleOwner.lifecycleScope.launch {
      viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        vm.userName.collect { binding.name.text = it }          // StateFlow<String>
        vm.unreadCount.collect { binding.badge.text = "$it" }   // StateFlow<Int>
      }
    }
  }
}
```

`collect` on a `StateFlow` never returns, because a hot flow never completes, so the coroutine stays on the first line and the second `collect` is never reached. Start each collection in its own `launch` inside the `repeatOnLifecycle` block.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74203)

### 7. What is a `Channel`, how does it differ from a `Flow`, and what do the `RENDEZVOUS`, `BUFFERED`, `CONFLATED` and `UNLIMITED` capacities change for `send`?

A `Channel` is a hot queue between coroutines: `send` puts an element in, `receive` takes it out, and each element reaches exactly one receiver. A `Flow` is a cold description that runs again for every collector; a channel exists on its own, even when nobody receives.

[Full answer →](https://irbisa.com/topic/kotlin-flow/what-is-a-channel-how-does-it-differ-from-a-flow/)

### 8. On which thread does each numbered step of this flow run, and how does `flowOn` work?

```kotlin
// launched from viewModelScope (Dispatchers.Main)
repo.rows()                          // flow { emit(db.readAll()) }
  .map { it.toUi() }                 // (1)
  .flowOn(Dispatchers.IO)
  .filter { it.isNotEmpty() }        // (2)
  .flowOn(Dispatchers.Default)
  .collect { render(it) }            // (3)
```

`flowOn` changes the context only for the operators above it, up to the previous `flowOn`. So `db.readAll()` and `map` (1) run on `IO`, `filter` (2) runs on `Default`, and `collect` (3) runs on `Main`, where the collecting coroutine was launched.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-64021)

### 9. Find the bug: this flow loads two pages in parallel and crashes with `IllegalStateException: Flow invariant is violated`.

```kotlin
fun feed(api: FeedApi): Flow<List<Post>> = flow {
  coroutineScope {
    launch { emit(api.page(1)) }   // each page in its own coroutine
    launch { emit(api.page(2)) }
  }
}
```

`emit` is called from coroutines started with `launch`, not from the coroutine that collects the flow, and `flow { }` forbids that: "Emission from another coroutine is detected". Use `channelFlow { }`, whose `send` is safe to call from any number of child coroutines.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74205)

### 10. What does this code print with `zip`, and what with `combine`? When would you use `merge` instead?

```kotlin
val numbers = flow { for (n in 1..3) { delay(100); emit(n) } }        // at 100, 200, 300 ms
val letters = flow { delay(150); emit("A"); delay(100); emit("B") }   // at 150, 250 ms

fun main() = runBlocking {
  numbers.zip(letters) { n, l -> "$n$l" }.collect { print("$it ") }
  println()
  numbers.combine(letters) { n, l -> "$n$l" }.collect { print("$it ") }
}
```

`zip` prints `1A 2B`: it pairs values by position and stops as soon as one flow ends, so `3` is never paired. `combine` prints `1A 2A 2B 3B`: once both flows have a value, it emits the latest pair every time either of them emits.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74206)

### 11. `flatMapConcat`, `flatMapMerge` or `flatMapLatest`: which do you use for search-as-you-type, and what else does that pipeline need?

`flatMapLatest`: when a new query arrives it cancels the request for the old one, so stale results cannot overwrite fresh ones. Around it, `debounce` waits for a pause in typing and `distinctUntilChanged` drops a repeated query.

[Full answer →](https://irbisa.com/topic/kotlin-flow/flatmapconcat-flatmapmerge-or-flatmaplatest/)

### 12. What is the difference between `debounce`, `sample` and throttle-first, and which one fits a search box, a sensor stream and a Pay button?

`debounce(300)` emits a value only after 300 ms pass with no newer one, `sample(300)` emits the newest value once every 300 ms, and throttle-first emits the first value and ignores the rest for a window. Search box: `debounce`. Sensor: `sample`. Pay button: throttle-first.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74207)

### 13. A Flow emits faster than the collector can process. What happens by default, and how do `buffer`, `conflate` and `collectLatest` change it?

By default nothing is lost: `emit` suspends until the collector finishes the previous value, so the producer slows down to the collector's pace. `buffer` lets the two run concurrently, `conflate` keeps only the newest value, and `collectLatest` cancels the slow handler when a new value arrives.

[Full answer →](https://irbisa.com/topic/kotlin-flow/a-flow-emits-faster-than-the-collector-can-process/)

### 14. Why doesn't `catch` see the exception thrown in your `collect` block, and where do `retry` and `catch` go in a flow chain?

`catch` only handles exceptions from upstream (the operators above it), so an exception in `collect { }` is below it and goes straight to the collecting coroutine. Order the chain as source, `retryWhen`, `map`, `catch`, and move risky collector work into `onEach` above `catch`.

[Full answer →](https://irbisa.com/topic/kotlin-flow/why-doesnt-catch-see-the-exception-thrown-in-your-collect-block/)

### 15. How do `onStart`, `onCompletion` and `onEmpty` work, and where do you clear a loading flag so it also clears on error and cancellation?

`onStart` runs before the upstream starts and can emit a first value, `onEmpty` runs when the upstream completes without emitting anything, and `onCompletion` runs after the flow ends for any reason: success, an exception or cancellation. A loading flag set in `onStart` is cleared in `onCompletion`.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74208)

### 16. When should a repository function return `Flow<T>`, and when a `suspend fun` that returns `T`?

Return `Flow<T>` when the data can change while someone is looking at it and the caller should see each change: a Room query, a DataStore preference, a socket. Use a `suspend fun` for a one-shot operation with one result: a network request, a write, a command.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74209)

### 17. What do `stateIn` and `shareIn` do, and what does `SharingStarted.WhileSubscribed(5_000)` actually control?

`stateIn` and `shareIn` collect a cold upstream once and re-broadcast it to many collectors; `SharingStarted` decides when that collection starts and stops. With `WhileSubscribed(5_000)` the upstream survives a rotation and stops 5 seconds after the last collector leaves.

[Full answer →](https://irbisa.com/topic/kotlin-flow/what-do-statein-and-sharein-do/)

### 18. Where should a screen's first load start: in the ViewModel's `init { }`, in a `LaunchedEffect`, or in a flow exposed with `stateIn`? What does each cost?

Usually inside a flow exposed with `stateIn(viewModelScope, WhileSubscribed(5_000), initial)`: the load starts when the screen first collects, survives rotation and stops when nobody watches. `init { }` starts it at construction, and `LaunchedEffect` repeats it on every rotation.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74210)

### 19. One slow subscriber of a `MutableSharedFlow` event bus stalls the other subscribers and the emitter. Why, and what do `extraBufferCapacity` and `onBufferOverflow` change?

A `SharedFlow` has one buffer for all subscribers, and a slot is freed only once the slowest subscriber has read it. `MutableSharedFlow()` has no buffer, so `emit` suspends until every subscriber takes the value: the emitter moves at the slow subscriber's pace, and the fast ones wait with it.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74211)

### 20. How is `Flow` implemented under the hood (`Flow`, `FlowCollector`), and how would you write your own operator?

`Flow` is an interface with one function, `suspend fun collect(collector: FlowCollector<T>)`, and `FlowCollector` has one too, `suspend fun emit(value: T)`. Collecting runs the producer's code, and each `emit` calls the collector's code directly, with no queue or thread in between.

[Full answer →](https://irbisa.com/topic/kotlin-flow/#q-74212)
