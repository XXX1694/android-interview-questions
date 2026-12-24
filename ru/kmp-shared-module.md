# Shared-модуль KMP на практике: вопросы на собеседовании

Ktor, kotlinx.serialization, SQLDelight, Koin, source set-ы, Gradle, multiplatform-тесты. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/kmp-shared-module/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. `commonMain` отказывается компилироваться с `java.util.Date` и `java.io.File`. Чем заменить JDK-типы, к которым тянется рука по привычке?

`commonMain` видит только stdlib Kotlin, поэтому типов `java.*` там нет: для дат берите kotlinx-datetime с `kotlin.time.Clock`/`Instant`, для файлов kotlinx-io, для блокировок `Mutex`, для UUID `kotlin.uuid.Uuid`.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68702)

### 2. Что не так с этим shared-репозиторием и как это исправить?

```kotlin
class WeatherRepository {
  suspend fun forecast(city: String): Forecast {
    val client = HttpClient {
      install(ContentNegotiation) { json() }
    }
    return client.get("https://api.example.com/forecast") {
      parameter("city", city)
    }.body()
  }
}
```

Он создаёт новый `HttpClient` на каждый вызов и никогда его не закрывает: каждый запрос платит за свежий движок (новый пул соединений, новый TCP- и TLS-хендшейк), а старые клиенты утекают вместе со своими ресурсами.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68717)

### 3. Общий Ktor-клиент собирается, но на iOS падает, как только клиент начинают использовать. Что `HttpClient` требует от каждого таргета?

`HttpClient` даёт только API: реальную работу по сети делает движок конкретной платформы, и артефакт этого движка нужно объявить в каждом платформенном source set.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/the-shared-ktor-client-compiles-fine-but-throws-on-ios-only-as-soon/)

### 4. Шлюз отдаёт HTML с кодом 502, и общий клиент падает внутри `body<User>()`. Как в Ktor подключается JSON и где место этой ошибке?

`body<T>()` умеет только десериализовать; решение о том, что ответ является ошибкой, требует отдельной работы, и по умолчанию Ktor её не делает, поэтому 502 нужно превратить в типизированную ошибку до любого разбора.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/a-gateway-returns-an-html-502-and-the-shared-client-blows-up-inside-body-user/)

### 5. Найдите баг: после переезда API на `/v2` лента по-прежнему грузится, а каждый запрос профиля получает 404.

```kotlin
val client = HttpClient {
  install(ContentNegotiation) { json(appJson) }
  defaultRequest {
    url("https://api.example.com/v2/")
    contentType(ContentType.Application.Json)
  }
}

class AccountApi(private val client: HttpClient) {
  suspend fun feed(page: Int): List<Post> =
    client.get("feed") { parameter("page", page) }.body()

  suspend fun profile(): User = client.get("/users/me").body()
}
```

`"/users/me"` начинается со слеша, поэтому `defaultRequest` считает его абсолютным путём, который заменяет базовый: запрос уходит на `https://api.example.com/users/me` и теряет `/v2/`, а относительный `"feed"` по-прежнему попадает в `/v2/feed`.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68720)

### 6. Что выведет этот код и почему бэкенд может отвергнуть такой payload?

```kotlin
@Serializable
data class Price(val amount: Long, val currency: String = "USD") {
  var note: String = ""
  val isFree: Boolean get() = amount == 0L
}

fun main() {
  val price = Price(5).apply { note = "sale" }
  println(Json.encodeToString(price))
}
```

Выведет `{"amount":5,"note":"sale"}`: `currency` выпал, потому что равен значению по умолчанию, `note` попал, потому что отличается от своего инициализатора, а `isFree` пропущен, потому что это только геттер.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68718)

### 7. Как в общем Ktor-клиенте подставлять bearer-токен и обновлять его по 401, не засветив его в логах и на чужих хостах?

Установите в Ktor плагин `Auth` с провайдером `bearer { }`: `loadTokens` отдаёт сохранённую пару, а на 401 Ktor вызывает `refreshTokens`, один раз повторяет запрос с новым токеном и пропускает 401 дальше, если refresh вернул `null`.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/how-do-you-attach-a-bearer-token-in-the-shared-ktor-client-and-refresh/)

### 8. В ленте перемешаны объекты post, ad и banner под одним ключом `type`. Как разобрать это через kotlinx.serialization в общем коде?

Опишите их как `@Serializable sealed`-иерархию: плагин компилятора сам регистрирует наследников, а `Json` пишет и читает дискриминатор класса (по умолчанию `type`), чтобы их различать.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/a-feed-mixes-post-ad-and-banner-objects-under-one-type-key/)

### 9. Запрос SQLDelight мгновенный в JVM-тесте и роняет кадры на устройстве. Что делает драйвер каждой платформы и где выполняется сам запрос?

SQLDelight генерирует обычный блокирующий код, драйвер остаётся единственной платформенной частью, а любой сгенерированный вызов выполняется на том потоке, с которого вы его позвали.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68705)

### 10. Вы добавили колонку в уже выпущенный `.sq`-файл, и установленные приложения падают при старте. Как на самом деле работают миграции SQLDelight?

Файл `.sq` описывает схему, которую получает *чистая* установка; обновление уже существующей базы описывает отдельный `.sqm`-файл, поэтому правка одного только `.sq` оставляет старые установки со старыми колонками и новыми запросами, которые из них выбирают.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68706)

### 11. Список на запросе SQLDelight не обновляется после записи. На что подписывается `asFlow()` и что заставляет его переизлучать?

`asFlow()` регистрирует `Query.Listener` на таблицы, которые читает запрос, а SQLDelight уведомляет этих слушателей только тогда, когда запись идёт через сгенерированный API того же самого драйвера.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/a-list-backed-by-a-sqldelight-query-never-refreshes-after-a-write/)

### 12. Koin-модули лежат в `commonMain`. Как iOS-приложение запускает этот граф и как Swift достаёт из него репозиторий?

Swift никогда не общается с Koin напрямую: контейнер стартует из top-level Kotlin-функции, которую iOS-приложение вызывает один раз, а наружу выставляются типизированные аксессоры, потому что `get<T>()` объявлен как `inline reified`, а reified-дженерики через мост в Objective-C не проходят.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68708)

### 13. Весь shared-модуль собирается в одном объекте с фабричными функциями, и коллега предлагает подключить Koin. Что реально даёт контейнер?

Контейнер даёт вам lifetime-ы, одну точку подмены и способ достать зависимость, чтобы iOS не выписывал конструктор на двенадцать аргументов, а пока это не нужно, ручные фабрики остаются нормальным DI и читаются проще.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/your-shared-module-wires-everything-in-one-object-of-factory-functions/)

### 14. Где в KMP-приложении хранить auth-токен: в multiplatform-settings или за собственным интерфейсом поверх Keychain и Keystore?

`multiplatform-settings` является правильным дефолтом для настроек и неправильным домом для токена, потому что гарантии, которые нужны секрету, невыразимы через `putString(key, value)`.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/where-does-the-auth-token-live-in-a-kmp-app/)

### 15. Объявлений `expect` уже больше десятка, и каждый новый target означает ещё одну папку с `actual`. Когда expect/actual становится неправильным инструментом?

`expect`/`actual` работает как переключатель на этапе компиляции без шва: имя жёстко связано ровно с одной реализацией на target, поэтому всё, что вы захотите подменить, настроить или зафейкать, должно жить за интерфейсом.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/your-expect-declarations-have-grown-past-a-dozen-and-every-new-target-means/)

### 16. Вы добавили target `watchosArm64`, и код в `appleMain`, который вчера собирался, перестал компилироваться. Откуда вообще берутся source set-ы вроде `iosMain` и `appleMain`?

Их генерирует Kotlin Gradle plugin из объявленных вами таргетов по default hierarchy template, то есть список таргетов и определяет дерево, а добавление одного тихо меняет то, подо что обязаны компилироваться общие родители.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68712)

### 17. Как доказать, что shared-репозиторий делает три попытки с backoff после 503, но тест при этом не висит семь настоящих секунд?

Замените сеть на `MockEngine` из Ktor в `commonTest`, установите `HttpRequestRetry` с `exponentialDelay(randomizationMs = 0)` и хуком `delay { }` и проверяйте записанные задержки: тест ничего не ждёт, а числа детерминированы.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68713)

### 18. Найдите баг: во время инцидента на бэкенде у части клиентов за один заказ списали деньги два-три раза.

```kotlin
val client = HttpClient {
  install(ContentNegotiation) { json(appJson) }
  install(HttpRequestRetry) {
    retryOnExceptionOrServerErrors(maxRetries = 3)
    exponentialDelay()
  }
  defaultRequest { url("https://api.example.com/v2/") }
}

class PaymentApi(private val client: HttpClient) {
  suspend fun pay(orderId: String, amountCents: Long): Receipt =
    client.post("payments") {
      contentType(ContentType.Application.Json)
      setBody(PayRequest(orderId, amountCents))
    }.body()
}
```

`HttpRequestRetry` здесь повторяет запросы любого метода, поэтому `POST /payments`, получивший 503 или обрыв соединения уже после того, как сервер списал деньги, отправляется снова: всего до четырёх раз, и каждая попытка может стать новым списанием.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68721)

### 19. Падение внутри общего Kotlin-кода на Android читается как нормальный stack trace, а в iOS-отчёте это стена из hex. Что должно быть настроено на каждой стороне?

На Android общий код представляет собой обычный JVM-байткод, и Crashlytics деобфусцирует его по вашему R8 mapping-файлу; на iOS это машинный код, поэтому отчёт читается ровно настолько, насколько вы загрузили dSYM, а само Kotlin-исключение по умолчанию до репортера вообще не доходит.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68714)

### 20. Две другие команды хотят зависеть от вашего shared-модуля. Что на самом деле кладёт в репозиторий `./gradlew publish` и во что обойдётся ломающее изменение каждому потребителю?

KMP-публикация даёт не один артефакт, а по модулю на каждый target плюс корневой модуль, чьи Gradle-метаданные на них ссылаются, и ничем из этого не воспользуется потребитель из Xcode: ему нужен XCFramework, опубликованный рядом.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68715)

### 21. Добавленная библиотека прекрасно собирается под Android и падает на резолве для `iosArm64`. Как поймать JVM-only зависимость заранее и какие есть варианты?

Gradle резолвит отдельный compile classpath на каждый target, поэтому JVM-only зависимость падает именно на *резолве* нативного таргета («no matching variant» со списком запрошенных атрибутов) задолго до компиляции и тем более до линковки.

[Полный ответ →](https://irbisa.com/ru/topic/kmp-shared-module/#q-68716)
