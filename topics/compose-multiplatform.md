# Compose Multiplatform interview questions

Compose for iOS/desktop/web, resources, navigation, platform UI bridging. Senior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/compose-multiplatform/)** · [All Android topics](../README.md#all-topics)

### 1. What is Compose Multiplatform and how does it relate to Jetpack Compose?

Compose Multiplatform (CMP) is JetBrains' build of Jetpack Compose for non-Android targets: iOS, desktop on the JVM, and web on Wasm. The composable APIs you already know (`Column`, `Row`, `Modifier`, Material 3) are the same ones.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/what-is-compose-multiplatform-and-how-does-it-relate-to-jetpack-compose/)

### 2. Jetpack Compose is described as an Android UI toolkit, so how can the same source render on iOS at all, and what are the layers?

Because only one layer of Compose is Android-specific. The stack is a Kotlin compiler plugin, a UI-agnostic runtime, and a `ui` layer that is the only part JetBrains had to port.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65013)

### 3. A CMP project has one `App()` composable in common code. What does each platform need in order to put it on screen?

Every target keeps a thin entry point whose only job is to host the shared root composable.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65001)

### 4. Where do images, strings and fonts live in a Compose Multiplatform project, and how do you reference them?

CMP ships its own resource system that generates a typed `Res` object from files in your source sets; it uses neither Android's `R` class nor iOS asset catalogs.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-5002)

### 5. This composable compiled in `androidMain` but fails in `commonMain`. Which Android-only APIs does it use and what replaces each?

```kotlin
@Composable
fun ShareRow(text: String) {
  val context = LocalContext.current
  Row {
    Image(painterResource(R.drawable.ic_share), contentDescription = null)
    Text(stringResource(R.string.share_title))
    Button(onClick = {
      val send = Intent(Intent.ACTION_SEND).putExtra(Intent.EXTRA_TEXT, text).setType("text/plain")
      context.startActivity(Intent.createChooser(send, null))
    }) { Text("Share") }
  }
}
```

Three things are Android-only: the `R` class with the `androidx.compose.ui.res` accessors, `LocalContext`, and `Intent`. Resources move to the multiplatform `Res` class, and the share action becomes a callback each platform supplies.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65015)

### 6. A shared screen needs a real WebView on Android and iOS and a link on desktop. How do you express that without an `if (isIOS)` in common code?

Two mechanisms, and the choice is about how fixed your target list is: `expect`/`actual` on a composable function, or a composable slot the platform entry point fills in.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/a-shared-screen-needs-a-real-webview-on-android-and-ios-and-a-link-on-desktop/)

### 7. How do you embed a real native view (MapKit, AVPlayer, a WebView) inside a Compose Multiplatform screen?

Every CMP target has an interop composable that hosts a real platform view inside the Compose tree, so 'we need MapKit here' is never a reason to hand a whole screen back to the platform.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-5003)

### 8. The user picks another city, `center` changes, and this map never moves. Why, and how do you fix it?

```kotlin
// iosMain
@OptIn(ExperimentalForeignApi::class)
@Composable
fun CityMap(center: LatLng, modifier: Modifier = Modifier) {
  UIKitView(
    factory = {
      MKMapView().apply {
        setCenterCoordinate(CLLocationCoordinate2DMake(center.lat, center.lng), animated = false)
      }
    },
    modifier = modifier
  )
}
```

`factory` runs once, when the native view is created, so it only ever sees the first `center`. Values that change after that belong in `update`, which runs again when the composable recomposes with new data.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65016)

### 9. Which navigation library do you use in Compose Multiplatform, and what changes about back handling and deep links off Android?

Use the multiplatform AndroidX Navigation Compose (`NavHost`, type-safe routes, deep links). Off Android the work is in back handling (iOS edge swipe, browser history), per-platform deep-link wiring and the lack of process-death restore.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-5004)

### 10. Find the bug: this filter screen works on desktop, but on Android it crashes the moment it opens.

```kotlin
// commonMain
data class Filter(val query: String = "", val onlyOpen: Boolean = false)

@Composable
fun OrdersScreen(orders: List<Order>) {
  var filter by rememberSaveable { mutableStateOf(Filter()) }
  Column {
    TextField(filter.query, onValueChange = { filter = filter.copy(query = it) })
    Switch(filter.onlyOpen, onCheckedChange = { filter = filter.copy(onlyOpen = it) })
    OrderList(orders.filter { it.matches(filter) })
  }
}
```

`rememberSaveable` without a `Saver` only accepts values that fit into an Android `Bundle`, and `Filter` is a plain common data class. Android's registry rejects it with `IllegalArgumentException` on first composition; desktop never serialises the value, so it never checks.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65017)

### 11. How do you handle the notch, home indicator and keyboard in shared Compose UI, and what do you branch on instead of the platform?

Compose Multiplatform maps every platform's safe-area and keyboard information onto the same `WindowInsets` API you already use on Android.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65002)

### 12. VoiceOver reads your shared screen as a pile of unlabelled fragments and skips a Canvas-drawn rating entirely. What do you fix?

Describe drawn content and merge what reads as one thing: `semantics { contentDescription = ... }` on the `Canvas`, `semantics(mergeDescendants = true)` on the card. Compose exports only its semantics tree to VoiceOver and TalkBack, so what is missing there does not exist for the reader.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/voiceover-reads-your-shared-screen-as-a-pile-of-unlabelled-fragments-and-skips/)

### 13. How do you set up a fast edit loop for shared Compose UI: previews in `commonMain`, hot reload, and where Xcode still fits?

Preview stateless composables from `commonMain`, iterate on the desktop target with Compose Hot Reload, and open Xcode to verify iOS behaviour rather than to design layouts. Layout code is identical on every target, so edit on the fastest one.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/how-do-you-set-up-a-fast-edit-loop-for-shared-compose-ui/)

### 14. Which Gradle plugins does a Compose Multiplatform module apply, and why can a Kotlin version bump break the build?

A CMP module applies `org.jetbrains.kotlin.multiplatform`, `org.jetbrains.kotlin.plugin.compose` (the Compose compiler) and `org.jetbrains.compose`. A Kotlin bump breaks the build because compiler plugins and klib-producing libraries are built against one specific Kotlin version.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65006)

### 15. What can you realistically ship with Compose Multiplatform on the web, and what still hurts?

Compose for web compiles to WebAssembly and paints the entire page onto a single canvas, which explains both what it is good at and what it is bad at.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65003)

### 16. You have to hand testers a signed .dmg and an .msi of the desktop target. What does the Compose packaging pipeline do, and where does it usually break?

The Gradle plugin drives jlink and jpackage: it builds a trimmed JDK runtime (default modules plus those you list in `modules(...)`), bundles it with your jars, and produces a native installer for the OS you are running on.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65010)

### 17. Compose Multiplatform for iOS has been stable since 2025. What does that cover, and what still differs from a native SwiftUI app?

Stable means a frozen public API, production support and the hard basics in place: VoiceOver, native-feeling text input, UIKit and SwiftUI interop both ways. It does not mean native. CMP draws its own widgets with Skia onto a Metal surface, so the app looks like your design system, not like iOS.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-5005)

### 18. What does adopting Compose Multiplatform actually cost you in tests, binary size and day-to-day tooling?

Shared Compose UI tests really do run on every target, the iOS binary grows by roughly a Skia-sized framework, and the remaining tooling gap is the iOS build loop.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-5006)

### 19. You have a shipping SwiftUI app. How do you introduce one Compose Multiplatform screen without rewriting it?

The unit of adoption is a single screen wrapped in a `ComposeUIViewController` and presented like any other view controller.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65005)

### 20. Shared screen state survives rotation on Android but resets every time SwiftUI shows the Compose screen. Where does that state actually live?

A `ViewModel` lives exactly as long as the `ViewModelStoreOwner` that created it, and on iOS that owner is the `ComposeUIViewController` your Swift code builds: rebuild the controller and you get a new store, `onCleared()` on the old one, and fresh state.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65011)

### 21. The same shared screen scrolls smoothly on Android and stutters on iOS. How do you approach that?

Start by ruling out the ordinary Compose causes, because most of these turn out not to be iOS-specific at all.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65004)

### 22. Memory climbs every time a user opens and closes one Compose screen in your iOS app, and Instruments reports no leaks. What is happening?

A reference cycle across Kotlin and Swift is invisible to both collectors: Kotlin/Native GC cannot see ARC references and ARC cannot see Kotlin ones, so Leaks stays silent while the screen is never freed.

[Full answer →](https://irbisa.com/topic/compose-multiplatform/#q-65014)
