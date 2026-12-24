# Основы Jetpack Compose: вопросы на собеседовании

Composable-функции, модификаторы, layout, рекомпозиция, Material 3. Junior · 23 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/compose-fundamentals/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое Jetpack Compose и чем он отличается от View-системы?

Jetpack Compose представляет собой декларативный UI-тулкит Android: вы пишете Kotlin-функции с `@Composable`, которые описывают UI для текущего состояния, а Compose вызывает их заново, когда это состояние меняется.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-jetpack-compose/)

### 2. Что такое composable-функция и почему `@Composable`-функцию можно вызвать только из другой composable-функции?

Composable называют Kotlin-функцию с аннотацией `@Composable`, которая не возвращает UI, а эмитит его в композицию. Плагин компилятора Compose добавляет ей скрытый параметр `Composer`, и передать его дальше может только другая composable-функция.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-a-composable-function/)

### 3. Что такое рекомпозиция, когда она происходит и как Compose решает, что перезапустить?

Рекомпозицией называют повторный вызов composable-функций, когда прочитанное ими состояние изменилось, чтобы UI соответствовал новому состоянию. Перезапускаются только скоупы, которые читали изменившееся состояние, а дочерние composable-функции с неизменными аргументами пропускаются.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-recomposition-when-does-it-happen/)

### 4. Что такое `Modifier` в Compose и почему важен порядок модификаторов?

`Modifier` представляет собой упорядоченную неизменяемую цепочку декораций (размер, отступы, фон, обработка нажатий, семантика), применяемую к composable-функции. Каждый модификатор оборачивает всё, что идёт после него, поэтому смена порядка меняет результат.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-a-modifier-in-compose/)

### 5. Как `Row`, `Column` и `Box` располагают дочерние элементы и как управлять отступами, выравниванием и весом?

`Column` складывает элементы вертикально, `Row` складывает горизонтально, а `Box` кладёт их друг на друга. Arrangement управляет расстановкой по главной оси, alignment отвечает за поперечную.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/how-do-row-column-and-box-lay-out-their-children/)

### 6. Чем `LazyColumn` отличается от `Column` и как `LazyColumn` соотносится с `RecyclerView`?

`Column` компонует и измеряет все дочерние элементы сразу, а `LazyColumn` обрабатывает только видимые элементы плюс несколько следующих. `Column` подходит для короткого фиксированного набора, `LazyColumn` годится для любого длинного или неограниченного списка.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-the-difference-between-lazycolumn-and-column/)

### 7. Как написать переиспользуемую composable-функцию, чтобы вызывающий сам решал, что будет внутри?

Используйте слот: параметр типа `@Composable () -> Unit`, который компонент вызывает там, где должно быть содержимое вызывающего. Компонент отвечает за раскладку и стили, а вызывающий отвечает за содержимое; так устроены `Scaffold`, `Button` и `TopAppBar`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/#q-64102)

### 8. Как работает тематизация с Material 3 в Compose?

Тема Material 3 задаётся одним composable, `MaterialTheme`, который хранит цветовую схему, типографику и формы; каждый Material-компонент под ним читает их через `MaterialTheme.colorScheme`, `.typography` и `.shapes`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/how-does-theming-work-with-material-3-in-compose/)

### 9. Что такое `Scaffold`, какие слоты он даёт и почему для показа snackbar нужна корутина?

`Scaffold` раскладывает экран Material 3 по слотам (`topBar`, `bottomBar`, `floatingActionButton`, `snackbarHost`) и передаёт оставшуюся область контента как `PaddingValues`. `SnackbarHostState.showSnackbar` объявлена как suspend-функция: она возвращается, только когда snackbar скрыт.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/#q-64108)

### 10. Как собрать форму входа в Compose: состояние `TextField`, `KeyboardOptions`, IME-действие и переход фокуса к следующему полю?

Каждое поле представляет собой `OutlinedTextField`, текст которого хранится в вашем состоянии. `KeyboardOptions` выбирает клавиатуру и её кнопку действия, а `KeyboardActions` решает, что эта кнопка делает: переводит фокус на следующее поле или отправляет форму.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/#q-64122)

### 11. Как работают функции `@Preview` и как сделать экран пригодным для превью?

`@Preview` помечает composable, который Android Studio отрисовывает без запуска приложения: без Activity, без ViewModel, без DI-графа. Поэтому экран отображается в превью, только если всё нужное приходит в него параметрами.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/how-do-preview-functions-work/)

### 12. Новую фичу вы бы писали на Compose или на XML, и какие у Compose реальные ограничения в продакшене?

Для новой фичи в 2026 году Compose является выбором по умолчанию: меньше кода, UI управляется состоянием, а новые UI-API (Material 3, адаптивные раскладки) Google выпускает сначала для Compose. XML ещё оправдан внутри большого модуля на View, который команда в ближайшее время трогать не будет.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/would-you-build-a-new-feature-in-compose-or-in-xml/)

### 13. Из каких трёх фаз состоит кадр в Compose (composition, layout, drawing), и почему изменение состояния может вообще не запускать composition?

Кадр проходит до трёх фаз по порядку: composition решает, что показать, layout измеряет и размещает каждый узел, drawing его рисует. Compose запоминает, в какой фазе прочитано состояние, поэтому значение, прочитанное только в лямбде layout или draw, перезапускает эту фазу и следующие, но не composition.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-are-the-three-phases-of-a-compose-frame-composition-layout-drawing/)

### 14. Каждый `Box` ниже отличается только цепочкой модификаторов. Какого он размера и какая его часть закрашена?

```kotlin
Column {
  // A
  Box(Modifier.size(100.dp).size(50.dp).background(Color.Red))
  // B
  Box(Modifier.size(50.dp).padding(10.dp).background(Color.Green))
  // C
  Box(Modifier.padding(10.dp).size(50.dp).background(Color.Blue))
  // D
  Box(
    Modifier.width(200.dp).requiredWidth(80.dp)
      .height(40.dp).background(Color.Gray)
  )
}
```

A будет 100×100 dp, весь красный; B будет 50×50 с зелёным центром 30×30; C будет 70×70 с синим квадратом 50×50 и отступом 10 dp; D занимает слот шириной 200 dp, а серый блок 80×40 стоит в нём по центру.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/#q-64118)

### 15. Найдите баг: пользователь раскрывает одно сообщение, сверху приходит новое, и раскрытым оказывается уже другое сообщение.

```kotlin
@Composable
fun InboxList(messages: List<Message>, onOpen: (Message) -> Unit) {
  LazyColumn {
    items(messages) { message ->
      var expanded by remember { mutableStateOf(false) }
      MessageRow(
        message = message,
        expanded = expanded,
        onToggle = { expanded = !expanded },
        onOpen = { onOpen(message) },
      )
    }
  }
}
```

У `items(messages)` нет `key`, поэтому `remember`-состояние каждой строки привязано к её позиции, а не к сообщению. Когда сообщение вставляется сверху, все сообщения сдвигаются на одну позицию вниз, а `expanded = true` остаётся на своём месте и раскрывает то сообщение, которое теперь там.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/#q-64119)

### 16. Какой жизненный цикл у composable и как из Compose реагировать на события жизненного цикла Activity?

Composable входит в композицию, рекомпозируется ноль или больше раз и покидает её. Этот жизненный цикл отделён от жизненного цикла Activity: уход в фон ничего не удаляет из композиции, поэтому события уровня экрана вроде `ON_START` нужно отслеживать явно.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-the-lifecycle-of-a-composable/)

### 17. Найдите баг: по логам бэкенда этот экран продолжает дёргать API счёта каждые 10 секунд после того, как пользователи нажали Home.

```kotlin
@Composable
fun LiveScoresScreen(viewModel: ScoresViewModel) {
  val scores by viewModel.scores.collectAsStateWithLifecycle()

  LaunchedEffect(Unit) {
    while (true) {
      viewModel.refresh()
      delay(10.seconds)
    }
  }

  ScoreList(scores)
}
```

`LaunchedEffect` привязан к композиции, а не к жизненному циклу Activity. Нажатие Home только останавливает Activity; композиция остаётся жива, поэтому цикл `while (true)` продолжает вызывать `refresh()` каждые 10 секунд, пока Activity не уничтожена или процесс не убит.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/#q-64120)

### 18. Как работать с edge-to-edge и window insets в Compose и что изменилось для приложений с таргетом Android 15 и 16?

Приложения с таргетом Android 15 (API 35) рисуются edge-to-edge, поэтому контент оказывается под статус-баром и навигационной панелью, пока вы не примените window insets, через `innerPadding` у `Scaffold` или inset-модификаторы вроде `safeDrawingPadding()`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/how-do-you-handle-edge-to-edge-and-window-insets-in-compose/)

### 19. Как адаптировать экран на Compose под планшеты, складные устройства и окна изменяемого размера, и что Android 16 меняет для приложений с фиксированной ориентацией?

Выбирайте раскладку по классу размера окна, а не по устройству: читайте `currentWindowAdaptiveInfoV2().windowSizeClass` и переключайте раскладку на ширинах 600 dp и 840 dp. С `targetSdk 36` Android 16 игнорирует фиксацию ориентации и запрет ресайза на дисплеях шириной от 600 dp.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/#q-64123)

### 20. Как работает Navigation Compose и как передавать аргументы между экранами?

Navigation Compose хранит back stack composable-destination внутри `NavHost`, которым управляет `NavController`. Начиная с Navigation 2.8 маршрутами служат `@Serializable`-классы, поэтому аргументы становятся типизированными свойствами, а не строковыми шаблонами.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/how-does-navigation-compose-work/)

### 21. Как показать Android View внутри Compose и composable-функцию внутри существующего XML-экрана?

`AndroidView` встраивает View в composable, а `ComposeView` встраивает composable в иерархию View. Вместе они позволяют переводить приложение по одному экрану или компоненту.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/how-do-you-show-an-android-view-inside-compose-and-a-composable-inside/)

### 22. Что такое дерево семантики в Compose и как его используют сервисы доступности и UI-тесты?

Рядом с деревом UI Compose строит дерево семантики, которое описывает смысл каждого элемента: текст, роль, состояние, доступные действия. TalkBack и тестовые API Compose читают только это дерево, а не вашу разметку.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-the-semantics-tree-in-compose/)

### 23. `Row`, `Column` и `Box` не выражают нужную раскладку. Как написать свою и какое правило нельзя нарушать?

Composable `Layout` даёт вам дочерние элементы как measurable плюс входящие ограничения; вы измеряете каждый элемент, выбираете свой размер и расставляете элементы. Правило: каждый дочерний элемент можно измерить только один раз за проход layout.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/row-column-and-box-cannot-express-the-layout-you-need/)
