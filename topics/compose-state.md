# Compose State interview questions

remember, mutableStateOf, derivedStateOf, state hoisting, ViewModel + StateFlow. Middle · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/compose-state/)** · [All Android topics](../README.md#all-topics)

### 1. This counter's click handler runs, but the number on screen never changes. What is wrong?

```kotlin
@Composable
fun Counter() {
    var count = 0
    Button(onClick = { count++ }) {
        Text("Clicked $count times")
    }
}
```

`count` is a plain local variable: it is reset to `0` on every recomposition, and writing it tells Compose nothing. The fix needs both halves (`remember` to keep the value and `mutableStateOf` to make the write observable).

[Full answer →](https://irbisa.com/topic/compose-state/#q-64201)

### 2. What is `mutableStateOf`, and how does changing it trigger recomposition?

`mutableStateOf(value)` creates an observable `MutableState<T>`: when a composable reads `.value`, Compose records the read, and when someone writes a new value, every composable that read it is scheduled to recompose.

[Full answer →](https://irbisa.com/topic/compose-state/what-is-mutablestateof-and-how-does-changing-it-trigger-recomposition/)

### 3. What is the difference between `remember` and `rememberSaveable`: what survives recomposition, rotation and process death?

`remember` keeps a value across recompositions only; `rememberSaveable` also writes it into saved instance state, so it survives a configuration change and process death.

[Full answer →](https://irbisa.com/topic/compose-state/what-is-the-difference-between-remember-and-remembersaveable/)

### 4. What is state hoisting, what is the difference between stateful and stateless composables, and where should state live?

State hoisting moves state out of a composable into its caller: the composable becomes stateless, receiving the current `value` and an `onValueChange` callback, while a stateful one owns its state with `remember` inside.

[Full answer →](https://irbisa.com/topic/compose-state/what-is-state-hoisting-what-is-the-difference-between-stateful-and-stateless/)

### 5. A dialog holds `remember { mutableStateOf(initialName) }`, the parent passes a new name, and the field still shows the old one. Why?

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

`remember` runs its lambda only the first time that call site is composed and returns the stored value afterwards, so a parameter that changes later never reaches the state it once seeded.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64207)

### 6. How do you connect a ViewModel's `StateFlow` to Compose: `collectAsStateWithLifecycle` vs `collectAsState` vs `produceState`?

The ViewModel exposes a `StateFlow<UiState>`, and the screen reads it with `collectAsStateWithLifecycle()`, which collects only while the lifecycle is at least `STARTED`.

[Full answer →](https://irbisa.com/topic/compose-state/how-do-you-connect-a-viewmodels-stateflow-to-compose/)

### 7. Why does adding an item to a `MutableList` held in `mutableStateOf` not update the screen, and what do `mutableStateListOf` or a new list change?

Snapshot state tracks the reference it holds, not what happens inside that object: `list.add(x)` keeps the same instance, so no write to the state ever happens and no reader is invalidated.

[Full answer →](https://irbisa.com/topic/compose-state/why-does-adding-an-item-to-a-mutablelist-held-in-mutablestateof-not-update/)

### 8. What is `derivedStateOf` and what problem does it solve?

`derivedStateOf { ... }` creates a state computed from other state that notifies its readers only when the result changes, not on every change of the inputs.

[Full answer →](https://irbisa.com/topic/compose-state/what-is-derivedstateof-and-what-problem-does-it-solve/)

### 9. Find the bug: the search box filters the list correctly, but after the parent updates its data the list stays the same.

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

`remember` without keys builds the `derivedStateOf` once, and its lambda keeps the `products` and `maxPrice` of the first composition. Only `query` is a `State`, so typing re-filters the list, but a new price limit or fresh data from the server is ignored.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64219)

### 10. What are side effects in Compose, and when do you use `LaunchedEffect`, `DisposableEffect`, `SideEffect` and `produceState`?

A side effect is anything that changes the world outside the composable; because a composable body can re-run at any time, effects go through effect APIs that start, restart and clean up in step with the composition.

[Full answer →](https://irbisa.com/topic/compose-state/what-are-side-effects-in-compose/)

### 11. This button should show a snackbar when tapped, but the code does not compile. Why, and should you use `LaunchedEffect` or `rememberCoroutineScope`?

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

`LaunchedEffect` is a composable and `onClick` is a plain lambda, so the compiler reports `@Composable invocations can only happen from the context of a @Composable function`. Work started by a user event needs `rememberCoroutineScope()` and `scope.launch { }`.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64216)

### 12. The parent passes a new `onTimeout` while this splash screen is waiting, yet the old lambda is called. Why, and what does `rememberUpdatedState` fix?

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

`LaunchedEffect(Unit)` starts once and its coroutine captures the `onTimeout` from that first composition; later recompositions pass a new lambda, but the running coroutine still holds the old one.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64217)

### 13. What is `snapshotFlow`, and when do you convert Compose state into a `Flow`?

`snapshotFlow { }` turns reads of Compose state into a cold `Flow`: it runs the block, remembers which state it read, and emits a new result whenever one of those states changes.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64218)

### 14. When is a `CompositionLocal` the right way to get a value down the tree, and when is it an abuse?

A `CompositionLocal` hands a value implicitly to everything below its provider, which is right for ambient context such as theme or density and wrong for the data a screen is about.

[Full answer →](https://irbisa.com/topic/compose-state/when-is-a-compositionlocal-the-right-way-to-get-a-value-down-the-tree/)

### 15. When do you write a plain state holder class with a `rememberXState()` factory instead of putting the state in a ViewModel?

A plain state holder is for UI logic (state that only the UI cares about and that may die with the composable); a ViewModel is for business logic and screen data that must survive configuration changes and reach the data layer.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64203)

### 16. Tapping the star fills it, it empties for a moment, then fills again. What is wrong with this code?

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

The row has two sources of truth: a local copy that flips on tap and the ViewModel value, which is re-applied with the old `false` before the write lands, so the star flips back until the server answer arrives.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64212)

### 17. Your ViewModel exposes `StateFlow<UiState>` and a teammate wants `var uiState by mutableStateOf(...)` instead. What actually differs?

`StateFlow` keeps the ViewModel free of Compose and gives you Flow operators; `mutableStateOf` is simpler to read in Compose and recomposes per state object, but ties the ViewModel to the Compose runtime.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64209)

### 18. Typing fast into a `TextField` whose value comes back from a ViewModel drops or reorders characters. Why, and how does `TextFieldState` avoid it?

The `value`/`onValueChange` loop must update synchronously; any async hop lets the field render text older than what was typed. `TextFieldState` removes the loop by letting the field own the edit buffer.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64204)

### 19. For a checkout form, what goes into `rememberSaveable`, what into `SavedStateHandle`, and what is reloaded? And how do you test the restore?

Save what the user typed or picked: UI-only fields in `rememberSaveable`, what the ViewModel needs in `SavedStateHandle`; everything loaded from the data layer is reloaded by id.

[Full answer →](https://irbisa.com/topic/compose-state/#q-64214)

### 20. How does the snapshot system under Compose state work, and what does it guarantee?

Compose state lives in snapshots (isolated, versioned views of all state objects), which give every reader a consistent picture and make a group of writes behave like a transaction.

[Full answer →](https://irbisa.com/topic/compose-state/how-does-the-snapshot-system-under-compose-state-work/)
