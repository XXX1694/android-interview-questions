# Разрешения и приватность: вопросы на собеседовании

Runtime-разрешения, purpose strings, ATT, геолокация, фото, privacy manifest, согласия, аудит SDK. Middle · 19 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/mobile-permissions-privacy/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Чем запрос разрешения на Android отличается от iOS?

На Android разрешение объявляют в манифесте и запрашивают самостоятельно в рантайме; в iOS общего вызова для запроса нет: система спрашивает при первом обращении к API и завершает приложение, если в `Info.plist` нет purpose string.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69601)

### 2. Что означают варианты «Только в этот раз» и «Приблизительное» в диалоге разрешений Android для вашего кода?

С Android 11 пользователь может выдать одноразовое разрешение, которое отзывается вскоре после ухода приложения с экрана, а с Android 12 запрос геолокации может вернуться только с грубой точностью. Оба исхода нормальные, код должен их обрабатывать, а не считать ошибками.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69620)

### 3. Онбординг на первом экране просит геолокацию, контакты и уведомления, и большинство пользователей отказывает во всех трёх. Когда спрашивать правильно?

Спрашивайте в момент, когда пользователь запускает фичу, которой нужно разрешение, и сначала показывайте своё короткое объяснение. Системный диалог можно показать один-два раза, поэтому запрос до того, как пользователь увидел пользу, его просто сжигает.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69602)

### 4. Приложение падает, когда пользователь нажимает «Сканировать». Что не так с этим запросом разрешения?

```kotlin
class ScanFragment : Fragment(R.layout.fragment_scan) {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        view.findViewById<Button>(R.id.scan).setOnClickListener {
            val request = registerForActivityResult(
                ActivityResultContracts.RequestPermission()
            ) { granted ->
                if (granted) startScanner()
            }
            request.launch(Manifest.permission.CAMERA)
        }
    }
}
```

`registerForActivityResult` вызывается внутри обработчика клика, когда фрагмент уже создан, поэтому бросается `IllegalStateException`: «Fragments must call registerForActivityResult() before they are created». Регистрируйте один раз как свойство, а из клика вызывайте только `launch`.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69617)

### 5. `shouldShowRequestPermissionRationale` возвращает `false` и на свежей установке, и после того, как пользователь заблокировал разрешение. Как различить эти состояния?

По одному этому вызову это никак не определить: он возвращает `true` только после отказа, который ещё можно пересмотреть, и `false` как до первого запроса, так и после окончательного отказа. Записывайте результат собственного запроса: отказ при `false` у rationale означает «заблокировано, ведите в Настройки».

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/shouldshowrequestpermissionrationale-returns-false-both-on-a-fresh-install/)

### 6. Какие фичи можно сделать вообще без запроса dangerous-разрешения, переложив работу на системный компонент?

Многие: когда системный UI действует по явному выбору пользователя, приложение получает только результат (одно фото, один контакт, одну SMS) и широкое разрешение ему не нужно. Это значит: нет диалога, не нужно продумывать отказ, проще ревью в Play.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69618)

### 7. Что такое Photo Picker и частичный доступ к медиа в Android 14 и почему пикер лучше, чем `READ_MEDIA_IMAGES`?

Photo Picker представляет собой системный UI, который возвращает только выбранные пользователем файлы, вообще без разрешения. Частичный доступ (Android 14) позволяет ответить на запрос `READ_MEDIA_*` вариантом «только выбранные фото». Для аватара или пары вложений пикер служит выбором по умолчанию.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69605)

### 8. Найдите баг: выбранная аватарка отображается, но после перезапуска приложения она пропадает, а в логе исключение.

```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {
    private val prefs by lazy { requireContext().getSharedPreferences("profile", Context.MODE_PRIVATE) }

    private val pickAvatar = registerForActivityResult(PickVisualMedia()) { uri ->
        if (uri == null) return@registerForActivityResult
        prefs.edit { putString("avatar_uri", uri.toString()) }
        showAvatar(uri) // reads it with contentResolver.openInputStream(uri)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        prefs.getString("avatar_uri", null)?.let { showAvatar(it.toUri()) }
        view.findViewById<Button>(R.id.change_avatar).setOnClickListener {
            pickAvatar.launch(PickVisualMediaRequest(PickVisualMedia.ImageOnly))
        }
    }
}
```

Приложение сохраняет `content://`-URI из пикера, но не право на его чтение. Фотопикер выдаёт временный доступ, который заканчивается вместе с процессом приложения, поэтому после перезапуска `openInputStream` бросает `SecurityException`.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69621)

### 9. Приложению курьера нужна геолокация водителя при выключенном экране во время доставки. Какие разрешения запрашивать и нужна ли фоновая геолокация вообще?

Запрашивайте точную и приблизительную геолокацию, пока приложение на экране, и ведите поездку в foreground-сервисе с типом `location`; фоновая геолокация обычно не нужна. `ACCESS_BACKGROUND_LOCATION` нужен только для геолокации без видимого сервиса, например для геофенсинга.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69604)

### 10. После повышения `targetSdk` этот код всегда показывает «No maps app installed», хотя Google Maps на телефоне стоит. Почему и как исправить?

```kotlin
fun openInMaps(context: Context, lat: Double, lng: Double) {
    val intent = Intent(Intent.ACTION_VIEW, Uri.parse("geo:$lat,$lng"))
    if (intent.resolveActivity(context.packageManager) != null) {
        context.startActivity(intent)
    } else {
        Toast.makeText(context, "No maps app installed", Toast.LENGTH_SHORT).show()
    }
}
```

Видимость пакетов (package visibility): с Android 11 (target 30+) приложение видит лишь отфильтрованный список установленных приложений, поэтому `resolveActivity` возвращает `null` для невидимого. Список установленных приложений раскрывает многое о человеке (банки, здоровье, знакомства), поэтому теперь он считается приватными данными.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69619)

### 11. Что меняют для приложения индикаторы и переключатели камеры и микрофона в Android 12?

Зелёная точка появляется, пока приложение использует камеру или микрофон, а пользователь может выключить любой из сенсоров для всего устройства. При выключенном переключателе отказа нет: приходят чёрные кадры или тишина, поэтому код, ожидающий данных, может зависнуть.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69606)

### 12. Минорное обновление SDK добавило `READ_PHONE_STATE` в ваш релизный манифест. Как найти, откуда оно взялось, и какие есть варианты?

Манифесты библиотек мёржатся в ваш, поэтому любая зависимость может добавить `<uses-permission>`, которого никто в команде не писал. Смёрженный манифест показывает разрешение, а отчёт manifest merger называет библиотеку, из которой оно пришло.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/a-minor-sdk-update-adds-read-phone-state-to-your-release-manifest/)

### 13. Что требует форма Data safety в Play и как на ответы влияют сторонние SDK?

Это публичная декларация того, какие данные приложение собирает и передаёт, зачем и как защищает; она покрывает и данные ваших SDK: Play считает их трафик вашим. Если форма расходится с тем, что приложение реально отправляет, это ведёт к санкциям по политике, а не просто к отклонённому обновлению.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69610)

### 14. Что такое App Tracking Transparency и что происходит с IDFA и атрибуцией рекламы, когда пользователь отказывает?

ATT представляет собой диалог iOS, обязательный перед трекингом: объединением своих данных с данными других компаний для рекламы или передачей брокерам данных. После отказа IDFA читается нулями, а атрибуция переходит на агрегированные отложенные postback-и SKAdNetwork или AdAttributionKit.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69611)

### 15. Загрузку в App Store отклонили с ITMS-91053 из-за SDK, который писали не вы. Что декларирует privacy manifest и что проверяет Apple?

`PrivacyInfo.xcprivacy` представляет собой property list, где приложение и каждый SDK декларируют трекинг, собираемые данные и причину для каждого вызываемого API из списка «required reason». ITMS-91053: сборка использует такой API (например, `UserDefaults` или временные метки файлов) без одобренного кода причины.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69609)

### 16. Каждый вызов аналитики закрыт флагом согласия, но вендор получает запрос ещё до ответа на диалог согласия. Откуда берётся этот запрос?

Из автоинициализации: Firebase и многие SDK стартуют через `ContentProvider` или инициализатор `androidx.startup`, который выполняется до `Application.onCreate`, поэтому они начинают собирать данные раньше, чем ваш флаг вообще прочитан. Выключатель должен быть в манифесте.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69612)

### 17. Продукт хочет открыть приложение для детей младше 13 лет. Что меняется в декларациях сторов, в рекламном и аналитическом стеке и в том, какие данные вообще можно собирать?

Детская аудитория выключает почти всю стороннюю телеметрию: нет рекламного ID и персонализации, только SDK, сертифицированные для семейных приложений, и проверяемое согласие родителей до сбора данных. Под эти правила приложение попадает через декларацию целевой аудитории в консоли стора.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69615)

### 18. Пользователь нажимает «Удалить аккаунт». Что должно произойти помимо удаления строки пользователя и что вы обещаете насчёт бэкапов?

Оба стора требуют, чтобы удаление начиналось внутри приложения, а строка в базе оказывается самой простой частью: сервер рассылает удаление по всем системам и вендорам, у которых есть данные пользователя, устройство очищается, а бэкапы вычищаются по заявленному сроку хранения.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69614)

### 19. Ревьюер просит доказать, что приложение отправляет только то, что заявлено в форме Data safety. Какие доказательства вы можете предъявить?

Три вещи: инвентарь данных, который ревьюят как код, запись трафика со свежей установки на реальном устройстве и проверку в CI, которая падает, если приложение обращается к хосту, которого нет в инвентаре.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-permissions-privacy/#q-69616)
