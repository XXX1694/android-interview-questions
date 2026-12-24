# Основы Android: вопросы на собеседовании

Activity, Fragment, жизненный цикл, Intent, Manifest, configuration changes. Junior · 26 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-fundamentals/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Какие четыре основных компонента есть у Android-приложения и почему `Application` к ним не относится?

Activity, Service, BroadcastReceiver и ContentProvider. Каждый объявляется в манифесте и служит точкой входа, через которую система сама может запустить ваше приложение; `Application` не точка входа, а объект на весь процесс, который создаётся раньше любого из них.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-are-the-four-main-android-app-components/)

### 2. Из каких слоёв состоит архитектура платформы Android и где на самом деле выполняется код вашего приложения?

Android устроен как стек слоёв: ядро Linux, уровень аппаратных абстракций (HAL), нативные библиотеки и Android Runtime, Java API framework и сверху приложения. Ваше приложение работает в собственном Linux-процессе со своим экземпляром ART и общается с системой через Binder.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/#q-64323)

### 3. Расскажите о жизненном цикле Activity: почему `setContentView()` вызывают в `onCreate()` и когда `onDestroy()` приходит без `onPause()`/`onStop()`?

`onCreate → onStart → onResume` выводят Activity на экран, `onPause → onStop → onDestroy` убирают её. `onCreate` выполняется один раз на экземпляр, поэтому разовую настройку вроде `setContentView()` делают там. Activity-маршрутизатор, вызвавшая `finish()` в `onCreate`, сразу попадает в `onDestroy`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/walk-through-the-activity-lifecycle/)

### 4. Что происходит с Activity при повороте экрана и где хранить состояние, чтобы оно пережило поворот: `ViewModel`, `onSaveInstanceState` или `rememberSaveable`?

Поворот означает смену конфигурации: Activity уничтожается и создаётся заново с новыми ресурсами, поэтому её поля теряются. `ViewModel` переживает пересоздание, а saved-state `Bundle` (`onSaveInstanceState`, `SavedStateHandle`, `rememberSaveable`) переживает ещё и смерть процесса.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-happens-to-an-activity-on-screen-rotation/)

### 5. Какие виды `Context` даёт Android и какой из них нельзя держать в долгоживущем объекте?

`Context` даёт вам доступ к системе: ресурсы, настройки, запуск компонентов. Виды различаются прежде всего временем жизни, и контекст Activity нельзя держать ни в чём, что живёт дольше самой Activity.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-kinds-of-context-does-android-hand-you/)

### 6. Куда поместить код, который должен выполниться до появления любой Activity, и что там нельзя хранить?

В `Application.onCreate()`: он выполняется один раз на процесс, на главном потоке, раньше любой Activity, Service или ресивера. Он должен оставаться маленьким, потому что стоит на пути каждого холодного старта, и не должен хранить состояние приложения, потому что убитый процесс уносит с собой все поля.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/where-do-you-put-code-that-must-run-before-any-activity-exists/)

### 7. Что входит в `AndroidManifest.xml` и как манифесты ваших библиотек попадают в итоговый манифест приложения?

Манифест сообщает системе, что содержит приложение, ещё до запуска его кода: компоненты, интенты, которые они принимают, нужные разрешения и железо. При сборке Gradle сливает ваш манифест с манифестами всех библиотек и вариантов сборки в один файл.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-goes-into-androidmanifest-xml/)

### 8. За что отвечают `minSdk`, `targetSdk` и `compileSdk` и что на самом деле меняется, когда вы поднимаете `targetSdk`?

`compileSdk` определяет, с какими API можно компилироваться, `minSdk` задаёт самую старую версию Android, на которую ставится приложение, а `targetSdk` определяет, какие изменения поведения платформы система к вам применяет. Подняв `targetSdk`, вы разом получаете все изменения поведения до этого уровня.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-do-minsdk-targetsdk-and-compilesdk-each-control/)

### 9. Вы добавили `res/values-ru/strings.xml` и `res/drawable-xxhdpi/`. Как Android решает, что из этого получит конкретное устройство?

Android сравнивает квалификаторы в имени каждой папки с текущей конфигурацией устройства, отбрасывает все папки, которые ей противоречат, и среди оставшихся выбирает победителя по фиксированному порядку приоритета. Папка без квалификаторов служит запасным вариантом.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/you-add-res-values-ru-strings-xml-and-res-drawable-xxhdpi/)

### 10. Что такое `Intent`: явный и неявный, как система находит обработчик неявного и как получить результат обратно?

`Intent` представляет собой сообщение с просьбой к системе запустить компонент. Явный интент называет конкретный класс; неявный называет действие и данные, и система ищет приложение, чей `<intent-filter>` им соответствует.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-an-intent/)

### 11. Что такое Fragment, как его жизненный цикл связан с Activity-хостом и зачем ему отдельный `viewLifecycleOwner`?

Fragment представляет собой переиспользуемый кусок UI со своим жизненным циклом, живущий внутри Activity. Его состояние никогда не опережает состояние хоста, а его вью может быть уничтожена, пока сам объект Fragment жив, поэтому у вью свой жизненный цикл: `viewLifecycleOwner`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-a-fragment-how-is-its-lifecycle-tied-to-the-host-activity/)

### 12. Этот Fragment после поворота падает с «could not find Fragment constructor». Что не так и как правильно передавать данные во Fragment?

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

`FragmentManager` сам пересоздаёт фрагменты после смены конфигурации или смерти процесса и умеет вызывать только пустой конструктор. Данные должны ехать в Bundle `arguments`, который система сохраняет и восстанавливает за вас.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/#q-64307)

### 13. Как работают runtime-разрешения в Android и что такое уровни защиты normal, dangerous и signature?

У каждого разрешения есть уровень защиты. Normal выдаются при установке по одной записи в манифесте, signature выдаются только приложениям, подписанным тем же сертификатом, что и объявившее разрешение, а dangerous нужно ещё и запросить в рантайме, и пользователь может отозвать их в любой момент.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/how-do-runtime-permissions-work-on-android/)

### 14. Какие события вызывают `onPause()` без `onStop()` и что диалог, multi-window и picture-in-picture делают с жизненным циклом Activity?

`onPause` означает, что Activity потеряла фокус, но может оставаться видимой; `onStop` приходит, только когда она полностью скрыта. Полупрозрачная или диалоговая Activity сверху, picture-in-picture и, до Android 10, потеря фокуса в split screen дают только `onPause`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/which-events-trigger-onpause-without-onstop/)

### 15. Почему объекты между экранами передают как `Parcelable`, а не `Serializable`, и почему большой `Bundle` может упасть с `TransactionTooLargeException`?

Extras и сохранённое состояние сплющиваются в `Parcel` и уходят через Binder; `Parcelable` даёт явный и быстрый формат, `Serializable` опирается на рефлексию и медленнее. Буфер Binder занимает около 1 МБ на процесс, поэтому большой Bundle падает с `TransactionTooLargeException`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/why-do-you-pass-objects-between-screens-as-parcelable-rather-than-serializable/)

### 16. Что такое смерть процесса, как её воспроизвести и какое состояние её переживает?

Когда приложение в фоне, система может убить его процесс, чтобы освободить память. Когда пользователь возвращается, Android восстанавливает задачу и верхнюю Activity из сохранённого состояния, поэтому выживают только saved-state Bundle и данные на диске; ViewModel, синглтоны и статические поля начинают с нуля.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-process-death-how-do-you-reproduce-it/)

### 17. Как два Fragment обмениваются данными (Fragment Result API, общая ViewModel или интерфейс) и когда что выбирать?

Разовый результат передают через Fragment Result API (`setFragmentResult` / `setFragmentResultListener`); общее, постоянно меняющееся состояние передают через ViewModel, привязанную к их общему владельцу. Держать ссылку на другой фрагмент или приводить Activity к интерфейсу-слушателю считается устаревшим подходом.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/how-do-two-fragments-exchange-data-fragment-result-api-a-shared-viewmodel/)

### 18. Чем отличаются `add()` и `replace()` в `FragmentTransaction`, что делает `addToBackStack()` и когда нужен `childFragmentManager`?

`replace()` удаляет фрагменты, которые сейчас в контейнере, и добавляет новый; `add()` кладёт новый сверху, оставляя старый живым вместе с его вью. `addToBackStack()` записывает транзакцию, чтобы «Назад» её откатил, а `childFragmentManager` управляет фрагментами, вложенными во фрагмент.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-the-difference-between-add-and-replace-in-a-fragmenttransaction/)

### 19. Что делают `commit()`, `commitNow()` и `commitAllowingStateLoss()` и почему коммит падает с «Can not perform this action after onSaveInstanceState»?

`commit()` планирует транзакцию на главном потоке, `commitNow()` выполняет её синхронно, а `commitAllowingStateLoss()` пропускает проверку сохранённого состояния. Падение означает, что вы закоммитили после того, как Activity сохранила состояние, и при смерти процесса транзакция потерялась бы.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-do-commit-commitnow-and-commitallowingstateloss-do/)

### 20. Что меняют режимы запуска `standard`, `singleTop`, `singleTask` и `singleInstance` и как при стеке A-B-C-D вернуться к A?

Режим запуска решает, создаёт ли запуск Activity новый экземпляр или переиспользует существующий. Чтобы из A-B-C-D вернуться к существующей A, запустите A с `FLAG_ACTIVITY_CLEAR_TOP | FLAG_ACTIVITY_SINGLE_TOP`: B, C и D уничтожаются, а A получает `onNewIntent`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-do-the-launch-modes-standard-singletop-singletask-and-singleinstance/)

### 21. Что такое `BroadcastReceiver`, чем отличаются ресиверы из манифеста и зарегистрированные в коде и что для них изменилось в Android 8 и Android 14?

`BroadcastReceiver` реагирует на системные события и события приложений; ресивер из манифеста может запустить ваш процесс, а зарегистрированный в коде существует, только пока зарегистрирован. Android 8 перестал доставлять большинство неявных бродкастов ресиверам из манифеста, а Android 14 требует флаг экспорта в `registerReceiver`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-a-broadcastreceiver-how-do-manifest-and-runtime-receivers-differ/)

### 22. Что такое `ContentProvider`, когда он действительно нужен и как `FileProvider` позволяет другому приложению открыть ваш файл?

`ContentProvider` отдаёт данные через URI `content://` с интерфейсом query/insert/update/delete, а система проверяет доступ к нему по разрешениям. Он нужен, чтобы делиться данными с другими приложениями или процессами; для собственных экранов достаточно репозитория над Room.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-a-contentprovider-when-do-you-actually-need-one/)

### 23. Этот код падает, когда приходит ответ. Почему и как `Looper`, `Handler` и `MessageQueue` возвращают работу на главный поток?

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

Код трогает вью из фонового потока, а это `CalledFromWrongThreadException`: менять иерархию вью может только поток, который её создал, то есть главный. Главный поток крутит `Looper`, который обрабатывает `MessageQueue`, а `Handler` кладёт работу в эту очередь из любого потока.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/#q-64319)

### 24. Найдите баг: после ухода со сплэш-экрана приложение всё равно через две секунды открывает главный экран.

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

Отложенный `Runnable` никогда не отменяется. Главный `Looper` выполнит его и после остановки или закрытия Activity, поэтому уход со сплэша всё равно через две секунды открывает `MainActivity`, а после `finish` или поворота сообщение в очереди держит уничтоженную Activity в памяти, пока не сработает.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/#q-64322)

### 25. Как на самом деле выполняется ваш Kotlin-код на Android: что такое DEX, что пришло на смену Dalvik и как JIT и AOT работают вместе в ART?

Компилятор Kotlin выдаёт JVM-байткод, D8 (или R8 в релизных сборках) превращает его в DEX-байткод, а исполняет его Android Runtime (ART). С Android 7 ART сочетает интерпретатор, JIT-компилятор и AOT-компиляцию по профилю в фоне.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/how-does-your-kotlin-code-actually-run-on-android/)

### 26. Может ли одно приложение работать в нескольких процессах и как процессы общаются через Binder, AIDL и bound-сервисы?

Да: `android:process` у компонента запускает его в отдельном процессе со своей памятью, своим экземпляром `Application` и своими синглтонами. Процессы общаются через Binder, механизм IPC ядра, на котором работают каждый `Intent`, каждый вызов системного сервиса и каждый bound-сервис.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/can-one-app-run-in-several-processes/)
