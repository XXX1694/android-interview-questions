# Kotlin Flow: вопросы на собеседовании

Холодные и горячие потоки, операторы, StateFlow и SharedFlow, Channel, flowOn, backpressure, stateIn и shareIn, обработка ошибок. Middle · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/kotlin-flow/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое `Flow` и чем холодный Flow отличается от горячего?

`Flow` описывает асинхронный поток значений, построенный на suspend-функциях. Холодный flow ничего не делает до вызова `collect` и заново запускает продюсер для каждого подписчика; горячий flow (`StateFlow`, `SharedFlow`, `Channel`) эмитит независимо от того, слушает ли его кто-нибудь.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/what-is-flow-and-what-is-the-difference-between-a-cold-and-a-hot-stream/)

### 2. Чем `Flow` отличается от `Sequence` и почему внутри билдера `sequence { }` нельзя вызвать `delay`?

Оба выдают значения лениво, по одному, но `Sequence` работает синхронно: потребитель вытягивает каждое значение через `next()`, а его поток выполняет продюсер до следующего `yield`. `Flow` построен на suspend-функциях, поэтому его продюсер может ждать таймер или сеть, не блокируя поток.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74201)

### 3. Какие операторы Flow терминальные, почему цепочка, которая заканчивается на `onEach { }`, ничего не делает, и что возвращает `launchIn(scope)`?

Терминальные операторы запускают сбор: `collect`, `first`, `toList`, `fold` и подобные являются suspend-функциями, а `launchIn` собирает flow в новой корутине. `map`, `filter` и `onEach` лишь оборачивают flow в новый, поэтому цепочка, которая заканчивается на `onEach { }`, ничего не выполняет.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74202)

### 4. Чем `StateFlow` отличается от `SharedFlow` и когда использовать каждый?

`StateFlow` нужен для стейта экрана: он всегда хранит текущее значение, требует начальное и пропускает равные значения. `SharedFlow` даёт настраиваемую рассылку без текущего значения, для событий, которые должен увидеть каждый подписчик.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/what-is-the-difference-between-stateflow-and-sharedflow/)

### 5. Найдите баг: после нажатия «Добавить» товар попадает в корзину, но список на экране не обновляется.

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

`StateFlow` отбрасывает новое значение, равное текущему, а `_cart.value = items` присваивает тот же самый список, который уже в нём лежит. Ничего не эмитится, поэтому экран продолжает показывать старую корзину.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-64024)

### 6. Найдите баг: экран показывает имя пользователя, но счётчик непрочитанных, который собирается строкой ниже, так и не появляется.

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

`collect` на `StateFlow` никогда не возвращается, потому что горячий flow не завершается, и корутина застревает на первой строке: до второго `collect` дело не доходит. Запускайте каждый сбор в своём `launch` внутри блока `repeatOnLifecycle`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74203)

### 7. Что такое `Channel`, чем он отличается от `Flow` и что меняют для `send` ёмкости `RENDEZVOUS`, `BUFFERED`, `CONFLATED` и `UNLIMITED`?

`Channel` представляет собой горячую очередь между корутинами: `send` кладёт элемент, `receive` забирает его, и каждый элемент достаётся ровно одному получателю. `Flow` является холодным описанием, которое запускается заново для каждого сборщика, а канал существует сам по себе, даже когда никто не получает.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/what-is-a-channel-how-does-it-differ-from-a-flow/)

### 8. На каком потоке выполняется каждый пронумерованный шаг этого flow и как работает `flowOn`?

```kotlin
// launched from viewModelScope (Dispatchers.Main)
repo.rows()                          // flow { emit(db.readAll()) }
  .map { it.toUi() }                 // (1)
  .flowOn(Dispatchers.IO)
  .filter { it.isNotEmpty() }        // (2)
  .flowOn(Dispatchers.Default)
  .collect { render(it) }            // (3)
```

`flowOn` меняет контекст только для операторов выше себя, до предыдущего `flowOn`. Поэтому `db.readAll()` и `map` (1) выполняются на `IO`, `filter` (2) на `Default`, а `collect` (3) на `Main`, где была запущена собирающая корутина.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-64021)

### 9. Найдите баг: этот flow загружает две страницы параллельно и падает с `IllegalStateException: Flow invariant is violated`.

```kotlin
fun feed(api: FeedApi): Flow<List<Post>> = flow {
  coroutineScope {
    launch { emit(api.page(1)) }   // each page in its own coroutine
    launch { emit(api.page(2)) }
  }
}
```

`emit` вызывается из корутин, запущенных через `launch`, а не из корутины, которая собирает flow, и `flow { }` это запрещает: «Emission from another coroutine is detected». Используйте `channelFlow { }`: его `send` можно вызывать из любого числа дочерних корутин.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74205)

### 10. Что выведет этот код с `zip`, а что с `combine`? Когда вместо них нужен `merge`?

```kotlin
val numbers = flow { for (n in 1..3) { delay(100); emit(n) } }        // at 100, 200, 300 ms
val letters = flow { delay(150); emit("A"); delay(100); emit("B") }   // at 150, 250 ms

fun main() = runBlocking {
  numbers.zip(letters) { n, l -> "$n$l" }.collect { print("$it ") }
  println()
  numbers.combine(letters) { n, l -> "$n$l" }.collect { print("$it ") }
}
```

`zip` выводит `1A 2B`: он составляет пары по позиции и останавливается, как только заканчивается один из flow, поэтому `3` остаётся без пары. `combine` выводит `1A 2A 2B 3B`: когда у обоих flow уже есть значение, он выдаёт последнюю пару при каждом эмите любого из них.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74206)

### 11. `flatMapConcat`, `flatMapMerge` или `flatMapLatest`: что использовать для поиска по мере ввода и что ещё нужно в этом пайплайне?

`flatMapLatest`: когда приходит новый запрос, он отменяет запрос для старого, и устаревшие результаты не могут перезаписать свежие. Вокруг него `debounce` ждёт паузы в наборе, а `distinctUntilChanged` отбрасывает повторный запрос.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/flatmapconcat-flatmapmerge-or-flatmaplatest/)

### 12. Чем отличаются `debounce`, `sample` и throttle-first и что из них подходит для строки поиска, потока с датчика и кнопки «Оплатить»?

`debounce(300)` выдаёт значение, только если за 300 мс не пришло более нового, `sample(300)` раз в 300 мс выдаёт самое свежее значение, а throttle-first выдаёт первое значение и игнорирует остальные в течение окна. Строка поиска: `debounce`. Датчик: `sample`. Кнопка «Оплатить»: throttle-first.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74207)

### 13. Flow эмитит быстрее, чем сборщик успевает обрабатывать. Что происходит по умолчанию и как это меняют `buffer`, `conflate` и `collectLatest`?

По умолчанию ничего не теряется: `emit` приостанавливается, пока сборщик не обработает предыдущее значение, и продюсер замедляется до его темпа. `buffer` даёт им работать одновременно, `conflate` оставляет только новейшее значение, `collectLatest` отменяет медленный обработчик при новом.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/a-flow-emits-faster-than-the-collector-can-process/)

### 14. Почему `catch` не видит исключение из блока `collect` и где в цепочке flow должны стоять `retry` и `catch`?

`catch` обрабатывает только исключения апстрима (операторов выше себя), а исключение в `collect { }` находится ниже и уходит прямо в собирающую корутину. Стройте цепочку так: источник, `retryWhen`, `map`, `catch`, а рискованную работу сборщика переносите в `onEach` выше `catch`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/why-doesnt-catch-see-the-exception-thrown-in-your-collect-block/)

### 15. Как работают `onStart`, `onCompletion` и `onEmpty` и где сбрасывать флаг загрузки, чтобы он сбрасывался и при ошибке, и при отмене?

`onStart` выполняется до запуска апстрима и может выдать первое значение, `onEmpty` срабатывает, когда апстрим завершился, не выдав ничего, а `onCompletion` выполняется после окончания flow по любой причине: успех, исключение или отмена. Флаг загрузки, поднятый в `onStart`, сбрасывают в `onCompletion`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74208)

### 16. Когда функция репозитория должна возвращать `Flow<T>`, а когда быть `suspend fun`, которая возвращает `T`?

Возвращайте `Flow<T>`, когда данные могут меняться, пока на них смотрят, и вызывающий должен видеть каждое изменение: Room-запрос, настройка в DataStore, сокет. Делайте `suspend fun` для разовой операции с одним результатом: сетевой запрос, запись, команда.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74209)

### 17. Что делают `stateIn` и `shareIn` и что на самом деле контролирует `SharingStarted.WhileSubscribed(5_000)`?

`stateIn` и `shareIn` один раз собирают холодный апстрим и раздают его многим подписчикам; `SharingStarted` решает, когда этот сбор начинается и заканчивается. С `WhileSubscribed(5_000)` апстрим переживает поворот экрана и останавливается через 5 секунд после ухода последнего подписчика.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/what-do-statein-and-sharein-do/)

### 18. Где должна стартовать первая загрузка экрана: в `init { }` ViewModel, в `LaunchedEffect` или во flow, отданном через `stateIn`? Чего стоит каждый вариант?

Обычно внутри flow, отданного через `stateIn(viewModelScope, WhileSubscribed(5_000), initial)`: загрузка стартует, когда экран впервые начинает сбор, переживает поворот и останавливается, когда никто не смотрит. `init { }` запускает её при создании, а `LaunchedEffect` повторяет на каждом повороте.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74210)

### 19. Один медленный подписчик шины событий на `MutableSharedFlow` тормозит остальных подписчиков и эмиттер. Почему и что меняют `extraBufferCapacity` и `onBufferOverflow`?

У `SharedFlow` один буфер на всех подписчиков, и слот освобождается, только когда его забрал самый медленный. У `MutableSharedFlow()` буфера нет совсем, поэтому `emit` приостанавливается, пока значение не заберут все подписчики: эмиттер идёт в темпе медленного подписчика, а быстрые ждут вместе с ним.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74211)

### 20. Как `Flow` устроен под капотом (`Flow`, `FlowCollector`) и как написать собственный оператор?

`Flow` является интерфейсом с одной функцией, `suspend fun collect(collector: FlowCollector<T>)`, и у `FlowCollector` она тоже одна: `suspend fun emit(value: T)`. Сбор выполняет код продюсера, а каждый `emit` напрямую вызывает код сборщика, без очереди и без потока между ними.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-flow/#q-74212)
