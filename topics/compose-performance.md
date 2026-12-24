# Compose Performance & Stability interview questions

Stability, skipping, deferred reads, phases, Lazy keys, Modifier.Node, compiler metrics. Senior · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/compose-performance/)** · [All Android topics](../README.md#all-topics)

### 1. Before you open a profiler, what do you do by default to keep a Compose screen fast?

Keep composition cheap and rare: give lazy lists a `key` and a `contentType`, cache expensive work with `remember`, read fast-changing state as late and as low in the tree as possible, and judge the result only on a release build.

[Full answer →](https://irbisa.com/topic/compose-performance/before-you-open-a-profiler-what-do-you-do-by-default-to-keep-a-compose-screen/)

### 2. Why does a Compose list stutter in a debug build and scroll smoothly in release, and what build do you profile instead?

A debug build runs the Compose runtime without R8 and with most ART optimizations switched off, so it can be several times slower than what users get; jank measured there may not exist in release at all.

[Full answer →](https://irbisa.com/topic/compose-performance/why-does-a-compose-list-stutter-in-a-debug-build-and-scroll-smoothly-in-release/)

### 3. What is wrong with this composable, and why does the screen keep the CPU busy while nothing on it changes?

```kotlin
@Composable
fun Feed(posts: List<Post>) {
  var renders by remember { mutableIntStateOf(0) }
  Text("Rendered $renders times")
  LazyColumn {
    items(posts, key = { it.id }) { PostRow(it) }
  }
  renders++
}
```

`renders++` is a backwards write: it changes state that was already read earlier in the same composition. The write invalidates the scope, the next frame recomposes it, which increments again, so `Feed` recomposes on every frame forever.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67920)

### 4. Find the bug: while the network banner slides in, the Layout Inspector shows `ChatScreen` recomposing on every frame of the animation.

```kotlin
@Composable
fun ChatScreen(messages: List<Message>, showBanner: Boolean) {
  val bannerOffset by animateDpAsState(
    targetValue = if (showBanner) 0.dp else (-64).dp,
    label = "banner",
  )
  Box(Modifier.fillMaxSize()) {
    MessageList(messages)
    NetworkBanner(Modifier.offset(y = bannerOffset).height(64.dp))
  }
}
```

`bannerOffset` is read in the body of `ChatScreen` (the content of `Box` is inline), so every animation frame invalidates the whole screen's composition. The lambda overload `offset { }` moves the read into the layout phase: frames only re-place the banner, with no recomposition.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67922)

### 5. Find the bug: the contact list never changes when the user types into the search field.

```kotlin
@Composable
fun ContactList(contacts: List<Contact>, query: String) {
  // filtering is expensive, so cache it
  val visible by remember {
    derivedStateOf {
      contacts.filter { it.name.contains(query, ignoreCase = true) }
    }
  }
  LazyColumn {
    items(visible, key = { it.id }) { ContactRow(it) }
  }
}
```

`remember` without keys runs its block once, and `derivedStateOf` re-evaluates only when snapshot state read inside it changes. `contacts` and `query` are plain parameters captured on the first composition, so the list stays filtered by the first query forever.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67923)

### 6. What do `key` and `contentType` each control in a `LazyColumn`, and what goes wrong on a fast fling when `contentType` is missing?

`key` controls identity; `contentType` controls reuse. Without it every row is a candidate for every recycled slot, so a slot that held a text row gets handed to a photo row and the runtime throws the whole subtree away instead of updating it.

[Full answer →](https://irbisa.com/topic/compose-performance/what-do-key-and-contenttype-each-control-in-a-lazycolumn/)

### 7. The Layout Inspector shows 300 recompositions on a header whose content never changes. How do you read that number and trace it back to a state read?

A recomposition count is how many times that restart scope actually re-ran, and 300 on a static header means something invalidated it 300 times; the Skips column beside it tells you whether the runtime managed to bail out or not.

[Full answer →](https://irbisa.com/topic/compose-performance/the-layout-inspector-shows-300-recompositions-on-a-header-whose-content-never/)

### 8. Your feed screen recomposes far more than it should. How do you get the Compose compiler itself to tell you which parameter is to blame?

Switch on the compiler's reports and metrics in the `composeCompiler` block, build the variant you ship, and read `<module>-composables.txt`, which prints every composable with a `restartable`/`skippable` header and each parameter marked `stable` or `unstable`.

[Full answer →](https://irbisa.com/topic/compose-performance/your-feed-screen-recomposes-far-more-than-it-should/)

### 9. What makes a type stable in Compose, and what do `@Stable` and `@Immutable` actually promise?

A type is stable when Compose can trust `equals` to say whether it changed and any change to a public property is reported through snapshot state; `@Immutable` promises nothing ever changes, `@Stable` promises changes go through snapshot state.

[Full answer →](https://irbisa.com/topic/compose-performance/what-makes-a-type-stable-in-compose/)

### 10. Strong skipping has been the default since the Compose compiler shipped with Kotlin 2.0.20. What did it change, and what does it still not fix?

Strong skipping makes every restartable composable skippable by comparing unstable parameters with instance identity instead of refusing to skip at all, and it memoizes lambdas for you.

[Full answer →](https://irbisa.com/topic/compose-performance/strong-skipping-has-been-the-default-since-the-compose-compiler-shipped/)

### 11. `progress` changes every frame. Why does `Controls` recompose every frame too, and how do you fix it without the callback going stale?

```kotlin
@Composable
fun Player(progress: Float, onSeek: (Float) -> Unit) {
  Text("At ${progress.toInt()} s")
  Controls(onSkip = { onSeek(progress + 10f) })
}
```

Strong skipping memoizes the lambda, but keyed on what it captures: `progress` is new every frame, so the lambda is a new instance every frame and `Controls` sees a changed parameter. Capture a `State` holder instead of the value and read the value when the lambda runs.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67909)

### 12. What does the Compose compiler plugin do to a `@Composable` function, and what are `$composer`, `$changed`, groups and the slot table?

It rewrites every composable into ordinary code that takes a hidden `$composer` and a `$changed` bitmask, wraps the body in groups recorded in the slot table, and adds the skip and restart logic; that is what lets Compose remember values by position and re-run only part of the tree.

[Full answer →](https://irbisa.com/topic/compose-performance/what-does-the-compose-compiler-plugin-do-to-a-composable-function/)

### 13. When `wide` flips (a foldable unfolds, the window resizes) a `Column` becomes a `Row` and the player restarts. How do you move a subtree to a new parent, keeping state?

State in Compose is identified by position in the composition, so calling the same composable from a different call site creates a different group: the old one is disposed and a new one built from scratch. `movableContentOf` is the API that relocates a group instead.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67910)

### 14. Your custom `Modifier.pulsingBorder()` is built with `composed { }`. What does that cost, and what changes if you rewrite it as a `Modifier.Node`?

A `composed { }` modifier is a composable that runs once per usage site on every composition, and because two `composed` instances never compare equal it also defeats the equality check the modifier chain would otherwise use to skip work.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67911)

### 15. Someone put a `BoxWithConstraints` inside every `LazyColumn` item and the scroll got worse. What does subcomposition actually cost, and what should they have used?

`BoxWithConstraints` is a `SubcomposeLayout`: it moves the composition of its children into the measure pass, so each row now composes during layout, every time it is measured, instead of once during composition.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67912)

### 16. The compiler report says your feed row is unskippable because of a model class from a third-party SDK. What are your options, and what does each one cost you?

Three real options: declare the class stable in a stability configuration file, map it into a type you own, or apply the Compose compiler to the module that produces it; mapping into a type you own is the only one that needs neither an unchecked promise nor control of the SDK module.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67913)

### 17. A freshly installed build janks through the first scroll of a Compose list and is smooth on every scroll after. What is the runtime doing, and what actually fixes it?

The first pass is cold: ART interprets code that was never compiled, classes load on the frame thread, and the slot table, layout nodes and caches are built from scratch. A Baseline Profile fixes the code part; the rest needs fewer distinct item layouts.

[Full answer →](https://irbisa.com/topic/compose-performance/a-freshly-installed-build-janks-through-the-first-scroll-of-a-compose-list/)

### 18. Recomposition counts look clean but frames are still late and the time is sitting on RenderThread. Where does a Compose UI usually burn GPU time?

Look for offscreen buffers and fill rate: an alpha or a blur that forces the renderer to allocate a layer, shadows and non-rectangular clips, and stacked opaque backgrounds painting the same pixels several times over.

[Full answer →](https://irbisa.com/topic/compose-performance/#q-67916)

### 19. How do you stop a Compose performance regression from merging, and what makes a scroll number stable enough to fail a pull request on?

Use two gates with different characters: a compiler-metrics diff that is fully deterministic and runs in seconds on every PR, and a Macrobenchmark scroll on one fixed device that only means anything once you control the noise.

[Full answer →](https://irbisa.com/topic/compose-performance/how-do-you-stop-a-compose-performance-regression-from-merging/)
