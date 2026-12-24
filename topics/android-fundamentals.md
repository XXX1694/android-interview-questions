# Android Fundamentals interview questions

Activity, Fragment, lifecycle, Intent, Manifest, configuration changes. Junior · 26 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-fundamentals/)** · [All Android topics](../README.md#all-topics)

### 1. What are the four main Android app components, and why is `Application` not one of them?

Activity, Service, BroadcastReceiver and ContentProvider. Each is declared in the manifest and is an entry point the system itself can start into your app; `Application` is not an entry point, only the process-wide object created before any of them.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-are-the-four-main-android-app-components/)

### 2. What are the layers of the Android platform architecture, and where does your app's code actually run?

Android is a stack of layers: the Linux kernel, a hardware abstraction layer (HAL), native libraries and the Android Runtime, the Java API framework, and apps on top. Your app runs in its own Linux process with its own ART instance and talks to the system through Binder.

[Full answer →](https://irbisa.com/topic/android-fundamentals/#q-64323)

### 3. Walk through the Activity lifecycle: why does `setContentView()` go in `onCreate()`, and when is `onDestroy()` called without `onPause()`/`onStop()`?

`onCreate → onStart → onResume` bring an Activity up, `onPause → onStop → onDestroy` take it down. `onCreate` runs once per instance, so one-time setup such as `setContentView()` belongs there. A routing Activity that calls `finish()` in `onCreate` goes straight to `onDestroy`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/walk-through-the-activity-lifecycle/)

### 4. What happens to an Activity on screen rotation, and where do you keep state so it survives: `ViewModel`, `onSaveInstanceState` or `rememberSaveable`?

Rotation is a configuration change: the Activity is destroyed and recreated with the new resources, so its fields are lost. A `ViewModel` survives the recreation, and the saved-state `Bundle` (`onSaveInstanceState`, `SavedStateHandle`, `rememberSaveable`) also survives process death.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-happens-to-an-activity-on-screen-rotation/)

### 5. What kinds of `Context` does Android hand you, and which one must never be held by a long-lived object?

A `Context` is your handle on the system: resources, preferences, starting components. The kinds differ mainly in lifetime, and an Activity context must never be held by anything that outlives the Activity.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-kinds-of-context-does-android-hand-you/)

### 6. Where do you put code that must run before any Activity exists, and what should never be kept there?

In `Application.onCreate()`: it runs once per process, on the main thread, before any Activity, Service or receiver. It must stay small, because it sits on every cold start, and it must not hold app state, because a killed process takes every field with it.

[Full answer →](https://irbisa.com/topic/android-fundamentals/where-do-you-put-code-that-must-run-before-any-activity-exists/)

### 7. What goes into `AndroidManifest.xml`, and how do the manifests of your libraries end up merged into your app?

The manifest tells the system what the app contains before any of its code runs: its components, the intents they accept, the permissions and hardware it needs. At build time Gradle merges your manifest with those of every library and build variant into one file.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-goes-into-androidmanifest-xml/)

### 8. What do `minSdk`, `targetSdk` and `compileSdk` each control, and what actually changes when you raise `targetSdk`?

`compileSdk` decides which APIs you can compile against, `minSdk` the oldest Android version that can install the app, and `targetSdk` which platform behaviour changes the system applies to you. Raising `targetSdk` opts you into every behaviour change up to that level at once.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-do-minsdk-targetsdk-and-compilesdk-each-control/)

### 9. You add `res/values-ru/strings.xml` and `res/drawable-xxhdpi/`. How does Android decide which one a given device gets?

Android compares the qualifiers in each folder name with the current device configuration, discards every folder that contradicts it, and among the rest picks the one that wins in a fixed precedence order. The unqualified folder is the fallback.

[Full answer →](https://irbisa.com/topic/android-fundamentals/you-add-res-values-ru-strings-xml-and-res-drawable-xxhdpi/)

### 10. What is an `Intent`: explicit vs implicit, how does the system resolve an implicit one, and how do you get a result back?

An `Intent` is a message asking the system to start a component. An explicit intent names the exact class; an implicit one names an action and data, and the system finds an app whose `<intent-filter>` matches.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-an-intent/)

### 11. What is a Fragment, how is its lifecycle tied to the host Activity, and why does it have a separate `viewLifecycleOwner`?

A Fragment is a reusable piece of UI with its own lifecycle that lives inside an Activity. Its state can never be ahead of the host's, and its view can be destroyed while the Fragment object lives on, so the view has its own lifecycle: `viewLifecycleOwner`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-a-fragment-how-is-its-lifecycle-tied-to-the-host-activity/)

### 12. This Fragment crashes after rotation with "could not find Fragment constructor". What is wrong, and how should data get into a Fragment?

```kotlin
class ProfileFragment(private val userId: String) : Fragment(R.layout.fragment_profile) {
  private val viewModel: ProfileViewModel by viewModels()

  override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    viewModel.load(userId)
  }
}

supportFragmentManager.commit {
  replace(R.id.container, ProfileFragment("42"))
}
```

The `FragmentManager` recreates fragments itself after a configuration change or process death, and it can only call the empty constructor. Data must travel in the `arguments` Bundle, which the system saves and restores for you.

[Full answer →](https://irbisa.com/topic/android-fundamentals/#q-64307)

### 13. How do runtime permissions work on Android, and what are the normal, dangerous and signature protection levels?

Each permission has a protection level. Normal ones are granted at install from the manifest alone, signature ones only to apps signed with the same certificate as the declaring app, and dangerous ones must also be requested at runtime and can be revoked by the user at any time.

[Full answer →](https://irbisa.com/topic/android-fundamentals/how-do-runtime-permissions-work-on-android/)

### 14. Which events trigger `onPause()` without `onStop()`, and what do a dialog, multi-window and picture-in-picture do to the Activity lifecycle?

`onPause` means the Activity has lost focus but may still be visible; `onStop` comes only once it is fully hidden. A translucent or dialog-themed Activity on top, picture-in-picture and, before Android 10, losing focus in split screen all give `onPause` alone.

[Full answer →](https://irbisa.com/topic/android-fundamentals/which-events-trigger-onpause-without-onstop/)

### 15. Why do you pass objects between screens as `Parcelable` rather than `Serializable`, and why can a big `Bundle` throw `TransactionTooLargeException`?

Extras and saved state are flattened into a `Parcel` and sent through Binder; `Parcelable` is the explicit, fast format, `Serializable` is reflection-based and slower. Binder's buffer is about 1 MB per process, so a big Bundle throws `TransactionTooLargeException`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/why-do-you-pass-objects-between-screens-as-parcelable-rather-than-serializable/)

### 16. What is process death, how do you reproduce it, and which state survives it?

When your app is in the background, the system may kill its process to free memory. When the user returns, Android restores the task and the top Activity from saved state, so only saved-state Bundles and data on disk survive; ViewModels, singletons and static fields start empty.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-process-death-how-do-you-reproduce-it/)

### 17. How do two Fragments exchange data (Fragment Result API, a shared ViewModel or an interface), and when do you pick each?

A one-shot result goes through the Fragment Result API (`setFragmentResult` / `setFragmentResultListener`); shared, ongoing state goes in a ViewModel scoped to their common owner. Holding a reference to another Fragment or casting the Activity to a listener interface is the legacy approach.

[Full answer →](https://irbisa.com/topic/android-fundamentals/how-do-two-fragments-exchange-data-fragment-result-api-a-shared-viewmodel/)

### 18. What is the difference between `add()` and `replace()` in a `FragmentTransaction`, what does `addToBackStack()` do, and when do you need `childFragmentManager`?

`replace()` removes the fragments currently in the container and adds the new one; `add()` puts the new one on top and leaves the old one alive with its view. `addToBackStack()` records the transaction so Back reverses it, and `childFragmentManager` manages fragments nested inside a fragment.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-the-difference-between-add-and-replace-in-a-fragmenttransaction/)

### 19. What do `commit()`, `commitNow()` and `commitAllowingStateLoss()` do, and why does a commit crash with "Can not perform this action after onSaveInstanceState"?

`commit()` schedules the transaction on the main thread, `commitNow()` runs it synchronously, and `commitAllowingStateLoss()` skips the saved-state check. The crash means you committed after the Activity saved its state, so the transaction would be lost if the process died.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-do-commit-commitnow-and-commitallowingstateloss-do/)

### 20. What do the launch modes `standard`, `singleTop`, `singleTask` and `singleInstance` change, and with stack A-B-C-D how do you get back to A?

A launch mode decides whether starting an Activity creates a new instance or reuses an existing one. To go from A-B-C-D back to the existing A, start A with `FLAG_ACTIVITY_CLEAR_TOP | FLAG_ACTIVITY_SINGLE_TOP`: B, C and D are destroyed and A receives `onNewIntent`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-do-the-launch-modes-standard-singletop-singletask-and-singleinstance/)

### 21. What is a `BroadcastReceiver`, how do manifest and runtime receivers differ, and what changed for them in Android 8 and Android 14?

A `BroadcastReceiver` reacts to system-wide or app events; a manifest receiver can start your process, a runtime one exists only while registered. Android 8 stopped delivering most implicit broadcasts to manifest receivers, and Android 14 requires an exported flag in `registerReceiver`.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-a-broadcastreceiver-how-do-manifest-and-runtime-receivers-differ/)

### 22. What is a `ContentProvider`, when do you actually need one, and how does `FileProvider` let another app open your file?

A `ContentProvider` exposes data through `content://` URIs with a query/insert/update/delete interface, and the system enforces permissions on it. You need one to share data with other apps or processes; for your own screens a repository over Room is enough.

[Full answer →](https://irbisa.com/topic/android-fundamentals/what-is-a-contentprovider-when-do-you-actually-need-one/)

### 23. This code crashes when the response arrives. Why, and how do `Looper`, `Handler` and `MessageQueue` get work back onto the main thread?

```kotlin
class ProfileActivity : AppCompatActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_profile)
    val nameView = findViewById<TextView>(R.id.name)

    Thread {
      val user = api.loadUserBlocking()
      nameView.text = user.name
    }.start()
  }
}
```

It touches a view from a background thread, which throws `CalledFromWrongThreadException`: only the thread that created the view hierarchy, the main thread, may change it. The main thread runs a `Looper` that processes a `MessageQueue`, and a `Handler` posts work into that queue from any thread.

[Full answer →](https://irbisa.com/topic/android-fundamentals/#q-64319)

### 24. Find the bug: after leaving the splash screen, the app still opens the main screen two seconds later.

```kotlin
class SplashActivity : AppCompatActivity() {
  private val handler = Handler(Looper.getMainLooper())

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_splash)
    handler.postDelayed({
      startActivity(Intent(this, MainActivity::class.java))
      finish()
    }, 2_000)
  }
}
```

The delayed `Runnable` is never cancelled. The main `Looper` runs it even after the Activity is stopped or finished, so leaving the splash still opens `MainActivity` two seconds later, and after `finish` or a rotation the queued message keeps the destroyed Activity in memory until it fires.

[Full answer →](https://irbisa.com/topic/android-fundamentals/#q-64322)

### 25. How does your Kotlin code actually run on Android: what is DEX, what replaced Dalvik, and how do JIT and AOT work together in ART?

The Kotlin compiler produces JVM bytecode, D8 (or R8 in release builds) converts it into DEX bytecode, and the Android Runtime (ART) executes it. Since Android 7, ART combines an interpreter, a JIT compiler and profile-guided AOT compilation in the background.

[Full answer →](https://irbisa.com/topic/android-fundamentals/how-does-your-kotlin-code-actually-run-on-android/)

### 26. Can one app run in several processes, and how do processes talk to each other through Binder, AIDL and bound services?

Yes: `android:process` on a component runs it in a separate process with its own memory, its own `Application` instance and its own singletons. Processes talk through Binder, the kernel IPC mechanism behind every `Intent`, system-service call and bound service.

[Full answer →](https://irbisa.com/topic/android-fundamentals/can-one-app-run-in-several-processes/)
