# Хранилище Android: вопросы на собеседовании

Room, DataStore, SharedPreferences, EncryptedSharedPreferences, файлы. Middle · 24 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-persistence/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Какие способы хранения данных есть в Android и когда использовать каждый?

Выбор зависит от формы данных: DataStore подходит для небольших настроек, Room для структурированных данных с запросами, приватные файлы для бинарных данных и документов, MediaStore или системный пикер для файлов, видимых пользователю, а Keystore для ключей, которыми шифруется остальное.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-ways-are-there-to-store-data-on-android/)

### 2. Чем отличаются директории приложения `filesDir`, `cacheDir`, `noBackupFilesDir` и `getExternalFilesDir()`?

`filesDir`, `cacheDir` и `noBackupFilesDir` относятся к приватному внутреннему хранилищу; `getExternalFilesDir()` принадлежит приложению, но лежит на общем томе. Они различаются тем, может ли система их удалить и копирует ли их Auto Backup.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-is-the-difference-between-filesdir-cachedir-nobackupfilesdir/)

### 3. SharedPreferences: чем отличаются `commit()` и `apply()`, и потокобезопасны ли они?

`commit()` синхронно пишет на диск в вызывающем потоке и возвращает `true` или `false`; `apply()` сразу обновляет map в памяти, пишет на диск в фоне и ничего не сообщает. Внутри одного процесса оба потокобезопасны.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/sharedpreferences-what-is-the-difference-between-commit-and-apply/)

### 4. Что такое Room, из каких частей он состоит и зачем он вместо «голого» SQLite?

Room представляет собой слой Jetpack поверх SQLite: таблицы описываются через `@Entity`, запросы через `@Dao`, база через `@Database`, а Room генерирует код и проверяет SQL при компиляции.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-is-room-what-are-its-main-parts/)

### 5. После `add()` новая задача появляется, только если уйти с экрана и вернуться. Что не так с этим кодом?

```kotlin
@Dao
interface TaskDao {
  @Query("SELECT * FROM task ORDER BY dueAt")
  suspend fun getAll(): List<TaskEntity>

  @Insert
  suspend fun insert(task: TaskEntity)
}

class TaskViewModel(private val dao: TaskDao) : ViewModel() {
  val tasks = MutableStateFlow(emptyList<TaskEntity>())

  init { viewModelScope.launch { tasks.value = dao.getAll() } }

  fun add(title: String) = viewModelScope.launch { dao.insert(TaskEntity(title = title)) }
}
```

`getAll()` делает одноразовое чтение: он выполняется один раз в `init`, и больше никто не спрашивает, поэтому вставка попадает в базу, но не на экран. Верните из DAO `Flow<List<TaskEntity>>`, и Room будет перезапускать запрос после каждой записи в `task`.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64608)

### 6. Зачем заменять SharedPreferences на DataStore, и когда выбирать Preferences DataStore, а когда Proto DataStore?

DataStore исправляет то, что сломано в SharedPreferences: чтение идёт через `Flow`, запись выполняется атомарными suspend-транзакциями, а ошибки приходят исключениями, а не теряются. Preferences DataStore даёт key-value без схемы; Proto DataStore хранит один типизированный объект.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/why-replace-sharedpreferences-with-datastore/)

### 7. Этот код читает тему из DataStore перед показом UI. Что с ним не так и как сделать правильно?

```kotlin
val Context.settings by preferencesDataStore(name = "settings")
val THEME = stringPreferencesKey("theme")

class MainActivity : ComponentActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    val theme = runBlocking { settings.data.first()[THEME] } ?: "system"
    setContent { AppTheme(theme) { App() } }
  }
}
```

`runBlocking` заставляет главный поток ждать чтения с диска и парсинга во время старта. Это ровно та блокировка, которую DataStore должен был убрать, и источник подвисаний или ANR при запуске. Считайте тему состоянием, которое пока неизвестно, и держите сплэш-экран, пока оно не придёт.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64609)

### 8. Найдите баг: приложение падает, когда пользователь открывает экран настроек во второй раз.

```kotlin
class SettingsRepository(context: Context) {
  private val dataStore = PreferenceDataStoreFactory.create { context.preferencesDataStoreFile("settings") }

  val theme: Flow<String> = dataStore.data.map { it[THEME] ?: "system" }

  suspend fun setTheme(value: String) {
    dataStore.edit { it[THEME] = value }
  }
}

class SettingsViewModel(app: Application) : AndroidViewModel(app) {
  private val repo = SettingsRepository(app)
  val theme = repo.theme.stateIn(viewModelScope, SharingStarted.Eagerly, "system")
}
```

Каждый `SettingsRepository` создаёт свой DataStore поверх `settings.preferences_pb`. Первый экземпляр никогда не закрывается, поэтому, когда экземпляр следующей ViewModel читает тот же файл, DataStore бросает `IllegalStateException` при первом чтении или записи (не при создании): «There are multiple DataStores active for the same file».

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64617)

### 9. Почему Room запрещает запросы на главном потоке и на каких потоках выполняются `suspend`-методы DAO, `Flow`-запросы и `withTransaction`?

Запрос выполняет дисковый I/O на десятки миллисекунд, поэтому для блокирующих вызовов DAO Room бросает `IllegalStateException: Cannot access database on the main thread`. `suspend`- и `Flow`-методы DAO безопасно вызывать с главного потока: Room сам переносит работу на свои executor'ы.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/why-does-room-refuse-queries-on-the-main-thread-and-on-which-threads-do-suspend/)

### 10. Что такое `TypeConverter` в Room и какие у них ограничения?

SQLite хранит только целые числа, вещественные, текст и блобы, поэтому для других типов, например `Instant` или списка, пишется пара `@TypeConverter`, которая переводит значение в поддерживаемый тип и обратно, и регистрируется через `@TypeConverters`.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-are-room-typeconverters/)

### 11. Как смоделировать связи один-ко-многим и многие-ко-многим в Room и зачем такому запросу `@Transaction`?

Форма описывается через `@Embedded` для родителя и `@Relation` для детей, а Room выполняет по запросу на каждую сторону и склеивает результаты в памяти. Раз запросов несколько, методу DAO нужен `@Transaction`, иначе запись между ними может дать граф, которого никогда не существовало.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64601)

### 12. Что на самом деле делает `OnConflictStrategy.REPLACE` и почему `@Upsert` обычно лучше?

`REPLACE` удаляет конфликтующую строку и вставляет новую; это не обновление. Поэтому срабатывают каскадные удаления, дочерние строки исчезают, а колонки, которые вы не задали, возвращаются к значениям по умолчанию. `@Upsert` пытается вставить и при конфликте обновляет существующую строку на месте.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64604)

### 13. Как работают миграции Room и что означает падение «Room cannot verify the data integrity»?

Room хранит в файле базы `version` и хеш схемы. При открытии он прогоняет миграции до текущей версии и сравнивает хеш со скомпилированной схемой; это падение значит, что они расходятся: схему изменили без повышения версии или миграция создала немного другую таблицу.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/how-do-room-migrations-work/)

### 14. Как протестировать DAO Room и как протестировать миграцию?

DAO тестируют на настоящей in-memory базе, а не на моке, потому что ценность Room заключается в SQL, который он генерирует. Миграцию тестируют через `MigrationTestHelper`: он строит старую схему по экспортированному JSON, прогоняет вашу миграцию и проверяет результат.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/how-do-you-test-a-room-dao/)

### 15. Во время синхронизации `Flow` списка постоянно переэмитит и экран мерцает, хотя изменилось несколько строк. Почему и как это исправить?

```kotlin
suspend fun applyRemote(rows: List<TaskEntity>) {
  rows.forEach { dao.upsert(it) }
}

@Dao
interface TaskDao {
  @Upsert suspend fun upsert(task: TaskEntity)

  @Query("SELECT * FROM task ORDER BY dueAt")
  fun observeAll(): Flow<List<TaskEntity>>
}
```

Каждый `upsert` вне транзакции выполняется отдельной транзакцией, а инвалидация в Room идёт по таблицам: каждый коммит заставляет всех наблюдателей `task` заново выполнить весь запрос. Триста строк дают до трёхсот перезапросов и серию эмиссий.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64612)

### 16. Найдите баг: при быстрых нажатиях на `+` количество товара в корзине иногда оказывается меньше числа нажатий.

```kotlin
@Dao
interface CartDao {
  @Query("SELECT * FROM cart_item WHERE productId = :id")
  suspend fun find(id: Long): CartItemEntity?

  @Upsert
  suspend fun upsert(item: CartItemEntity)
}

class CartRepository(private val dao: CartDao) {
  suspend fun addOne(productId: Long) {
    val current = dao.find(productId)?.quantity ?: 0
    dao.upsert(CartItemEntity(productId, quantity = current + 1))
  }
}
// CartViewModel: fun onPlusClick(id: Long) = viewModelScope.launch { repo.addOne(id) }
```

`addOne()` читает количество и пишет `current + 1` двумя отдельными запросами, поэтому два нажатия могут оба прочитать 3 и оба записать 4: одно увеличение теряется (lost update). Выполняйте чтение и запись в одной транзакции или пусть SQL сам увеличивает значение колонки.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64618)

### 17. Как безопасно хранить токен авторизации на Android и что пришло на смену `EncryptedSharedPreferences`?

Сгенерируйте AES-ключ в Android Keystore, зашифруйте им токен и храните только шифротекст в DataStore, файле или Room. `EncryptedSharedPreferences` делал эту обёртку за вас, но `androidx.security:security-crypto` объявлена устаревшей.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/how-do-you-store-an-auth-token-securely-on-android/)

### 18. Что такое scoped storage и как сохранить экспортированный PDF так, чтобы пользователь его нашёл, без `WRITE_EXTERNAL_STORAGE`?

Начиная с Android 10 и 11 приложения не могут писать по произвольным путям в общем хранилище; им доступны приватные директории, коллекции MediaStore и системный пикер файлов. Создание файла через MediaStore или пикер не требует разрешения на хранилище.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-is-scoped-storage/)

### 19. JSON-файл, который пишет приложение, после падения иногда оказывается обрезанным. Почему и как безопасно писать файлы?

`FileOutputStream(target)` обрезает файл до записи первого байта, поэтому падение посреди записи оставляет половину файла без старой копии. Пишите во временный файл в той же директории, делайте `sync()` и переименовывайте поверх целевого или используйте `AtomicFile`: он делает ровно это за вас.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64610)

### 20. Как построить офлайн-кеш на Room и Retrofit, где база служит единственным источником правды?

UI наблюдает только Room: сеть пишет ответы в Room, а `Flow` из Room доставляет их на экран, поэтому данные видны сразу, работают офлайн и приходят одним путём.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/how-do-you-build-an-offline-cache-with-room-and-retrofit-where-the-database/)

### 21. Пользователь выходит из аккаунта. Что нужно очистить помимо токена и в каком порядке?

Удаление токена лишь перестаёт авторизовывать новые запросы; все локальные копии данных предыдущего пользователя остаются на устройстве, и их увидит следующий, кто войдёт. Сначала остановите писателей, затем очистите все пользовательские хранилища, затем переходите на экран входа.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64606)

### 22. Что такое write-ahead logging (WAL) в SQLite и что он меняет для приложения на Room?

В режиме WAL SQLite дописывает изменения в отдельный файл `-wal`, а не переписывает страницы базы на месте, поэтому читатели видят последнее закоммиченное состояние, пока писатель пишет. Room включает WAL по умолчанию, и чтение с записью из разных потоков не блокируют друг друга.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-is-write-ahead-logging-wal-in-sqlite/)

### 23. Как работают индексы в SQLite и как исправить запрос Room, который замедлился по мере роста таблицы?

Индекс представляет собой отдельное B-дерево, отсортированное по индексируемым колонкам, поэтому SQLite находит нужные строки за логарифмическое время, а не читает всю таблицу. Запрос, который замедлился с ростом данных, почти всегда делает полный проход по таблице, и `EXPLAIN QUERY PLAN` это показывает.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/how-do-indexes-work-in-sqlite/)

### 24. Почему данные приложения возвращаются после переустановки и почему восстановленное приложение может падать при расшифровке своих же данных?

Auto Backup включён по умолчанию: он копирует `filesDir`, базы данных и SharedPreferences в Google-аккаунт и восстанавливает их при переустановке или на новом телефоне. Ключи Keystore не бэкапятся, поэтому всё, что вы зашифровали, возвращается шифротекстом без ключа.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/#q-64614)
