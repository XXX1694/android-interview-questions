# Android Testing interview questions

JUnit, MockK, Turbine, Robolectric, Espresso, Compose UI tests, Hilt rules, screenshot tests. Middle · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-testing/)** · [All Android topics](../README.md#all-topics)

### 1. What is the difference between unit, instrumented and UI tests, and what belongs in `src/test` versus `src/androidTest`?

Unit tests in `src/test` run on your computer's JVM in milliseconds; instrumented tests in `src/androidTest` are built into a separate APK and run on a device or emulator, where the real framework exists. UI tests are usually instrumented tests that drive the screen.

[Full answer →](https://irbisa.com/topic/android-testing/what-is-the-difference-between-unit-instrumented-and-ui-tests/)

### 2. What are test doubles (dummy, stub, fake, mock, spy), and when do you prefer a fake over a mock?

A test double stands in for a real dependency in a test; the kinds differ in how much behaviour they have and whether the test checks how they were called. Prefer a fake for your own stateful collaborators; use a mock only to verify that a call happened.

[Full answer →](https://irbisa.com/topic/android-testing/what-are-test-doubles-dummy-stub-fake-mock-spy/)

### 3. How do you structure a good JUnit test: naming, Given/When/Then, assertions, and `@Before` versus `@BeforeClass`?

One behaviour per test: arrange the input, perform one action, and assert on values so the failure message shows expected and actual. Shared setup goes in `@Before`, which runs before every test; `@BeforeClass` runs once per class and must be static.

[Full answer →](https://irbisa.com/topic/android-testing/how-do-you-structure-a-good-junit-test/)

### 4. What is TDD, and what testing rules would you set for an Android team?

TDD (test-driven development) is a loop: write a failing test, write the minimum code that makes it pass, then refactor with the test as a safety net (red, green, refactor). Its main payoff is design: code written test-first ends up with injected dependencies and small units.

[Full answer →](https://irbisa.com/topic/android-testing/what-is-tdd-and-what-testing-rules-would-you-set-for-an-android-team/)

### 5. Why does a JVM unit test fail with `Method ... in android.util.Log not mocked`, and how do you fix it?

In `src/test` the `android.jar` contains only method signatures, and every body throws `RuntimeException("Method ... not mocked")`, so the first framework call (`Log.d`, `Uri.parse`, `TextUtils`) fails. The cleanest fix is to keep framework calls out of the logic you test.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67602)

### 6. How do you click an item in a `RecyclerView` with Espresso, including one that is not on screen yet?

Use `RecyclerViewActions` from `espresso-contrib`: `actionOnItemAtPosition<VH>(3, click())` or `actionOnItem<VH>(hasDescendant(withText("Order 42")), click())`. A plain `onView(withText(...))` fails for off-screen rows, because a `RecyclerView` only creates views for the visible ones.

[Full answer →](https://irbisa.com/topic/android-testing/how-do-you-click-an-item-in-a-recyclerview-with-espresso-including-one-that/)

### 7. What is UI Automator, and when do you use it instead of Espresso?

UI Automator drives the whole device through the accessibility layer, so it can tap system dialogs, notifications, the launcher and other apps; Espresso only sees your own app's views. Use Espresso inside the app and UI Automator for anything outside it.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67621)

### 8. Mockito vs MockK: how do you mock final classes and `suspend` functions, and what does `relaxed = true` do?

MockK is built for Kotlin: it mocks final classes, `object`s and extension functions out of the box and stubs `suspend` functions with `coEvery` and `coVerify`. `relaxed = true` makes every unstubbed call return a default (`0`, `""`, an empty list, a nested mock) instead of throwing.

[Full answer →](https://irbisa.com/topic/android-testing/mockito-vs-mockk-how-do-you-mock-final-classes-and-suspend-functions/)

### 9. How do you unit-test a ViewModel with coroutines: `runTest`, `Dispatchers.setMain`, and `StandardTestDispatcher` versus `UnconfinedTestDispatcher`?

`StandardTestDispatcher` queues coroutines until the test advances the scheduler; `UnconfinedTestDispatcher` starts them eagerly on the calling thread. `viewModelScope` runs on `Dispatchers.Main`, which does not exist on the JVM, so tests replace it with `Dispatchers.setMain(testDispatcher)`.

[Full answer →](https://irbisa.com/topic/android-testing/how-do-you-unit-test-a-viewmodel-with-coroutines/)

### 10. This test never finishes and fails on a timeout. Why, and how would you test the `StateFlow` instead?

```kotlin
@get:Rule val mainRule = MainDispatcherRule()

@Test fun `search emits loading then results`() = runTest {
  val vm = SearchViewModel(FakeRepo())   // state: StateFlow<UiState>

  vm.search("room")
  val states = vm.state.toList()

  assertEquals(
    listOf(UiState.Loading, UiState.Results(listOf("Room"))),
    states,
  )
}
```

`toList()` collects until the flow completes, and a `StateFlow` never completes, so the test suspends until `runTest` gives up (after 60 seconds by default). Collect a hot flow with Turbine's `test { }` or in `backgroundScope`, and assert one emission at a time.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67605)

### 11. Find the bug: this ViewModel test passes locally but fails on CI about half the time.

```kotlin
class ProfileViewModel(private val repo: ProfileRepo) : ViewModel() {
  val state = MutableStateFlow<UiState>(UiState.Loading)

  fun load() = viewModelScope.launch {
    val name = withContext(Dispatchers.IO) { repo.profile() }
    state.value = UiState.Loaded(name)
  }
}

@Test fun `load shows the profile`() = runTest {   // MainDispatcherRule is set
  val vm = ProfileViewModel(FakeProfileRepo())
  vm.load()
  advanceUntilIdle()
  assertTrue(vm.state.value is UiState.Loaded)
}
```

`withContext(Dispatchers.IO)` moves the work to a real thread pool the test scheduler does not control, so `advanceUntilIdle()` can return before the result is back and the assertion races the IO thread. Inject the dispatcher and pass a test one in the test.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67622)

### 12. Find the bug: this test still passes after someone deletes the `emit` from `pay()`.

```kotlin
class CheckoutViewModel : ViewModel() {
  private val _events = MutableSharedFlow<Event>()
  val events: SharedFlow<Event> = _events
  fun pay() = viewModelScope.launch { _events.emit(Event.OpenReceipt) }
}

@Test fun `pay opens the receipt`() = runTest {   // MainDispatcherRule is set
  val vm = CheckoutViewModel()
  backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
    vm.events.collect { assertEquals(Event.OpenReceipt, it) }
  }
  vm.pay()
  advanceUntilIdle()
}
```

The assertion sits inside `collect`, so it runs only if an event arrives: when `pay()` emits nothing, no assertion executes and the test passes vacuously. Collect the events into a list (or use Turbine) and assert after the action, so a missing event fails.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67623)

### 13. How do you unit-test a ViewModel that uses `SavedStateHandle`, needs strings from a `Context`, or observes the lifecycle?

Build each piece yourself: `SavedStateHandle(mapOf(...))` is a public constructor, strings come through an injected interface instead of a `Context`, and `TestLifecycleOwner` lets the test move the lifecycle. None of it needs a device.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67608)

### 14. What is Robolectric, and what can it not prove compared with an instrumented test?

Robolectric runs the real Android framework code on the JVM and replaces native and system-service parts with "shadows", so tests that need a `Context`, resources or an Activity run in `src/test` in seconds. It is not an emulator: it does not prove rendering, OEM behaviour or real system services.

[Full answer →](https://irbisa.com/topic/android-testing/what-is-robolectric-and-what-can-it-not-prove-compared-with-an-instrumented/)

### 15. What does Espresso wait for automatically, and when do you need an `IdlingResource`?

Before every `perform` and `check`, Espresso waits until the main thread's message queue is idle and all registered `IdlingResource`s are idle. Work on other threads (OkHttp, `Dispatchers.IO`, your own executor) is invisible to it, so register an `IdlingResource` or replace that work with a fake.

[Full answer →](https://irbisa.com/topic/android-testing/what-does-espresso-wait-for-automatically/)

### 16. This Compose test fails with "could not find any node" although the price is visible on screen. Why, and how do you fix it?

```kotlin
@Composable
fun OrderRow(order: Order, onOpen: () -> Unit) {
  Button(onClick = onOpen) {
    Column {
      Text(order.title)
      Text(order.priceLabel, Modifier.testTag("price"))
    }
  }
}

@Test fun showsPrice() {
  rule.setContent { OrderRow(Order(42, "Socks", "12.00 €"), onOpen = {}) }
  rule.onNodeWithTag("price").assertTextEquals("12.00 €")
}
```

Compose finders search the merged semantics tree by default, and `Button` merges its children into one node. A child's `testTag` does not survive the merge, so no node in that tree carries `"price"`. Use `useUnmergedTree = true` or assert on the merged button node.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67610)

### 17. How do you test a WorkManager worker, and how do you prove its constraints actually gate it?

Test the worker's logic directly with `TestListenableWorkerBuilder` and call `doWork()`; test the scheduling with `WorkManagerTestInitHelper`, a `SynchronousExecutor` and the `TestDriver`, which lets you declare constraints and delays as met.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67615)

### 18. How do screenshot tests work on Android (Paparazzi, Roborazzi, on-device), and what keeps a golden image stable?

A screenshot test renders a screen, compares it pixel by pixel with an approved "golden" image and fails on a difference. The tools differ in what renders the pixels (layoutlib on the JVM, Robolectric's native graphics on the JVM, or a real device), and stability follows from that choice.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67613)

### 19. What makes instrumented UI tests flaky, and how do you find and fix the cause?

Most flakiness comes from four sources: timing (animations, sleeps, unsynchronised background work), real external dependencies (network, clock), state shared between tests, and an unpinned device. Measure failure rates per test first, because the pattern tells you which source it is.

[Full answer →](https://irbisa.com/topic/android-testing/#q-67614)

### 20. What does code coverage actually tell you, and what would you gate a CI build on?

Line coverage records which lines ran, not which behaviours were checked, so a suite that asserts nothing can reach 80%. Gate on coverage of the lines a change touches, keep the overall number from falling, and use mutation testing to prove the assertions are real.

[Full answer →](https://irbisa.com/topic/android-testing/what-does-code-coverage-actually-tell-you/)
