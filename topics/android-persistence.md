# Android Persistence interview questions

Room, DataStore, SharedPreferences, EncryptedSharedPreferences, file storage. Middle · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-persistence/)** · [All Android topics](../README.md#all-topics)

### 1. What ways are there to store data on Android, and when do you use each?

Pick by the shape of the data: DataStore for small settings, Room for structured data you query, app-private files for blobs and documents, MediaStore or the system picker for files the user should see, and the Keystore for the keys that encrypt the rest.

[Full answer →](https://irbisa.com/topic/android-persistence/what-ways-are-there-to-store-data-on-android/)

### 2. What is the difference between `filesDir`, `cacheDir`, `noBackupFilesDir` and `getExternalFilesDir()`?

`filesDir`, `cacheDir` and `noBackupFilesDir` are private internal storage; `getExternalFilesDir()` is app-specific but on the shared volume. They differ in whether the system may delete them and whether Auto Backup copies them.

[Full answer →](https://irbisa.com/topic/android-persistence/what-is-the-difference-between-filesdir-cachedir-nobackupfilesdir/)

### 3. SharedPreferences: what is the difference between `commit()` and `apply()`, and is it thread-safe?

`commit()` writes to disk synchronously on the calling thread and returns `true` or `false`; `apply()` updates the in-memory map at once, writes to disk in the background and reports nothing. Both are thread-safe inside one process.

[Full answer →](https://irbisa.com/topic/android-persistence/sharedpreferences-what-is-the-difference-between-commit-and-apply/)

### 4. What is Room, what are its main parts, and why use it instead of raw SQLite?

Room is the Jetpack layer over SQLite: you describe tables with `@Entity`, queries with `@Dao` and the database with `@Database`, and Room generates the code and checks your SQL at compile time.

[Full answer →](https://irbisa.com/topic/android-persistence/what-is-room-what-are-its-main-parts/)

### 5. After `add()` the new task appears only when the user leaves the screen and comes back. What is wrong with this code?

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

`getAll()` is a one-shot read: it runs once in `init` and nothing asks again, so the insert reaches the database but not the screen. Return `Flow<List<TaskEntity>>` from the DAO and Room re-runs the query after every write to `task`.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64608)

### 6. Why replace SharedPreferences with DataStore, and when do you choose Preferences DataStore over Proto DataStore?

DataStore fixes what SharedPreferences gets wrong: reads are a `Flow`, writes are suspending atomic transactions, and failures arrive as exceptions instead of being dropped. Preferences DataStore is schemaless key-value; Proto DataStore stores one typed object.

[Full answer →](https://irbisa.com/topic/android-persistence/why-replace-sharedpreferences-with-datastore/)

### 7. This code reads the theme from DataStore before showing the UI. What is wrong with it, and how should it be done?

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

`runBlocking` makes the main thread wait for a disk read and a parse during startup, which is exactly the blocking DataStore was built to remove and a source of startup jank or ANRs. Treat the theme as state that is not known yet, and keep the splash screen up until it arrives.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64609)

### 8. Find the bug: the app crashes the second time the user opens the Settings screen.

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

Every `SettingsRepository` builds its own DataStore over `settings.preferences_pb`. The first one is never closed, so when the next ViewModel's instance reads the same file DataStore throws `IllegalStateException` on that first read or write (not at construction): "There are multiple DataStores active for the same file".

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64617)

### 9. Why does Room refuse queries on the main thread, and on which threads do `suspend` DAO methods, `Flow` queries and `withTransaction` run?

A query is disk I/O that can take tens of milliseconds, so Room throws `IllegalStateException: Cannot access database on the main thread` for blocking DAO calls. `suspend` and `Flow` DAO methods are safe to call from the main thread because Room moves the work to its own executors.

[Full answer →](https://irbisa.com/topic/android-persistence/why-does-room-refuse-queries-on-the-main-thread-and-on-which-threads-do-suspend/)

### 10. What are Room `TypeConverter`s, and what are their limitations?

SQLite stores only integers, reals, text and blobs, so for other types such as `Instant` or a list you write a `@TypeConverter` pair that maps the value to a supported type and back, and register it with `@TypeConverters`.

[Full answer →](https://irbisa.com/topic/android-persistence/what-are-room-typeconverters/)

### 11. How do you model one-to-many and many-to-many relations in Room, and why does such a query need `@Transaction`?

You declare the shape with `@Embedded` for the parent and `@Relation` for the children, and Room runs one query per side and joins the results in memory. Because that is several queries, the DAO method needs `@Transaction`, or a write between them can produce a graph that never existed.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64601)

### 12. What does `OnConflictStrategy.REPLACE` actually do, and why is `@Upsert` usually the better choice?

`REPLACE` deletes the conflicting row and inserts a new one; it is not an update. So cascading deletes fire, child rows disappear, and columns you did not set fall back to their defaults. `@Upsert` tries the insert and, on conflict, updates the existing row in place.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64604)

### 13. How do Room migrations work, and what does the crash "Room cannot verify the data integrity" mean?

Room stores the schema `version` and a schema hash in the database file. On open it runs migrations up to the current version, then compares the hash with the compiled schema; this crash means they differ: the schema changed without a version bump, or a migration built a slightly different table.

[Full answer →](https://irbisa.com/topic/android-persistence/how-do-room-migrations-work/)

### 14. How do you test a Room DAO, and how do you test a migration?

Test a DAO against a real in-memory database rather than a mock, because the value of Room is the SQL it generates. Test a migration with `MigrationTestHelper`, which builds the old schema from the exported JSON, runs your migration and validates the result.

[Full answer →](https://irbisa.com/topic/android-persistence/how-do-you-test-a-room-dao/)

### 15. During a sync the list `Flow` keeps re-emitting and the screen flickers, though only a few rows changed. Why, and how do you fix it?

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

Each `upsert` outside a transaction is its own transaction, and Room's invalidation is per table: every commit tells every observer of `task` to re-run its whole query. Three hundred rows can mean up to three hundred re-queries and a burst of emissions.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64612)

### 16. Find the bug: when the user taps `+` quickly, the cart quantity sometimes ends up lower than the number of taps.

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

`addOne()` reads the quantity and writes `current + 1` as two separate statements, so two taps can both read 3 and both write 4: one increment is lost (a lost update). Do the read and the write in one transaction, or let SQL increment the column itself.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64618)

### 17. How do you store an auth token securely on Android, and what replaced `EncryptedSharedPreferences`?

Generate an AES key in the Android Keystore, encrypt the token with it and store only the ciphertext in DataStore, a file or Room. `EncryptedSharedPreferences` did this wrapping for you, but `androidx.security:security-crypto` is deprecated.

[Full answer →](https://irbisa.com/topic/android-persistence/how-do-you-store-an-auth-token-securely-on-android/)

### 18. What is scoped storage, and how do you save an exported PDF where the user can find it without `WRITE_EXTERNAL_STORAGE`?

Since Android 10 and 11, apps cannot write arbitrary paths on shared storage; they get private directories, the MediaStore collections and the system file picker. Creating a file through MediaStore or the picker needs no storage permission.

[Full answer →](https://irbisa.com/topic/android-persistence/what-is-scoped-storage/)

### 19. A JSON file the app writes sometimes comes back truncated after a crash. Why, and how do you write files safely?

`FileOutputStream(target)` truncates the file before the first byte is written, so a crash mid-write leaves half a file and no old copy. Write to a temp file in the same directory, sync and rename it over the target, or use `AtomicFile`, which does exactly that for you.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64610)

### 20. How do you build an offline cache with Room and Retrofit where the database is the single source of truth?

The UI observes only Room: the network writes responses into Room and the Room `Flow` delivers them, so the screen shows cached data instantly, works offline and has a single update path.

[Full answer →](https://irbisa.com/topic/android-persistence/how-do-you-build-an-offline-cache-with-room-and-retrofit-where-the-database/)

### 21. The user logs out. What must you clear besides the token, and in what order?

Clearing the token only stops new requests being authorised; every local copy of the previous user's data stays on the device and the next person to sign in will see it. Stop the writers first, then wipe every user-scoped store, then go to the login screen.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64606)

### 22. What is write-ahead logging (WAL) in SQLite, and what does it change for a Room app?

In WAL mode SQLite appends committed changes to a separate `-wal` file instead of rewriting database pages in place, so readers keep reading the last committed state while a writer writes. Room enables it by default on most devices, so reads and writes on different threads do not block each other.

[Full answer →](https://irbisa.com/topic/android-persistence/what-is-write-ahead-logging-wal-in-sqlite/)

### 23. How do indexes work in SQLite, and how would you fix a Room query that slowed down as the table grew?

An index is a separate B-tree sorted by the indexed columns, so SQLite can find matching rows in logarithmic time instead of reading the whole table. A query that got slow as data grew is nearly always a full table scan, and `EXPLAIN QUERY PLAN` shows it.

[Full answer →](https://irbisa.com/topic/android-persistence/how-do-indexes-work-in-sqlite/)

### 24. Why does app data come back after a reinstall, and why can a restored app crash while decrypting its own data?

Auto Backup is on by default: it copies `filesDir`, databases and SharedPreferences to the user's Google account and restores them on reinstall or on a new phone. Keystore keys are never backed up, so anything you encrypted comes back as ciphertext with no key to open it.

[Full answer →](https://irbisa.com/topic/android-persistence/#q-64614)
