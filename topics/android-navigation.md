# Android Navigation interview questions

Navigation Component, Safe Args, type-safe routes, deep links, back stack, predictive back. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-navigation/)** · [All Android topics](../README.md#all-topics)

### 1. In a single-Activity app with a `NavHost`, what happens when the user presses Back, and which back stack pops?

The `NavHost` registers an `OnBackPressedCallback` that is enabled while its back stack holds more than one entry, so Back pops the NavController's stack first; only at the start destination does Back fall through and finish the Activity.

[Full answer →](https://irbisa.com/topic/android-navigation/in-a-single-activity-app-with-a-navhost-what-happens-when-the-user-presses-back/)

### 2. What is the difference between Up and Back?

Back is chronological: it reverses the user's last step and can leave your app. Up is hierarchical: it goes to the logical parent screen and never leaves your app.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68017)

### 3. Why should you pass an id rather than the whole object as a navigation argument?

An argument is a copy frozen into a `Bundle` at navigation time, so a whole object goes stale, eats into the saved-state size limit and cannot come from a deep link. Pass the id and let the screen load current data from the repository.

[Full answer →](https://irbisa.com/topic/android-navigation/why-should-you-pass-an-id-rather-than-the-whole-object-as-a-navigation-argument/)

### 4. Why do you wrap an `AlertDialog` in a `DialogFragment`, and what happens to a plain dialog when the screen rotates?

A plain `AlertDialog` belongs to the Activity's window, so rotation destroys it with the Activity and nothing re-creates it. A `DialogFragment` is owned by the `FragmentManager`, which re-creates and re-shows it after rotation or process death.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68021)

### 5. How do you pass arguments between destinations: Safe Args versus `@Serializable` routes?

For XML graphs the Safe Args Gradle plugin generates `Directions` and `Args` classes from `<argument>` tags; since Navigation 2.8 you can instead declare a `@Serializable` route class, navigate with an instance of it and read it back with `toRoute()`. Both end up in a `Bundle`.

[Full answer →](https://irbisa.com/topic/android-navigation/how-do-you-pass-arguments-between-destinations/)

### 6. What do `popUpTo`, `inclusive` and `launchSingleTop` do, and how do you remove the login flow from the back stack after sign-in?

`popUpTo(X)` pops everything above `X` before navigating, `inclusive = true` pops `X` as well, and `launchSingleTop` reuses the destination if it is already on top. After sign-in, one `navigate(Home)` with `popUpTo<AuthGraph> { inclusive = true }` leaves no way back.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68004)

### 7. What is a nested navigation graph, and how do you scope a ViewModel to it?

A nested graph groups destinations into a flow with its own start destination, and it sits on the back stack as an entry of its own. Using that entry as the `ViewModelStoreOwner` gives every screen of the flow one shared ViewModel, cleared when the flow is popped.

[Full answer →](https://irbisa.com/topic/android-navigation/what-is-a-nested-navigation-graph/)

### 8. How do you return a result from a destination to the previous one?

Write the value into `previousBackStackEntry.savedStateHandle` and pop; the caller observes its own entry's `SavedStateHandle`. This survives rotation and process death, unlike a callback or a shared ViewModel.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68007)

### 9. Find the bug: after the user picks a city, `CityPicker` closes, but the search screen still shows no city.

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

The result is written after `popBackStack()`. The pop is synchronous, so by then `previousBackStackEntry` is the entry below Search (here Home): the city lands in Home's `SavedStateHandle`, and Search never sees it.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68019)

### 10. Users say Back walks through every tab they tapped, and each tab forgets its scroll and depth. What is wrong with this bottom bar?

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

Every tap is a plain `navigate`, so tabs pile up on one back stack and nothing is saved. A tab switch must pop to the start destination with `saveState = true` and navigate with `restoreState = true` and `launchSingleTop = true`.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68006)

### 11. This screen sometimes puts Login on the back stack twice. Why, and where should the login check live?

```kotlin
@Composable
fun ProfileScreen(loggedIn: Boolean, navController: NavController) {
  if (!loggedIn) {
    navController.navigate(Login)
  }
  ProfileContent()
}
```

A composable body can run many times (recomposition, transition frames), so a `navigate()` written there fires repeatedly and stacks Login. Navigation is a side effect: put it in `LaunchedEffect` or a ViewModel event, or better, pick the start destination before the `NavHost` exists.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68010)

### 12. Find the bug: a quick double tap on an order opens its detail twice, so the first Back shows the same order again.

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

Nothing stops a second tap: during the exit transition the list is still on screen and clickable, so a double tap calls `navigate()` twice and pushes `OrderDetail` twice. Wrapping the click in `dropUnlessResumed` ignores every tap after the first navigation.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68020)

### 13. A notification deep link opens order detail, and Back goes to Home (or leaves the app) instead of the order list. How do you fix the back stack?

When a deep link starts a new task, Navigation builds the back stack from the graph hierarchy: the start destination of each parent graph. Put `OrderDetail` in a nested graph whose start destination is `OrderList`, and Back goes to the list.

[Full answer →](https://irbisa.com/topic/android-navigation/a-notification-deep-link-opens-order-detail-and-back-goes-to-home-or-leaves/)

### 14. What is the difference between a deep link and an Android App Link, and how is an App Link verified?

A deep link is any URI your intent filter matches, so the user may get a chooser. An App Link is an `https` link with `android:autoVerify="true"` that the system verifies against your domain's `assetlinks.json` and then opens straight in your app.

[Full answer →](https://irbisa.com/topic/android-navigation/what-is-the-difference-between-a-deep-link-and-an-android-app-link/)

### 15. A `NavBackStackEntry` is a `LifecycleOwner`, a `ViewModelStoreOwner` and a `SavedStateRegistryOwner`. What does that mean for screen-scoped state?

Each destination on the stack gets its own lifecycle, ViewModel store and saved state, all owned by its entry. They survive rotation and being covered by another screen, and are destroyed together when the entry is popped.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68008)

### 16. Single Activity or multiple Activities: which do you choose in 2026, and when does a second Activity make sense?

Single Activity is the default: one `NavHost` owns the whole back stack, so transitions, shared ViewModels and deep links live in one place. A second Activity is worth it only where a task or window boundary is the point.

[Full answer →](https://irbisa.com/topic/android-navigation/single-activity-or-multiple-activities/)

### 17. What is predictive back, and what do you change in an existing app to support it?

Predictive back shows a preview of where Back leads while the user is still swiping, so the system must know before the gesture starts whether your app will handle it. You declare that with enabled callbacks instead of overriding `onBackPressed()`.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68011)

### 18. How do you test navigation in a Compose app?

Keep screens unaware of the `NavController` (they take lambdas like `onOpenOrder: (Long) -> Unit`) and test them by asserting the lambda. Test the graph wiring separately with `TestNavHostController` and assert the back stack.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68016)

### 19. In a multi-module app, how does `:feature:checkout` open a screen from `:feature:profile` without depending on it?

Only `:app` should see every feature: each feature exposes a `NavGraphBuilder` extension and takes outgoing navigation as lambdas, and `:app` wires the lambdas. The other option is a shared `:core:navigation` module that holds only route classes.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68014)

### 20. On a tablet the list and the detail are visible side by side. Why is pushing the detail as its own destination wrong, and what do you use instead?

A linear back stack assumes one visible destination. With two panes, `List -> Detail` claims the user left a list that is still on screen, and Back seems to do nothing. Keep list-detail as one destination and let a pane navigator hold the selection.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68013)

### 21. What is Navigation 3, and what changes compared with `NavController`?

Navigation 3 (stable since late 2025) makes the back stack a snapshot-state list of keys that you own and mutate, and `NavDisplay` renders whatever is in it. Navigating becomes ordinary list operations instead of calls on a `NavController`.

[Full answer →](https://irbisa.com/topic/android-navigation/#q-68015)
