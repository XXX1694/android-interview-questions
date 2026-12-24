# Jetpack Compose Fundamentals interview questions

Composable functions, modifiers, layout, recomposition, Material 3. Junior · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/compose-fundamentals/)** · [All Android topics](../README.md#all-topics)

### 1. What is Jetpack Compose, and how is it different from the View system?

Jetpack Compose is Android's declarative UI toolkit: you write `@Composable` Kotlin functions that describe the UI for the current state, and Compose calls them again when that state changes.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-jetpack-compose/)

### 2. What is a composable function, and why can a `@Composable` function only be called from another composable?

A composable is a Kotlin function marked `@Composable` that emits UI into the composition instead of returning it. The Compose compiler plugin adds a hidden `Composer` parameter to it, and only another composable has a `Composer` to pass on.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-a-composable-function/)

### 3. What is recomposition, when does it happen, and how does Compose decide what to re-run?

Recomposition is Compose calling composable functions again when state they read has changed, so the UI matches the new state. Only the scopes that read the changed state re-run, and children whose arguments did not change are skipped.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-recomposition-when-does-it-happen/)

### 4. What is a `Modifier` in Compose, and why does the order of modifiers matter?

A `Modifier` is an ordered, immutable chain of decorations (size, padding, background, click handling, semantics) applied to a composable. Each modifier wraps everything after it, so changing the order changes the result.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-a-modifier-in-compose/)

### 5. How do `Row`, `Column` and `Box` lay out their children, and how do you control spacing, alignment and weight?

`Column` stacks children vertically, `Row` horizontally, and `Box` places them on top of each other. Arrangement controls spacing along the main axis, alignment controls the cross axis.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/how-do-row-column-and-box-lay-out-their-children/)

### 6. What is the difference between `LazyColumn` and `Column`, and how does `LazyColumn` compare to `RecyclerView`?

`Column` composes and measures every child at once, while `LazyColumn` composes only the items that are visible plus a few ahead. Use `Column` for a short, fixed set of children and `LazyColumn` for any long or unbounded list.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-the-difference-between-lazycolumn-and-column/)

### 7. How do you write a reusable composable that lets the caller decide what goes inside it?

Use a slot: a parameter of type `@Composable () -> Unit` that the component calls wherever the caller's content belongs. The component owns the layout and styling, the caller owns the content; this is how `Scaffold`, `Button` and `TopAppBar` are built.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/#q-64102)

### 8. How does theming work with Material 3 in Compose?

A Material 3 theme is one composable, `MaterialTheme`, that holds a color scheme, typography and shapes; every Material component below it reads them through `MaterialTheme.colorScheme`, `.typography` and `.shapes`.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/how-does-theming-work-with-material-3-in-compose/)

### 9. What is `Scaffold`, which slots does it offer, and why does showing a snackbar need a coroutine?

`Scaffold` lays out a Material 3 screen with named slots (`topBar`, `bottomBar`, `floatingActionButton`, `snackbarHost`) and passes the remaining content area as `PaddingValues`. `SnackbarHostState.showSnackbar` is a suspend function because it returns only after the snackbar is dismissed.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/#q-64108)

### 10. How do you build a login form in Compose: `TextField` state, `KeyboardOptions`, the IME action, and moving focus to the next field?

Each field is an `OutlinedTextField` whose text lives in state you own. `KeyboardOptions` picks the keyboard and its action key, and `KeyboardActions` decides what that key does: move focus to the next field, or submit the form.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/#q-64122)

### 11. How do `@Preview` functions work, and how do you keep a screen previewable?

A `@Preview` is a composable that Android Studio renders without running the app: no Activity, no ViewModel, no DI graph. So a screen previews only if everything it needs comes in as parameters.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/how-do-preview-functions-work/)

### 12. Would you build a new feature in Compose or in XML, and what are Compose's real limitations in production?

For a new feature in 2026 Compose is the default: less code, UI driven by state, and Google ships new UI APIs (Material 3, adaptive layouts) for Compose first. XML still makes sense inside a large View-based module the team will not touch soon.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/would-you-build-a-new-feature-in-compose-or-in-xml/)

### 13. What are the three phases of a Compose frame (composition, layout, drawing), and why can a state change skip composition entirely?

A frame runs up to three phases in order: composition decides what to show, layout measures and places each node, and drawing paints it. Compose records which phase read a state, so a value read only in a layout or draw lambda re-runs that phase and the later ones, never composition.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-are-the-three-phases-of-a-compose-frame-composition-layout-drawing/)

### 14. Each `Box` below differs only in its modifier chain. How big is each one, and how much of it is coloured?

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

A is 100×100 dp all red; B is 50×50 with a 30×30 green centre; C is 70×70 with a 50×50 blue square inset by 10 dp; D takes a 200 dp wide slot with an 80×40 grey box centred in it.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/#q-64118)

### 15. Find the bug: a user expands one message, a new message arrives at the top, and now a different message is shown expanded.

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

`items(messages)` has no `key`, so each row's `remember` state is tied to its position, not to the message. When a message is inserted at the top, every message moves down one slot, but `expanded = true` stays in its slot and opens whichever message is there now.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/#q-64119)

### 16. What is the lifecycle of a composable, and how do you react to the Activity's lifecycle events from Compose?

A composable enters the composition, recomposes zero or more times, and leaves it. This lifecycle is separate from the Activity's: going to the background does not remove anything from the composition, so screen-level events like `ON_START` must be observed explicitly.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-the-lifecycle-of-a-composable/)

### 17. Find the bug: backend logs show this screen still calling the scores API every 10 seconds after users press Home.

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

`LaunchedEffect` is tied to the composition, not to the Activity's lifecycle. Pressing Home only stops the Activity; the composition stays alive, so the `while (true)` loop keeps calling `refresh()` every 10 seconds until the Activity is destroyed or the process dies.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/#q-64120)

### 18. How do you handle edge-to-edge and window insets in Compose, and what changed for apps targeting Android 15 and 16?

Apps targeting Android 15 (API 35) are drawn edge to edge, so content sits under the status and navigation bars until you apply window insets, through `Scaffold`'s `innerPadding` or inset modifiers such as `safeDrawingPadding()`.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/how-do-you-handle-edge-to-edge-and-window-insets-in-compose/)

### 19. How do you adapt a Compose screen to tablets, foldables and resizable windows, and what does Android 16 change for apps that lock orientation?

Branch on the window size class, not on the device: read `currentWindowAdaptiveInfoV2().windowSizeClass` and switch layouts at the 600 dp and 840 dp width breakpoints. With `targetSdk 36`, Android 16 ignores orientation and resizability locks on displays at least 600 dp wide.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/#q-64123)

### 20. How does Navigation Compose work, and how do you pass arguments between screens?

Navigation Compose keeps a back stack of composable destinations inside a `NavHost`, driven by a `NavController`. Since Navigation 2.8 routes are `@Serializable` classes, so arguments are typed properties instead of string templates.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/how-does-navigation-compose-work/)

### 21. How do you show an Android View inside Compose, and a composable inside an existing XML screen?

`AndroidView` hosts a View inside a composable, and `ComposeView` hosts composables inside a View hierarchy. Together they let an app migrate one screen or one component at a time.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/how-do-you-show-an-android-view-inside-compose-and-a-composable-inside/)

### 22. What is the semantics tree in Compose, and how do accessibility services and UI tests use it?

Compose builds a semantics tree next to the UI tree that describes what each element means: text, role, state, available actions. TalkBack and the Compose testing APIs read only that tree, not your layout.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/what-is-the-semantics-tree-in-compose/)

### 23. `Row`, `Column` and `Box` cannot express the layout you need. How do you write your own, and what rule must you respect?

The `Layout` composable gives you the children as measurables plus the incoming constraints; you measure each child, choose your own size and place the children. The rule: each child may be measured only once per layout pass.

[Full answer →](https://irbisa.com/topic/compose-fundamentals/row-column-and-box-cannot-express-the-layout-you-need/)
