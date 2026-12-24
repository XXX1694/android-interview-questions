# Архитектура Android: вопросы на собеседовании

MVVM, Clean Architecture, Repository, ViewModel, UseCase, UDF. Middle · 23 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-architecture/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое паттерн Repository и зачем его используют в Android-приложениях?

Repository является единственным классом, у которого остальное приложение спрашивает данные определённого вида: он прячет, пришли ли они из сети, Room, DataStore или памяти, и возвращает доменные модели.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-is-the-repository-pattern/)

### 2. Что такое однонаправленный поток данных (UDF) на Android-экране?

Состояние течёт вниз от ViewModel к UI, а события идут вверх от UI к ViewModel; UI никогда не меняет состояние сам, он только просит об этом ViewModel.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-is-unidirectional-data-flow-udf-in-an-android-screen/)

### 3. Какие классические паттерны проектирования можно найти внутри Android SDK и популярных библиотек?

Стоит назвать паттерны, которые сидят внутри SDK (Proxy, Chain of Responsibility, Composite, Decorator и Facade), и к каждому класс, с которым вы работали: `retrofit.create`, интерсепторы OkHttp, `ViewGroup`, `ContextWrapper`, `Glide.with(...)`.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/which-classic-design-patterns-can-you-point-to-inside-the-android-sdk/)

### 4. Что такое Android Jetpack и что входит в его Architecture Components?

Android Jetpack представляет собой набор библиотек AndroidX (`androidx.*`), которые поставляются внутри приложения, а не с ОС, поэтому одинаково работают на любой поддерживаемой версии Android. Его Architecture Components (Lifecycle, ViewModel, LiveData, Room) составляют основу структуры приложения.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-is-android-jetpack/)

### 5. Что такое lifecycle-aware компоненты и как узнать, что всё приложение ушло в фон?

Lifecycle-aware компонент наблюдает за `LifecycleOwner` и сам запускается и останавливается, так что Activity больше не нужно дёргать его из `onStart` и `onStop`; для приложения целиком наблюдают за `ProcessLifecycleOwner`.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-are-lifecycle-aware-components/)

### 6. MVC, MVP, MVVM и MVI на Android: чем они на самом деле различаются и к чему приходит приложение на Compose?

Различие в том, как UI узнаёт об изменении: в MVC и MVP изменения проталкиваются во вью вызовами методов, MVVM выставляет наблюдаемое состояние, а MVI сужает его до одного неизменяемого объекта, который меняется только через объявленные действия.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/mvc-mvp-mvvm-and-mvi-on-android/)

### 7. Что такое Clean Architecture на Android: какие в ней слои, что такое правило зависимостей и где живут UseCase?

Код делится на слои presentation, domain и data, а зависимости направлены только внутрь: UI зависит от domain, data-слой реализует интерфейсы, объявленные в domain, а сам domain ничего не импортирует из Android, Retrofit или Room.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-is-clean-architecture-on-android/)

### 8. Как `ViewModel` переживает поворот экрана, когда она его не переживает и как в неё попадают параметры конструктора?

При смене конфигурации Activity пересоздаётся, но её `ViewModelStore` передаётся новому экземпляру, поэтому возвращается та же ViewModel; очищается она, только когда владелец завершается насовсем, а смерть процесса не переживает ничего из её содержимого.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/how-does-a-viewmodel-survive-rotation-when-does-it-not-survive/)

### 9. Что не так с этой ViewModel и почему ViewModel нельзя держать `Activity`, `View` или `Context`?

```kotlin
class ProfileViewModel(
  private val activity: Activity,
  private val repo: ProfileRepository
) : ViewModel() {
  val state = MutableStateFlow(ProfileUiState())

  fun load() {
    GlobalScope.launch {
      val user = repo.user()
      state.value = state.value.copy(name = user.name)
      Toast.makeText(activity, activity.getString(R.string.loaded), Toast.LENGTH_SHORT).show()
    }
  }
}
```

Она удерживает Activity после поворота, падает, показывая Toast из фонового потока, продолжает работать после ухода с экрана и позволяет UI писать в своё состояние; ViewModel не должна зависеть ни от чего с временем жизни UI, а работу с UI стоит оставить экрану.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/#q-64410)

### 10. `LiveData` или `StateFlow` в ViewModel: что даёт каждый из них, и почему новые приложения выбирают `StateFlow`?

Оба хранят текущее значение, на которое подписан UI. `LiveData` сам учитывает жизненный цикл, но привязан к Android и главному потоку; `StateFlow` написан на чистом Kotlin, требует начальное значение, поддерживает все операторы Flow, а жизненный цикл получает через `repeatOnLifecycle` или `collectAsStateWithLifecycle()`.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/livedata-or-stateflow-in-a-viewmodel/)

### 11. Что получит наблюдатель `count`, когда `bump()` выполняется в главном потоке, и чем отличаются `setValue` и `postValue`?

```kotlin
class CounterViewModel : ViewModel() {
  private val _count = MutableLiveData(0)
  val count: LiveData<Int> = _count

  // called on the main thread while an observer is STARTED
  fun bump() {
    _count.postValue(1)
    _count.postValue(2)
    _count.value = 3
  }
}
```

Наблюдатель получит `0`, затем `3`, затем `2`: `setValue` доставляет значение сразу, а `postValue` лишь запоминает последнее и выполняет одну задачу в главном потоке позже, поэтому `1` теряется, а устаревшее `2` перезаписывает `3`.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/#q-64417)

### 12. Что должно лежать внутри UseCase и когда добавление UseCase оказывается просто церемонией?

UseCase описывает одну бизнес-операцию, оформленную как единственный вызываемый класс, и он оправдан, когда логика разделяется между экранами или слишком сложна, чтобы ею владела ViewModel.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-belongs-inside-a-usecase/)

### 13. Как моделировать состояние экрана: sealed-иерархией Loading/Success/Error или одним data-классом с флагами? Что ломается в каждом варианте?

Sealed-иерархия не даёт перепутать взаимоисключающие фазы, а один data-класс закрывает куда более частый случай, когда контент, обновление и ошибка истинны одновременно.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/#q-64403)

### 14. Как отправить одноразовое событие (навигация, показ snackbar) из ViewModel, и как `SharedFlow`, `Channel` или состояние могут его потерять или повторить?

`SharedFlow` теряет событие, отправленное, пока экран ничего не собирает, флаг в состоянии срабатывает повторно после поворота, если UI его не сбросил, а `Channel` хранит событие, пока его не заберёт один коллектор. Рекомендация Google идёт дальше: описать результат как состояние, а UI пусть сообщит, что обработал его.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/#q-64424)

### 15. Найдите баг: пользователи жалуются, что выбранный на экране поиска фильтр иногда сбрасывается сам.

```kotlin
class SearchViewModel(private val repo: SearchRepository) : ViewModel() {
  private val _state = MutableStateFlow(SearchUiState())
  val state: StateFlow<SearchUiState> = _state.asStateFlow()

  fun onFilterChange(filter: Filter) {
    _state.update { it.copy(filter = filter) }
  }

  fun refresh() {
    viewModelScope.launch {
      val current = _state.value
      val results = repo.search(current.query)
      _state.value = current.copy(results = results)
    }
  }
}
```

`refresh()` записывает обратно снимок состояния, сделанный до того, как `repo.search` приостановился, поэтому всё, что изменилось, пока запрос был в пути (например, фильтр, выбранный во время загрузки), затирается старым значением, когда приходят результаты.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/#q-64421)

### 16. API отдаёт `UserDto`, Room хранит `UserEntity`, экран рисует `UserUiModel`. Когда три класса оправданы, а когда это просто код маппинга?

Второй класс оправдан только тогда, когда иначе два слоя пришлось бы менять одновременно; любой другой маппер означает сопровождение, за которое вы платите просто так.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/#q-64408)

### 17. Что делает Android-код трудным для юнит-тестирования и какие решения делают ViewModel и UseCase тестируемыми?

Код становится нетестируемым, когда сам тянется за зависимостями (синглтонами, `Context`, настоящими часами, захардкоженным диспетчером), а не получает их; внедрение через конструктор плюс несколько швов решают почти всё.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-makes-android-code-hard-to-unit-test/)

### 18. Расскажите об архитектуре вашего последнего Android-приложения.

Моё последнее приложение написано на Compose и Hilt с модулями `:app`, `:feature:*` и `:core:*`, где ViewModel экрана отдаёт один `StateFlow` поверх репозитория на Room; затем назовите одно решение, которое защитили бы, и одно, которое изменили бы.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/describe-the-architecture-of-your-last-android-app/)

### 19. Экрану нужны профиль, корзина и фичефлаг, каждый приходит своим Flow из репозитория. Как собрать из них один `StateFlow<UiState>`?

Источники сводят в один объект состояния, который рисует экран, а результат публикуют через `stateIn`, чтобы поворот экрана не перезапускал все запросы снизу.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/a-screen-needs-the-profile-the-cart-and-a-feature-flag-each-arriving-as-its-own/)

### 20. Найдите баг: экран заказов бесконечно мигает между спиннером и списком, а запрос к базе выполняется снова и снова.

```kotlin
class OrdersViewModel(private val repo: OrdersRepository) : ViewModel() {
  val state: StateFlow<OrdersUiState>
    get() = repo.observeOrders()
      .map { orders -> OrdersUiState(orders = orders) }
      .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = OrdersUiState(isLoading = true)
      )
}

@Composable
fun OrdersScreen(vm: OrdersViewModel) {
  val state by vm.state.collectAsStateWithLifecycle()
  OrdersList(state)
}
```

`state` объявлен кастомным геттером, поэтому каждое чтение строит новую цепочку `stateIn`, которая начинается с `isLoading = true` и заново запускает запрос; экран читает его при каждой рекомпозиции, так что каждый пришедший список возвращает свежий flow в состоянии загрузки.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/#q-64422)

### 21. В снекбаре написано «HttpException: HTTP 422», а отменённый запрос после ухода пользователя с экрана показывается как ошибка. Что не так с обработкой ошибок?

Ошибки нужно переводить на той же границе, что и данные: репозиторий превращает транспортные сбои в доменный тип, который UI разбирает исчерпывающе, а то, чем он их ловит, обязано пропускать `CancellationException` наружу нетронутым.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/a-snackbar-reads-httpexception/)

### 22. Как бы вы разбили большое Android-приложение на Gradle-модули, какой модуль от какого может зависеть и как разорвать цикл между двумя фичами?

Один тонкий `:app`, по модулю на фичу и общие модули `:core:*` под ними; фичи зависят от core и никогда друг от друга, и только `:app` видит всё. Это сохраняет параллельную сборку и позволяет компилятору охранять границы.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/how-would-you-split-a-large-android-app-into-gradle-modules-which-module-may/)

### 23. Вам достаётся приложение на фрагментах и XML, где бизнес-логика живёт в фрагментах. Как перевести его на Compose и MVVM без переписывания с нуля?

Мигрируют экран за экраном, от листьев внутрь, добавляя сначала ViewModel и только потом Compose, чтобы каждый коммит можно было выкатить.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/you-inherit-a-fragment-and-xml-app-with-the-business-logic-sitting/)
