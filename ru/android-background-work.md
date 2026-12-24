# Фоновая работа и сервисы: вопросы на собеседовании

WorkManager, foreground-сервисы, типы сервисов, AlarmManager, Doze, ограничения фона. Middle · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-background-work/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое `Service`, чем отличаются started-, bound- и foreground-сервисы и в каком потоке работает Service?

`Service` представляет собой компонент приложения для работы без UI. Он работает в главном потоке и сам никаких потоков не создаёт. Started-сервис живёт, пока его не остановят, bound-сервис живёт, пока к нему привязаны клиенты, а foreground-сервис работает как started-сервис с видимым уведомлением.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/what-is-a-service-how-do-started-bound-and-foreground-services-differ/)

### 2. Что такое WorkManager, что он гарантирует и чего не обещает?

WorkManager является Jetpack API для отложенной работы, которая обязана завершиться: он сохраняет каждый запрос, перезапускает его после смерти процесса и перезагрузки, следит за ограничениями и повторами. Он гарантирует, что работа когда-нибудь выполнится, но никогда не гарантирует, когда именно.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/what-is-workmanager-what-does-it-guarantee/)

### 3. Чем `OneTimeWorkRequest` отличается от `PeriodicWorkRequest` и почему периодическую работу нельзя запускать каждые пять минут?

`OneTimeWorkRequest` выполняется один раз и приходит в финальное состояние; `PeriodicWorkRequest` повторяется, пока его не отменят. Период не может быть меньше 15 минут (это нижняя граница системного планировщика задач), и меньшее значение поднимается до 15 с одним лишь предупреждением в логе.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/what-is-the-difference-between-onetimeworkrequest-and-periodicworkrequest/)

### 4. Как передать входные данные в Worker и получить результат обратно и почему нельзя передать картинку на 2 МБ через `Data`?

Вход передаётся через `setInputData(workDataOf(...))`, а результат возвращается через `Result.success(workDataOf(...))`. `Data` хранится в базе WorkManager и ограничена 10 240 байтами, поэтому картинка на 2 МБ даёт `IllegalStateException`; вместо неё передают путь к файлу, URI или id строки.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67703)

### 5. Как выбрать между корутиной, WorkManager, foreground-сервисом и `AlarmManager` для фоновой задачи?

Задайте два вопроса: должна ли работа пережить уход из приложения и нужен ли ей точный момент или присутствие пользователя? Работу, привязанную к экрану, запускайте в корутине; отложенную, но обязательную ставьте в WorkManager; длительную и видимую выносите в foreground-сервис; для точного времени берите `AlarmManager`.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/how-do-you-choose-between-a-coroutine-workmanager-a-foreground-service/)

### 6. Этот `Service` выполняет ночную синхронизацию, а Activity привязывается к нему, чтобы читать прогресс. Что здесь не так и что должно выполнять синхронизацию?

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

Почти каждая строка: `syncBlocking` выполняется в главном потоке, `startService()` из фона на Android 8+ бросает `IllegalStateException`, а `START_STICKY` не гарантирует надёжности. Ночную синхронизацию делают периодической работой WorkManager.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67712)

### 7. Как WorkManager устроен внутри: где хранится работа, что её реально запускает и как она переживает перезагрузку?

Каждый запрос хранится строкой в собственной Room-базе WorkManager, а планировщики передают его системному `JobScheduler` или запускают прямо в процессе, пока приложение живо. При каждом старте и после загрузки устройства WorkManager сверяет свою базу с системой, поэтому перезапуск ничего не теряет.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/how-does-workmanager-work-under-the-hood/)

### 8. Этот `Worker` копирует файлы после остановки WorkManager. Почему, и как `Worker`, `CoroutineWorker` и `ListenableWorker` реагируют на остановку?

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

Остановка кооперативная. WorkManager выставляет `isStopped` и вызывает `onStopped()`, но поток из пула, в котором выполняется блокирующий `doWork()`, никто не прерывает, поэтому цикл, который не проверяет `isStopped`, копирует до конца, а возвращённый им `Result` потом просто отбрасывается.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67708)

### 9. Найдите баг: Worker загрузки всегда завершается как SUCCEEDED, но часть фотографий так и не доходит до сервера.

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

`doWork()` запускает загрузки в собственном scope и сразу возвращает `Result.success()`, поэтому WorkManager помечает работу как SUCCEEDED и перестаёт за ней следить. После этого процесс могут убить посреди загрузки, и потерянные файлы уже никто не отправит повторно.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67721)

### 10. Как работают ограничения (constraints) в WorkManager и что происходит с запущенным Worker, когда ограничение перестаёт выполняться?

Под ограничениями понимают условия вроде типа сети, зарядки, «батарея или память не на исходе», которые должны выполняться до старта и отслеживаются всё время выполнения. Если одно пропадает посреди работы, WorkManager останавливает Worker, возвращает работу в ENQUEUED и позже перезапускает её с начала.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/how-do-workmanager-constraints-work/)

### 11. Этот код выполняется в `Application.onCreate`. Почему у пользователей дублируются синхронизации и почему новый двухчасовой интервал так и не вступает в силу?

```kotlin
val wm = WorkManager.getInstance(this)

wm.enqueue(OneTimeWorkRequestBuilder<SyncWorker>().build())

wm.enqueueUniquePeriodicWork(
  "sync",
  ExistingPeriodicWorkPolicy.KEEP,
  PeriodicWorkRequestBuilder<SyncWorker>(2, TimeUnit.HOURS).build(),
)
```

Обычный `enqueue()` добавляет новый запрос при каждом старте, а `ExistingPeriodicWorkPolicy.KEEP` игнорирует новый запрос, пока старое расписание существует, поэтому побеждает интервал с первой установки. Нужны уникальная one-time работа с `KEEP` и уникальная периодическая с `UPDATE`.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67705)

### 12. Как работают повторы и backoff в WorkManager и как не дать Worker повторяться бесконечно?

`Result.retry()` откладывает работу на backoff-задержку, и лимита попыток нет: остановить цикл может только ваш код. Считайте попытки через `runAttemptCount` и возвращайте `Result.failure()`, когда бюджет исчерпан или ошибка постоянная.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67706)

### 13. Как связать Worker-ы в цепочку, чтобы три загрузки шли параллельно, а публикация запускалась после всех, и что будет, если одна загрузка упадёт?

`beginWith(listOf(a, b, c)).then(publish).enqueue()`: список в `beginWith` выполняется параллельно, `then` ждёт их всех, и `publish` стартует, только когда все три успешны. Если одна вернёт `Result.failure()`, всё ниже по цепочке помечается FAILED и `publish` не запустится вовсе.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67707)

### 14. Как показывать прогресс длительного Worker и когда ему нужны `setForeground` и тип foreground-сервиса?

Внутри Worker вызывайте `setProgress(workDataOf(...))`, а `WorkInfo.progress` наблюдайте через Flow по уникальному имени работы. Работа дольше десяти минут или видимая пользователю вызывает `setForeground()`, и WorkManager выполняет её в foreground-сервисе с уведомлением.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/how-do-you-show-progress-from-a-long-running-worker/)

### 15. Что даёт `setExpedited` и что решает `OutOfQuotaPolicy`?

`setExpedited` просит систему запустить one-time запрос как можно скорее за счёт ограниченной квоты приложения. `OutOfQuotaPolicy` решает, что делать, когда квота кончилась: выполнить запрос как обычную работу или выбросить.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/what-does-setexpedited-give-you/)

### 16. Что изменилось для foreground-сервисов в Android 12, 14 и 15 и чего требует тип foreground-сервиса?

Android 12 запретил запускать foreground-сервис из фона, кроме исключений. Android 14 сделал обязательным объявленный тип с подходящим разрешением и тем же типом в `startForeground`. Android 15 добавил суточные лимиты времени для `dataSync` и `mediaProcessing`.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/what-changed-for-foreground-services-in-android-12-14-and-15/)

### 17. Что такое Doze mode и App Standby buckets и какие ограничения фоновой работы Android добавил начиная с 8.0?

Doze откладывает задачи, будильники и доступ к сети на простаивающем устройстве без зарядки до коротких окон обслуживания; App Standby buckets распределяют запуски задач и будильников между приложениями по тому, как давно пользователь ими пользовался.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/what-are-doze-mode-and-app-standby-buckets/)

### 18. Найдите баг: трекинг пробежки работает в офисном Wi-Fi, но на слабой мобильной сети приложение падает через несколько секунд после нажатия «Старт».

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

`startForeground()` вызывается только после сетевого запроса, а сервис, запущенный через `startForegroundService()`, обязан перейти в foreground примерно за пять секунд. На медленной сети дедлайн истекает раньше, и система роняет приложение с `ForegroundServiceDidNotStartInTimeException`.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67722)

### 19. Как сделать будильник, который зазвонит в 6:00, даже если телефон всю ночь был в Doze, а в 3:00 перезагрузился?

Поставить точный будильник через `setAlarmClock`, получить разрешение на точные будильники и в boot-ресивере заново построить все будильники из своей базы: `AlarmManager` забывает их при перезагрузке и обновлении приложения.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/how-do-you-build-an-alarm-clock-that-still-rings-at-6-00-after-the-phone-spent/)

### 20. Ночная синхронизация стабильно работает на Pixel, но не запускается на многих телефонах Xiaomi и Samsung. Почему и что с этим реально можно сделать?

Поверх Doze и App Standby многие производители ставят свои батарейные менеджеры, которые замораживают или убивают приложения вне белого списка (вместе с задачами и будильниками), и никакой API или `targetSdk` от этого не избавляет. Фичу проектируют так, чтобы она не зависела от фоновых запусков.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67714)

### 21. Клиент должен подтягивать новые данные сразу, как только они изменились на сервере. Как управлять этим через FCM, не тратя впустую квоту и батарею приложения?

Push служит сигналом «проснись», а не самой работой: `onMessageReceived` ставит уникальную задачу WorkManager и возвращает управление, а с высоким приоритетом отправляются только сообщения, которые действительно не могут ждать.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/the-client-must-pull-new-data-as-soon-as-the-server-changes-it/)

### 22. Один пользователь говорит, что воркер синхронизации никогда не запускается, а у вас не воспроизводится. Как узнать, что планировщик на самом деле сделал с задачей?

Спросить планировщик напрямую: `adb shell dumpsys jobscheduler` показывает, какие ограничения не выполнены и когда задача может запуститься, а диагностический broadcast WorkManager логирует его взгляд на работу. Затем воспроизвести Doze и standby и добавить телеметрию без устройства.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/#q-67716)
