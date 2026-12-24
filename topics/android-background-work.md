# Background Work & Services interview questions

WorkManager, foreground services, service types, AlarmManager, Doze, background limits. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-background-work/)** · [All Android topics](../README.md#all-topics)

### 1. What is a `Service`, how do started, bound and foreground services differ, and on which thread does a Service run?

A `Service` is an app component for work without a UI. It runs on the main thread and creates no thread of its own. A started service runs until it is stopped, a bound one lives while clients are bound, and a foreground service is a started one with a visible notification.

[Full answer →](https://irbisa.com/topic/android-background-work/what-is-a-service-how-do-started-bound-and-foreground-services-differ/)

### 2. What is WorkManager, what does it guarantee, and what does it not promise?

WorkManager is the Jetpack API for deferrable work that must finish: it persists each request, runs it again after process death and reboot, and handles constraints and retries. It guarantees that the work eventually runs, never when.

[Full answer →](https://irbisa.com/topic/android-background-work/what-is-workmanager-what-does-it-guarantee/)

### 3. What is the difference between `OneTimeWorkRequest` and `PeriodicWorkRequest`, and why can periodic work not run every five minutes?

`OneTimeWorkRequest` runs once and ends in a final state; `PeriodicWorkRequest` repeats until it is cancelled. The period cannot go below 15 minutes (the floor of the platform job scheduler), and a shorter value is raised to 15 with only a log warning.

[Full answer →](https://irbisa.com/topic/android-background-work/what-is-the-difference-between-onetimeworkrequest-and-periodicworkrequest/)

### 4. How do you pass input to a Worker and get a result back, and why can you not pass a 2 MB image through `Data`?

Input goes in with `setInputData(workDataOf(...))` and the result comes back with `Result.success(workDataOf(...))`. `Data` is stored in WorkManager's database and capped at 10 240 bytes, so a 2 MB image throws `IllegalStateException`; pass a file path, a URI or a row id instead.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67703)

### 5. How do you choose between a coroutine, WorkManager, a foreground service and `AlarmManager` for a background task?

Ask two things: must the work survive the user leaving the app, and must it run at an exact moment or while the user watches? Screen-bound work is a coroutine, deferrable work that must finish is WorkManager, ongoing visible work is a foreground service, and an exact time is `AlarmManager`.

[Full answer →](https://irbisa.com/topic/android-background-work/how-do-you-choose-between-a-coroutine-workmanager-a-foreground-service/)

### 6. This `Service` runs the nightly sync and the Activity binds to it to read progress. What is wrong with it, and what should run the sync?

```kotlin
class SyncService : Service() {
  private var percent = 0
  inner class LocalBinder : Binder() { fun progress() = percent }

  override fun onBind(intent: Intent?): IBinder = LocalBinder()

  override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    repo.syncBlocking { percent = it }
    return START_STICKY
  }
}

// Called when the app has no visible UI and no recent user interaction (e.g. from a sync callback):
context.startService(Intent(context, SyncService::class.java))
```

Almost every line: `syncBlocking` runs on the main thread, `startService()` while the app is in the background throws `IllegalStateException` on Android 8+, and `START_STICKY` is not durability. A nightly sync is periodic WorkManager work.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67712)

### 7. How does WorkManager work under the hood: where is work stored, what actually runs it, and how does it survive a reboot?

Every request is a row in WorkManager's own Room database, and schedulers hand it to the platform `JobScheduler` or run it in-process while the app is alive. On each start and after boot WorkManager reconciles its database with the system, so a restart loses nothing.

[Full answer →](https://irbisa.com/topic/android-background-work/how-does-workmanager-work-under-the-hood/)

### 8. This `Worker` keeps copying files long after WorkManager stopped it. Why, and how do `Worker`, `CoroutineWorker` and `ListenableWorker` handle a stop?

```kotlin
class CopyWorker(ctx: Context, params: WorkerParameters) : Worker(ctx, params) {
  override fun doWork(): Result {
    for (file in files) {
      copy(file)
    }
    return Result.success()
  }
}
```

Stopping is cooperative. WorkManager sets `isStopped` and calls `onStopped()`, but nothing interrupts the pool thread that runs a blocking `doWork()`, so a loop that never checks `isStopped` copies to the end, and the `Result` it returns is then thrown away.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67708)

### 9. Find the bug: the upload Worker always ends as SUCCEEDED, yet some photos never reach the server.

```kotlin
class UploadWorker(ctx: Context, params: WorkerParameters) : Worker(ctx, params) {
  override fun doWork(): Result {
    val paths = inputData.getStringArray("paths") ?: return Result.failure()
    CoroutineScope(Dispatchers.IO).launch {
      for (path in paths) {
        api.upload(File(path))
        File(path).delete()
      }
    }
    return Result.success()
  }
}
```

`doWork()` starts the uploads in a scope of its own and returns `Result.success()` at once, so WorkManager marks the work SUCCEEDED and stops tracking it. The process can then be killed mid-upload, and nothing ever retries the lost files.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67721)

### 10. How do WorkManager constraints work, and what happens to a running Worker when a constraint stops being met?

Constraints are conditions (network type, charging, battery or storage not low) that must hold before the work starts and are watched for the whole run. If one is lost mid-run, WorkManager stops the Worker, returns the work to ENQUEUED and later restarts it from the beginning.

[Full answer →](https://irbisa.com/topic/android-background-work/how-do-workmanager-constraints-work/)

### 11. This code runs in `Application.onCreate`. Why do users get duplicate syncs, and why does the new two-hour interval never take effect?

```kotlin
val wm = WorkManager.getInstance(this)

wm.enqueue(OneTimeWorkRequestBuilder<SyncWorker>().build())

wm.enqueueUniquePeriodicWork(
  "sync",
  ExistingPeriodicWorkPolicy.KEEP,
  PeriodicWorkRequestBuilder<SyncWorker>(2, TimeUnit.HOURS).build(),
)
```

Plain `enqueue()` adds a new independent request on every app start, and `ExistingPeriodicWorkPolicy.KEEP` ignores the new request while the old schedule exists, so the interval from the first install wins forever. Use unique one-time work with `KEEP` and unique periodic work with `UPDATE`.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67705)

### 12. How do retries and backoff work in WorkManager, and how do you stop a Worker from retrying forever?

Returning `Result.retry()` reschedules the work after a backoff delay, and there is no attempt limit: only your code stops the loop. Count attempts with `runAttemptCount` and return `Result.failure()` once the budget is spent or the error is permanent.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67706)

### 13. How do you chain Workers so that three uploads run in parallel and a publish step runs after all of them, and what happens if one upload fails?

`beginWith(listOf(a, b, c)).then(publish).enqueue()`: a list in `beginWith` runs in parallel, `then` waits for all of them, and `publish` starts only when all three succeed. If one returns `Result.failure()`, everything downstream is marked FAILED and `publish` never runs.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67707)

### 14. How do you show progress from a long-running Worker, and when does it need `setForeground` and a foreground service type?

Inside the Worker call `setProgress(workDataOf(...))` and observe `WorkInfo.progress` through a Flow keyed by a unique work name. Work longer than about ten minutes, or that the user should see, calls `setForeground()` to run in a foreground service with a notification.

[Full answer →](https://irbisa.com/topic/android-background-work/how-do-you-show-progress-from-a-long-running-worker/)

### 15. What does `setExpedited` give you, and what does `OutOfQuotaPolicy` decide?

`setExpedited` asks the system to start a one-time request as soon as possible, paid from a limited per-app quota. `OutOfQuotaPolicy` decides what happens when that quota is empty: run it as ordinary work or drop it.

[Full answer →](https://irbisa.com/topic/android-background-work/what-does-setexpedited-give-you/)

### 16. What changed for foreground services in Android 12, 14 and 15, and what does a foreground service type require?

Android 12 stopped apps from starting a foreground service from the background, apart from exempt cases. Android 14 made a declared type mandatory, with a matching permission and the same type in `startForeground`. Android 15 added daily time limits for `dataSync` and `mediaProcessing`.

[Full answer →](https://irbisa.com/topic/android-background-work/what-changed-for-foreground-services-in-android-12-14-and-15/)

### 17. What are Doze mode and App Standby buckets, and which background limits has Android added since 8.0?

Doze defers jobs, alarms and network access on an idle, unplugged device into short maintenance windows; App Standby buckets ration jobs and alarms per app by how recently the user used it.

[Full answer →](https://irbisa.com/topic/android-background-work/what-are-doze-mode-and-app-standby-buckets/)

### 18. Find the bug: run tracking works on office Wi-Fi, but on a weak mobile network the app crashes a few seconds after the user taps Start.

```kotlin
// Started from the Run screen: ContextCompat.startForegroundService(context, intent)
class RunTrackingService : Service() {
  private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
  override fun onBind(intent: Intent?): IBinder? = null
  override fun onDestroy() = scope.cancel()
  override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    scope.launch {
      val route = routeRepo.loadActiveRoute() // HTTP call
      ServiceCompat.startForeground(this@RunTrackingService, NOTIFICATION_ID,
        buildNotification(route.name), ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION)
      tracker.track(route)
    }
    return START_NOT_STICKY
  }
}
```

`startForeground()` is called only after a network request, but a service launched with `startForegroundService()` must promote itself within about five seconds. On a slow network the deadline passes first and the system crashes the app with `ForegroundServiceDidNotStartInTimeException`.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67722)

### 19. How do you build an alarm clock that still rings at 6:00 after the phone spent the night in Doze and rebooted at 3:00?

Schedule an exact alarm with `setAlarmClock`, hold the exact-alarm permission, and rebuild every alarm from your own database in a boot receiver: `AlarmManager` forgets all alarms on reboot and app update.

[Full answer →](https://irbisa.com/topic/android-background-work/how-do-you-build-an-alarm-clock-that-still-rings-at-6-00-after-the-phone-spent/)

### 20. Your nightly sync runs reliably on a Pixel but never on many Xiaomi and Samsung phones. Why, and what can you honestly do about it?

On top of Doze and App Standby, many vendors ship their own battery managers that freeze or kill apps outside an allowlist (jobs and alarms included), and no API or `targetSdk` opts you out. You design the feature so it does not depend on background runs.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67714)

### 21. The client must pull new data as soon as the server changes it. How do you drive that with FCM without wasting the app's quota or battery?

Treat the push as a wake-up signal, not as the work: `onMessageReceived` enqueues a unique WorkManager job and returns, and only messages that really cannot wait are sent with high priority.

[Full answer →](https://irbisa.com/topic/android-background-work/the-client-must-pull-new-data-as-soon-as-the-server-changes-it/)

### 22. One user says the sync worker never runs and you cannot reproduce it. How do you find out what the scheduler actually did with the job?

Ask the scheduler directly: `adb shell dumpsys jobscheduler` shows which constraints are unmet and when the job may run, and WorkManager's diagnostics broadcast logs its own view of the work. Then reproduce Doze and standby on purpose, and add telemetry that answers the question without the device.

[Full answer →](https://irbisa.com/topic/android-background-work/#q-67716)
