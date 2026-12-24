# KMP Shared Module in Practice interview questions

Ktor, kotlinx.serialization, SQLDelight, Koin, source sets, Gradle, multiplatform tests. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kmp-shared-module/)** · [All Android topics](../README.md#all-topics)

### 1. `commonMain` refuses to compile against `java.util.Date` and `java.io.File`. What replaces the JDK types you reach for out of habit?

`commonMain` sees only the Kotlin stdlib, so `java.*` types are gone: use kotlinx-datetime with `kotlin.time.Clock`/`Instant` for dates, kotlinx-io for files, `Mutex` for locks and `kotlin.uuid.Uuid` for UUIDs.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68702)

### 2. What is wrong with this shared repository, and how would you fix it?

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

It builds a new `HttpClient` on every call and never closes it, so each request pays for a fresh engine (new connection pool, new TCP and TLS handshake), and the old clients leak their resources.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68717)

### 3. The shared Ktor client compiles fine but throws on iOS only as soon as the client is used. What does `HttpClient` need per target?

`HttpClient` is only an API surface; the HTTP work is done by a per-platform engine, and its artifact must be declared in each platform source set.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/the-shared-ktor-client-compiles-fine-but-throws-on-ios-only-as-soon/)

### 4. A gateway returns an HTML 502 and the shared client blows up inside `body<User>()`. How is JSON wired into Ktor, and where does that failure belong?

`body<T>()` only deserializes; deciding that a response is an error is a separate job that Ktor does not do by default, so a 502 has to become a typed error before any parsing.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/a-gateway-returns-an-html-502-and-the-shared-client-blows-up-inside-body-user/)

### 5. Find the bug: after the API moved to `/v2`, the feed still loads but every profile request gets a 404.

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

`"/users/me"` starts with a slash, so `defaultRequest` treats it as an absolute path that replaces the base path: the call goes to `https://api.example.com/users/me` and loses `/v2/`, while the relative `"feed"` still lands on `/v2/feed`.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68720)

### 6. What does this print, and why might the backend reject the payload?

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

It prints `{"amount":5,"note":"sale"}`: `currency` is dropped because it equals its default, `note` is kept because it differs from its initializer, `isFree` is skipped because it is only a getter.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68718)

### 7. How do you attach a bearer token in the shared Ktor client and refresh it on a 401, without leaking it to logs or other hosts?

Install Ktor's `Auth` plugin with a `bearer { }` provider: `loadTokens` supplies the stored pair, and on a 401 Ktor calls `refreshTokens`, retries the request once with the new token, and passes the 401 through if refresh returns `null`.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/how-do-you-attach-a-bearer-token-in-the-shared-ktor-client-and-refresh/)

### 8. A feed mixes post, ad and banner objects under one `type` key. How do you decode that with kotlinx.serialization in shared code?

Model it as a `@Serializable sealed` hierarchy: the compiler plugin registers the subclasses for you, and `Json` writes and reads a class discriminator (`type` by default) to tell them apart.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/a-feed-mixes-post-ad-and-banner-objects-under-one-type-key/)

### 9. A SQLDelight query that is instant in a JVM test drops frames on device. What does each platform's driver do, and where does that query run?

SQLDelight generates plain blocking code, the driver is the only per-platform piece, and every generated call runs on whatever thread you called it from.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68705)

### 10. You added a column to a shipped `.sq` file and existing installs crash on launch. How do SQLDelight migrations actually work?

A `.sq` file describes the schema a *fresh* install gets; upgrading an existing database is a separate `.sqm` file, so editing only the `.sq` leaves old installs with old columns and new queries that select from them.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68706)

### 11. A list backed by a SQLDelight query never refreshes after a write. What does `asFlow()` listen to, and what makes it re-emit?

`asFlow()` registers a `Query.Listener` for the tables the query reads, and SQLDelight notifies those listeners only when a write goes through the generated API on the same driver.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/a-list-backed-by-a-sqldelight-query-never-refreshes-after-a-write/)

### 12. Your Koin modules live in `commonMain`. How does the iOS app start that graph, and how does Swift pull a repository out of it?

Swift never talks to Koin directly: you start the container from a top-level Kotlin function the iOS app calls once, and expose typed accessors, because `get<T>()` is `inline reified` and reified generics do not survive the Objective-C bridge.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68708)

### 13. Your shared module wires everything in one object of factory functions and someone wants to add Koin. What does a container actually buy you?

A container buys you lifetimes, one override point, and a lookup the iOS side can call without spelling out a twelve-argument constructor; until you need those, hand-written factories are a legitimate DI story and cheaper to read.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/your-shared-module-wires-everything-in-one-object-of-factory-functions/)

### 14. Where does the auth token live in a KMP app: in multiplatform-settings, or behind your own interface over Keychain and the Keystore?

`multiplatform-settings` is the right default for preferences and the wrong home for a token, because the guarantees a secret needs cannot be expressed by `putString(key, value)`.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/where-does-the-auth-token-live-in-a-kmp-app/)

### 15. Your `expect` declarations have grown past a dozen and every new target means another folder of `actual`s. When is expect/actual the wrong tool?

`expect`/`actual` is a compile-time switch with no seam: it binds one name to exactly one implementation per target, so anything you might want to fake, configure or swap belongs behind an interface instead.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/your-expect-declarations-have-grown-past-a-dozen-and-every-new-target-means/)

### 16. You add a `watchosArm64` target and code that compiled yesterday in `appleMain` stops building. Where do source sets like `iosMain` and `appleMain` come from?

The Kotlin Gradle plugin generates them from the targets you declare, through the default hierarchy template, so the target list defines the tree, and adding one silently changes what the shared parents have to compile for.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68712)

### 17. How do you prove the shared repository retries a 503 three times with backoff, without the test sitting there for seven real seconds?

Swap the network for Ktor's `MockEngine` in `commonTest`, install `HttpRequestRetry` with `exponentialDelay(randomizationMs = 0)` and a `delay { }` hook, then assert on the recorded delays: the test never waits and the numbers are deterministic.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68713)

### 18. Find the bug: during a backend incident, some customers were charged two or three times for a single order.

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

`HttpRequestRetry` here retries every method, so a `POST /payments` that got a 503 or a dropped connection after the server had already charged the card is sent again: up to four times in total, and each attempt can be a new charge.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68721)

### 19. A crash inside shared Kotlin is a readable stack trace on Android and a wall of hex in the iOS report. What has to be in place on each side?

On Android the shared code is ordinary JVM bytecode and Crashlytics deobfuscates it from your R8 mapping file; on iOS it is native machine code, so the report is only as readable as the dSYM you uploaded, and by default the Kotlin exception itself never reaches the reporter.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68714)

### 20. Two other teams want to depend on your shared module. What does `./gradlew publish` actually put in the repository, and what does a breaking change cost each consumer?

A KMP publish is not one artifact but one module per target plus a root module whose Gradle metadata points at them, and none of it helps an Xcode consumer, who needs an XCFramework published alongside.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68715)

### 21. A library you added builds fine for Android and fails resolution for `iosArm64`. How do you catch a JVM-only dependency early, and what are your options then?

Gradle resolves a separate compile classpath per target, so a JVM-only dependency fails at *resolution* for the native target ("no matching variant", listing the attributes it wanted) long before anything is compiled or linked.

[Full answer →](https://irbisa.com/topic/kmp-shared-module/#q-68716)
