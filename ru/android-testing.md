# Тестирование в Android: вопросы на собеседовании

JUnit, MockK, Turbine, Robolectric, Espresso, тесты Compose UI, правила Hilt, скриншот-тесты. Middle · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-testing/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. В чём разница между unit-, инструментальными и UI-тестами, и что должно лежать в `src/test`, а что в `src/androidTest`?

Unit-тесты в `src/test` выполняются на JVM вашего компьютера за миллисекунды; инструментальные тесты из `src/androidTest` собираются в отдельный APK и запускаются на устройстве или эмуляторе, где есть настоящий фреймворк. UI-тесты обычно представляют собой инструментальные тесты, которые управляют экраном.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/what-is-the-difference-between-unit-instrumented-and-ui-tests/)

### 2. Что такое тестовые дублёры (dummy, stub, fake, mock, spy) и когда fake лучше mock?

Тестовый дублёр подменяет реальную зависимость в тесте; виды различаются объёмом поведения и тем, проверяет ли тест вызовы. Для своих зависимостей с состоянием лучше fake; mock нужен, только чтобы проверить, что вызов произошёл.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/what-are-test-doubles-dummy-stub-fake-mock-spy/)

### 3. Как правильно построить JUnit-тест: именование, Given/When/Then, проверки и `@Before` против `@BeforeClass`?

Один тест проверяет одно поведение: подготовить входные данные, выполнить одно действие и проверить значения, чтобы ошибка показывала ожидаемое и фактическое. Общая подготовка размещается в `@Before`, который выполняется перед каждым тестом; `@BeforeClass` выполняется один раз на класс и должен быть статическим.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/how-do-you-structure-a-good-junit-test/)

### 4. Что такое TDD и какие правила тестирования вы бы ввели в Android-команде?

TDD (разработка через тестирование) работает как цикл: написать падающий тест, написать минимум кода, чтобы он прошёл, затем отрефакторить под защитой теста (red, green, refactor). Главная польза проявляется в дизайне: код, написанный от теста, получается с внедряемыми зависимостями и маленькими модулями.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/what-is-tdd-and-what-testing-rules-would-you-set-for-an-android-team/)

### 5. Почему JVM unit-тест падает с `Method ... in android.util.Log not mocked`, и как это исправить?

В `src/test` `android.jar` содержит только сигнатуры методов, а тело каждого бросает `RuntimeException("Method ... not mocked")`, поэтому первый же вызов фреймворка (`Log.d`, `Uri.parse`, `TextUtils`) падает. Самое чистое решение: убрать вызовы фреймворка из тестируемой логики.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67602)

### 6. Как в Espresso нажать на элемент `RecyclerView`, в том числе на тот, которого ещё нет на экране?

Используйте `RecyclerViewActions` из `espresso-contrib`: `actionOnItemAtPosition<VH>(3, click())` или `actionOnItem<VH>(hasDescendant(withText("Order 42")), click())`. Обычный `onView(withText(...))` не находит строки за пределами экрана, потому что `RecyclerView` создаёт view только для видимых.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/how-do-you-click-an-item-in-a-recyclerview-with-espresso-including-one-that/)

### 7. Что такое UI Automator и когда его используют вместо Espresso?

UI Automator управляет всем устройством через слой accessibility, поэтому может нажимать системные диалоги, уведомления, лаунчер и другие приложения; Espresso видит только view вашего приложения. Внутри приложения используйте Espresso, а для всего, что снаружи, UI Automator.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67621)

### 8. Mockito или MockK: как замокать final-классы и `suspend`-функции, и что делает `relaxed = true`?

MockK создан для Kotlin: он из коробки мокает final-классы, `object` и функции-расширения, а `suspend`-функции стабит через `coEvery` и `coVerify`. `relaxed = true` заставляет каждый незастабленный вызов возвращать значение по умолчанию (`0`, `""`, пустой список, вложенный мок) вместо исключения.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/mockito-vs-mockk-how-do-you-mock-final-classes-and-suspend-functions/)

### 9. Как протестировать ViewModel с корутинами: `runTest`, `Dispatchers.setMain` и `StandardTestDispatcher` против `UnconfinedTestDispatcher`?

`StandardTestDispatcher` ставит корутины в очередь, пока тест не продвинет планировщик; `UnconfinedTestDispatcher` запускает их сразу на вызывающем потоке. `viewModelScope` работает на `Dispatchers.Main`, которого на JVM нет, поэтому тесты подменяют его через `Dispatchers.setMain(testDispatcher)`.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/how-do-you-unit-test-a-viewmodel-with-coroutines/)

### 10. Этот тест никогда не завершается и падает по таймауту. Почему, и как протестировать `StateFlow` правильно?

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

`toList()` собирает значения до завершения flow, а `StateFlow` никогда не завершается, поэтому тест висит, пока `runTest` не сдастся (по умолчанию через 60 секунд). Горячий flow собирают через `test { }` из Turbine или в `backgroundScope` и проверяют по одному значению.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67605)

### 11. Найдите баг: этот тест ViewModel проходит локально, но на CI падает примерно в половине запусков.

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

`withContext(Dispatchers.IO)` уносит работу в настоящий пул потоков, которым тестовый планировщик не управляет, поэтому `advanceUntilIdle()` может вернуться раньше, чем придёт результат, и проверка соревнуется с IO-потоком. Диспетчер нужно внедрять и подставлять в тесте тестовый.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67622)

### 12. Найдите баг: этот тест остаётся зелёным, даже если удалить `emit` из `pay()`.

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

Проверка стоит внутри `collect`, поэтому выполняется, только если событие пришло: когда `pay()` ничего не отправляет, не срабатывает ни одна проверка, и тест проходит впустую. События нужно собирать в список (или использовать Turbine) и проверять после действия, и тогда пропуск события роняет тест.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67623)

### 13. Как покрыть unit-тестом ViewModel, которая использует `SavedStateHandle`, берёт строки из `Context` или наблюдает за жизненным циклом?

Соберите каждую часть сами: у `SavedStateHandle(mapOf(...))` публичный конструктор, строки приходят через внедрённый интерфейс вместо `Context`, а `TestLifecycleOwner` позволяет тесту двигать жизненный цикл. Устройство для этого не нужно.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67608)

### 14. Что такое Robolectric и чего он не может доказать по сравнению с инструментальным тестом?

Robolectric выполняет настоящий код Android-фреймворка на JVM, заменяя нативные части и системные сервисы «тенями» (shadows), и тесты с `Context`, ресурсами или Activity работают в `src/test` за секунды. Это не эмулятор: он не доказывает отрисовку, поведение прошивок OEM и работу системных сервисов.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/what-is-robolectric-and-what-can-it-not-prove-compared-with-an-instrumented/)

### 15. Чего Espresso ждёт автоматически и когда нужен `IdlingResource`?

Перед каждым `perform` и `check` Espresso ждёт, пока опустеет очередь сообщений главного потока и все зарегистрированные `IdlingResource` станут idle. Работу на других потоках (OkHttp, `Dispatchers.IO`, свой executor) он не видит, поэтому нужен `IdlingResource` или фейк вместо этой работы.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/what-does-espresso-wait-for-automatically/)

### 16. Этот Compose-тест падает с «could not find any node», хотя цена видна на экране. Почему и как исправить?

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

Finder-ы Compose по умолчанию ищут в объединённом (merged) дереве семантики, а `Button` сливает своих детей в один узел. `testTag` дочернего элемента при слиянии теряется, поэтому ни один узел не несёт `"price"`. Используйте `useUnmergedTree = true` или проверяйте объединённый узел кнопки.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67610)

### 17. Как протестировать воркер WorkManager и доказать, что его constraints действительно его блокируют?

Логику воркера тестируйте напрямую через `TestListenableWorkerBuilder` и вызов `doWork()`; планирование проверяйте через `WorkManagerTestInitHelper`, `SynchronousExecutor` и `TestDriver`, который позволяет объявить ограничения (constraints) и задержки выполненными.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67615)

### 18. Как работают screenshot-тесты на Android (Paparazzi, Roborazzi, на устройстве) и что держит golden-изображение стабильным?

Screenshot-тест отрисовывает экран, попиксельно сравнивает его с утверждённым эталоном (golden) и падает при расхождении. Инструменты различаются тем, что рисует пиксели (layoutlib на JVM, нативная графика Robolectric на JVM или настоящее устройство), и от этого выбора зависит стабильность.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67613)

### 19. Почему инструментальные UI-тесты бывают флаки и как найти и устранить причину?

Чаще всего флаки-тесты возникают из четырёх источников: тайминг (анимации, sleep, несинхронизированная фоновая работа), реальные внешние зависимости (сеть, часы), состояние, общее для тестов, и незафиксированное устройство. Сначала измерьте частоту падений каждого теста, и картина подскажет источник.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/#q-67614)

### 20. Что на самом деле показывает покрытие кода и на чём бы вы построили порог для CI-сборки?

Покрытие строк фиксирует, какие строки выполнились, а не какие поведения проверены, поэтому набор тестов без единой проверки может набрать 80%. Ставьте порог на покрытие строк, которые меняет PR, не давайте общему числу падать и доказывайте реальность проверок мутационным тестированием.

[Полный ответ →](https://irbisa.com/ru/topic/android-testing/what-does-code-coverage-actually-tell-you/)
