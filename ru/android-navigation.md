# Навигация в Android: вопросы на собеседовании

Navigation Component, Safe Args, типизированные маршруты, deep links, back stack, predictive back. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-navigation/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. В приложении с одной Activity и `NavHost` пользователь нажимает «Назад». Что происходит и с какого стека снимается экран?

`NavHost` регистрирует `OnBackPressedCallback`, который включён, пока в его стеке больше одной записи, поэтому «Назад» сначала снимает верхний экран со стека NavController; только на стартовом destination нажатие проходит дальше и завершает Activity.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/in-a-single-activity-app-with-a-navhost-what-happens-when-the-user-presses-back/)

### 2. Чем Up отличается от Back?

Back хронологический: он отменяет последний шаг пользователя и может вывести из приложения. Up иерархический: он ведёт на логический родительский экран и никогда не покидает ваше приложение.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68017)

### 3. Почему в аргумент навигации передают id, а не весь объект?

Аргумент хранится как копия, замороженная в `Bundle` в момент перехода, поэтому целый объект устаревает, съедает лимит сохранённого состояния и не может прийти из deep link. Передавайте id, а актуальные данные экран пусть загружает из репозитория.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/why-should-you-pass-an-id-rather-than-the-whole-object-as-a-navigation-argument/)

### 4. Зачем оборачивать `AlertDialog` в `DialogFragment` и что происходит с обычным диалогом при повороте экрана?

Обычный `AlertDialog` принадлежит окну Activity, поэтому поворот уничтожает его вместе с Activity, и никто его не пересоздаёт. `DialogFragment` принадлежит `FragmentManager`, который пересоздаёт и снова показывает его после поворота или смерти процесса.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68021)

### 5. Как передать аргументы между destination: Safe Args или `@Serializable`-маршруты?

Для XML-графов Gradle-плагин Safe Args генерирует классы `Directions` и `Args` из тегов `<argument>`; начиная с Navigation 2.8 можно вместо этого объявить `@Serializable`-класс маршрута, переходить с его экземпляром и читать обратно через `toRoute()`. В обоих случаях всё оказывается в `Bundle`.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/how-do-you-pass-arguments-between-destinations/)

### 6. Что делают `popUpTo`, `inclusive` и `launchSingleTop`, и как убрать экраны логина из стека после входа?

`popUpTo(X)` перед переходом снимает со стека всё, что выше `X`, `inclusive = true` снимает и сам `X`, а `launchSingleTop` переиспользует destination, если он уже наверху. После входа один вызов `navigate(Home)` с `popUpTo<AuthGraph> { inclusive = true }` не оставляет пути назад.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68004)

### 7. Что такое вложенный граф навигации и как привязать ViewModel к нему?

Вложенный граф объединяет destination в один флоу со своим стартовым экраном и сам лежит в стеке отдельной записью. Если взять эту запись как `ViewModelStoreOwner`, все экраны флоу получат одну общую ViewModel, которая очищается, когда флоу снимают со стека.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/what-is-a-nested-navigation-graph/)

### 8. Как вернуть результат с экрана на предыдущий?

Запишите значение в `previousBackStackEntry.savedStateHandle` и сделайте pop; вызывающий экран наблюдает за `SavedStateHandle` своей записи. Это переживает поворот и смерть процесса, в отличие от колбэка или общей ViewModel.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68007)

### 9. Найдите баг: после выбора города `CityPicker` закрывается, но экран поиска так и не показывает город.

```kotlin
NavHost(navController, startDestination = Home) {
  composable<Home> { HomeScreen(onSearch = { navController.navigate(Search) }) }
  composable<Search> { entry ->
    val cityId by entry.savedStateHandle
      .getStateFlow<Long?>("city_id", null)
      .collectAsStateWithLifecycle()
    SearchScreen(cityId, onPickCity = { navController.navigate(CityPicker) })
  }
  composable<CityPicker> {
    CityList(onPick = { city ->
      navController.popBackStack()
      navController.previousBackStackEntry
        ?.savedStateHandle?.set("city_id", city.id)
    })
  }
}
```

Результат записывается после `popBackStack()`. Pop синхронный, поэтому к этому моменту `previousBackStackEntry` указывает на запись под Search (здесь Home): город попадает в `SavedStateHandle` экрана Home, и Search его так и не видит.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68019)

### 10. Пользователи жалуются: «Назад» проходит по всем нажатым вкладкам, а каждая вкладка забывает скролл и глубину. Что не так с этим нижним меню?

```kotlin
val current by navController.currentBackStackEntryAsState()

NavigationBar {
  tabs.forEach { tab ->
    NavigationBarItem(
      selected = current?.destination?.hasRoute(tab.route::class) == true,
      onClick = { navController.navigate(tab.route) },
      icon = { Icon(tab.icon, contentDescription = null) },
      label = { Text(tab.label) }
    )
  }
}
```

Каждый тап вызывает обычный `navigate`, поэтому вкладки складываются в один стек и ничего не сохраняется. Переключение вкладки должно снимать со стека всё до стартового destination с `saveState = true` и переходить с `restoreState = true` и `launchSingleTop = true`.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68006)

### 11. Этот экран иногда кладёт Login в стек дважды. Почему, и где должна жить проверка логина?

```kotlin
@Composable
fun ProfileScreen(loggedIn: Boolean, navController: NavController) {
  if (!loggedIn) {
    navController.navigate(Login)
  }
  ProfileContent()
}
```

Тело composable может выполняться много раз (рекомпозиция, кадры анимации), поэтому `navigate()`, написанный там, срабатывает снова и снова и копит Login в стеке. Навигация относится к побочным эффектам: делайте её в `LaunchedEffect` или по событию из ViewModel, а лучше выберите стартовый destination до появления `NavHost`.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68010)

### 12. Найдите баг: быстрый двойной тап по заказу открывает его детали дважды, и первое «Назад» снова показывает тот же заказ.

```kotlin
composable<Orders> {
  val vm: OrdersViewModel = hiltViewModel()
  val orders by vm.orders.collectAsStateWithLifecycle()
  LazyColumn {
    items(orders, key = { it.id }) { order ->
      OrderRow(
        order = order,
        onClick = { navController.navigate(OrderDetail(order.id)) }
      )
    }
  }
}
```

Второй тап ничто не останавливает: во время анимации выхода список ещё на экране и кликабелен, поэтому двойной тап вызывает `navigate()` дважды и кладёт `OrderDetail` в стек два раза. Если обернуть клик в `dropUnlessResumed`, все тапы после первого перехода игнорируются.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68020)

### 13. Deep link из уведомления открывает детали заказа, а «Назад» ведёт на Home (или закрывает приложение) вместо списка заказов. Как исправить стек?

Когда deep link запускает новую задачу, Navigation строит стек по иерархии графа: из стартовых destination родительских графов. Положите `OrderDetail` во вложенный граф со стартовым destination `OrderList`, и «Назад» приведёт к списку.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/a-notification-deep-link-opens-order-detail-and-back-goes-to-home-or-leaves/)

### 14. Чем deep link отличается от Android App Link и как App Link проходит верификацию?

Deep link означает любой URI, который совпал с вашим intent-filter, поэтому пользователь может увидеть выбор приложения. App Link представляет собой `https`-ссылку с `android:autoVerify="true"`, которую система проверяет по `assetlinks.json` вашего домена и затем сразу открывает в приложении.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/what-is-the-difference-between-a-deep-link-and-an-android-app-link/)

### 15. `NavBackStackEntry` одновременно реализует `LifecycleOwner`, `ViewModelStoreOwner` и `SavedStateRegistryOwner`. Что это значит для состояния экрана?

У каждого destination в стеке свой жизненный цикл, своё хранилище ViewModel и своё сохранённое состояние, и всем этим владеет его запись. Они переживают поворот и перекрытие другим экраном и уничтожаются вместе, когда запись снимают со стека.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68008)

### 16. Одна Activity или несколько: что выбрать в 2026 году и когда вторая Activity оправдана?

По умолчанию берите одну Activity: один `NavHost` владеет всем стеком, поэтому переходы, общие ViewModel и deep links живут в одном месте. Вторая Activity нужна только там, где сама граница задачи или окна и есть смысл.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/single-activity-or-multiple-activities/)

### 17. Что такое predictive back и что нужно поменять в существующем приложении для его поддержки?

Predictive back показывает превью того, куда ведёт «Назад», пока пользователь ещё ведёт пальцем, поэтому система должна знать до начала жеста, обработает ли его приложение. Это сообщают включёнными колбэками, а не переопределением `onBackPressed()`.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68011)

### 18. Как тестировать навигацию в Compose-приложении?

Экраны не должны знать про `NavController`: они принимают лямбды вроде `onOpenOrder: (Long) -> Unit`, и тест проверяет вызов лямбды. Связку графа тестируйте отдельно через `TestNavHostController`, проверяя стек.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68016)

### 19. Как в многомодульном приложении `:feature:checkout` открывает экран из `:feature:profile`, не завися от него?

Все фичи должен видеть только `:app`: каждая фича отдаёт расширение `NavGraphBuilder` и принимает исходящую навигацию лямбдами, а `:app` их связывает. Второй вариант предполагает общий модуль `:core:navigation`, где лежат только классы маршрутов.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68014)

### 20. На планшете список и детали видны рядом. Почему пушить детали отдельным destination неправильно и что использовать вместо этого?

Линейный стек предполагает один видимый destination. С двумя панелями `List -> Detail` утверждает, что пользователь ушёл со списка, который всё ещё на экране, и «Назад» как будто ничего не делает. Держите list-detail одним destination, а выбор пусть хранит навигатор панелей.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68013)

### 21. Что такое Navigation 3 и что меняется по сравнению с `NavController`?

Navigation 3 (стабильна с конца 2025 года) делает стек снапшот-списком ключей, которым вы владеете и который сами меняете, а `NavDisplay` рисует то, что в нём лежит. Навигация превращается в обычные операции со списком вместо вызовов `NavController`.

[Полный ответ →](https://irbisa.com/ru/topic/android-navigation/#q-68015)
