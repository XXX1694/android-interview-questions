# Состояние в Compose: вопросы на собеседовании

remember, mutableStateOf, derivedStateOf, поднятие состояния, ViewModel + StateFlow. Middle · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/compose-state/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Обработчик клика у этого счётчика срабатывает, но число на экране не меняется. Что не так?

```kotlin
@Composable
fun Counter() {
    var count = 0
    Button(onClick = { count++ }) {
        Text("Clicked $count times")
    }
}
```

`count` объявлен как обычная локальная переменная: при каждой рекомпозиции она снова становится `0`, а запись в неё ничего не сообщает Compose. Исправление требует обеих частей (`remember`, чтобы сохранить значение, и `mutableStateOf`, чтобы запись стала наблюдаемой).

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64201)

### 2. Что такое `mutableStateOf` и как его изменение запускает рекомпозицию?

`mutableStateOf(value)` создаёт наблюдаемый `MutableState<T>`: когда composable читает `.value`, Compose запоминает это чтение, а когда кто-то записывает новое значение, все composable, которые его читали, ставятся в очередь на рекомпозицию.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-is-mutablestateof-and-how-does-changing-it-trigger-recomposition/)

### 3. Чем `remember` отличается от `rememberSaveable`: что переживает рекомпозицию, поворот экрана и смерть процесса?

`remember` сохраняет значение только между рекомпозициями; `rememberSaveable` дополнительно записывает его в saved instance state, поэтому оно переживает смену конфигурации и смерть процесса.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-is-the-difference-between-remember-and-remembersaveable/)

### 4. Что такое state hoisting, чем stateful-composable отличается от stateless и где должно жить состояние?

State hoisting (подъём состояния) выносит стейт из composable в вызывающий код: composable становится stateless и получает текущее `value` и колбэк `onValueChange`, а stateful-composable сам владеет стейтом через `remember`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-is-state-hoisting-what-is-the-difference-between-stateful-and-stateless/)

### 5. Диалог держит `remember { mutableStateOf(initialName) }`, родитель передаёт новое имя, а поле показывает старое. Почему?

```kotlin
@Composable
fun NameDialog(initialName: String, onSave: (String) -> Unit) {
    var name by remember { mutableStateOf(initialName) }

    AlertDialog(
        onDismissRequest = {},
        confirmButton = { TextButton(onClick = { onSave(name) }) { Text("Save") } },
        text = { TextField(value = name, onValueChange = { name = it }) },
    )
}
```

`remember` выполняет свою лямбду только при первой композиции этого места вызова, а дальше возвращает сохранённое значение, поэтому параметр, изменившийся позже, никогда не попадёт в стейт, который он когда-то инициализировал.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64207)

### 6. Как связать `StateFlow` из ViewModel с Compose: `collectAsStateWithLifecycle`, `collectAsState` или `produceState`?

ViewModel отдаёт `StateFlow<UiState>`, а экран читает его через `collectAsStateWithLifecycle()`, который собирает значения, только пока жизненный цикл не ниже `STARTED`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/how-do-you-connect-a-viewmodels-stateflow-to-compose/)

### 7. Почему добавление элемента в `MutableList` внутри `mutableStateOf` не обновляет экран и что меняют `mutableStateListOf` или новый список?

Snapshot-стейт отслеживает ссылку, которую хранит, а не то, что происходит внутри объекта: `list.add(x)` оставляет тот же экземпляр, поэтому записи в стейт не происходит и ни один читатель не инвалидируется.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/why-does-adding-an-item-to-a-mutablelist-held-in-mutablestateof-not-update/)

### 8. Что такое `derivedStateOf` и какую проблему он решает?

`derivedStateOf { ... }` создаёт стейт, вычисляемый из другого стейта, который уведомляет читателей только при изменении результата, а не при каждом изменении входных данных.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-is-derivedstateof-and-what-problem-does-it-solve/)

### 9. Найдите баг: поле поиска фильтрует список правильно, но после обновления данных родителем список остаётся прежним.

```kotlin
@Composable
fun ProductList(products: List<Product>, maxPrice: Int) {
    var query by rememberSaveable { mutableStateOf("") }
    val visible by remember {
        derivedStateOf {
            products.filter { it.price <= maxPrice && it.name.contains(query, ignoreCase = true) }
        }
    }

    Column {
        TextField(value = query, onValueChange = { query = it })
        LazyColumn {
            items(visible, key = { it.id }) { ProductRow(it) }
        }
    }
}
```

`remember` без ключей создаёт `derivedStateOf` один раз, и его лямбда хранит `products` и `maxPrice` из первой композиции. `State` здесь только `query`, поэтому ввод текста фильтрует список заново, а новый лимит цены или свежие данные с сервера игнорируются.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64219)

### 10. Что такое side effects в Compose и когда использовать `LaunchedEffect`, `DisposableEffect`, `SideEffect` и `produceState`?

Под side effect (побочным эффектом) понимают всё, что меняет мир за пределами composable; так как тело composable может перезапуститься в любой момент, эффекты идут через effect-API, которые запускаются, перезапускаются и убираются синхронно с композицией.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-are-side-effects-in-compose/)

### 11. Эта кнопка должна показывать снекбар по нажатию, но код не компилируется. Почему и что выбрать: `LaunchedEffect` или `rememberCoroutineScope`?

```kotlin
@Composable
fun SaveButton(snackbarHostState: SnackbarHostState) {
    Button(onClick = {
        LaunchedEffect(Unit) {
            snackbarHostState.showSnackbar("Saved")
        }
    }) {
        Text("Save")
    }
}
```

`LaunchedEffect` сам является composable, а `onClick` остаётся обычной лямбдой, поэтому компилятор выдаёт `@Composable invocations can only happen from the context of a @Composable function`. Работе, которую запускает действие пользователя, нужен `rememberCoroutineScope()` и `scope.launch { }`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64216)

### 12. Родитель передаёт новый `onTimeout`, пока сплэш-экран ждёт, но вызывается старая лямбда. Почему и что исправляет `rememberUpdatedState`?

```kotlin
@Composable
fun SplashScreen(onTimeout: () -> Unit) {
    LaunchedEffect(Unit) {
        delay(3_000)
        onTimeout()
    }
    Logo()
}
```

`LaunchedEffect(Unit)` запускается один раз, и его корутина захватывает `onTimeout` из первой композиции; следующие рекомпозиции передают новую лямбду, но запущенная корутина держит старую.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64217)

### 13. Что такое `snapshotFlow` и когда нужно превращать стейт Compose во `Flow`?

`snapshotFlow { }` превращает чтение стейта Compose в холодный `Flow`: выполняет блок, запоминает, какой стейт был прочитан, и эмитит новый результат, когда один из этих стейтов меняется.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64218)

### 14. Когда `CompositionLocal` служит правильным способом передать значение вниз по дереву, а когда это злоупотребление?

`CompositionLocal` неявно передаёт значение всему, что ниже провайдера; это правильно для окружающего контекста вроде темы или плотности экрана и неправильно для данных, о которых сам экран.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/when-is-a-compositionlocal-the-right-way-to-get-a-value-down-the-tree/)

### 15. Когда вы пишете обычный класс-state holder с фабрикой `rememberXState()` вместо того, чтобы держать стейт во ViewModel?

Обычный state holder нужен для UI-логики, то есть стейта, который важен только UI и может умереть вместе с composable; ViewModel служит для бизнес-логики и данных экрана, которые должны пережить смену конфигурации и обращаются к слою данных.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64203)

### 16. Нажатие на звезду заполняет её, потом она на мгновение пустеет и снова заполняется. Что не так с этим кодом?

```kotlin
@Composable
fun FavouriteRow(item: Item, onToggle: (Long) -> Unit) {
    var fav by remember(item) { mutableStateOf(item.isFavorite) }

    IconToggleButton(
        checked = fav,
        onCheckedChange = {
            fav = it
            onToggle(item.id) // ViewModel sends the request
        },
    ) {
        Icon(if (fav) Icons.Filled.Favorite else Icons.Outlined.FavoriteBorder, "Favourite")
    }
}
```

У строки два источника истины: локальная копия, которая переключается при нажатии, и значение из ViewModel, которое снова применяется со старым `false` до завершения записи, поэтому звезда откатывается, пока не придёт ответ сервера.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64212)

### 17. ViewModel отдаёт `StateFlow<UiState>`, а коллега хочет вместо этого `var uiState by mutableStateOf(...)`. В чём реальная разница?

`StateFlow` оставляет ViewModel свободной от Compose и даёт операторы Flow; `mutableStateOf` проще читать в Compose и он перекомпонует по каждому объекту стейта, но привязывает ViewModel к рантайму Compose.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64209)

### 18. При быстром наборе в `TextField`, значение которого возвращается из ViewModel, символы теряются или меняются местами. Почему и как этого избегает `TextFieldState`?

Цикл `value`/`onValueChange` должен обновляться синхронно; любой асинхронный шаг позволяет полю показать текст старше набранного. `TextFieldState` убирает цикл, отдавая буфер редактирования самому полю.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64204)

### 19. Для формы оформления заказа: что кладут в `rememberSaveable`, что в `SavedStateHandle`, что перезагружают и как протестировать восстановление?

Сохраняйте то, что пользователь ввёл или выбрал: поля только для UI кладите в `rememberSaveable`, то, что нужно ViewModel, кладите в `SavedStateHandle`; всё, что загружено из слоя данных, перезагружается по id.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/#q-64214)

### 20. Как устроена система снапшотов под стейтом Compose и что она гарантирует?

Стейт Compose живёт в снапшотах (изолированных версионированных представлениях всех объектов стейта), которые дают каждому читателю согласованную картину и делают группу записей похожей на транзакцию.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/how-does-the-snapshot-system-under-compose-state-work/)
