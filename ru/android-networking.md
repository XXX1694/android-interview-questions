# Сеть в Android: вопросы на собеседовании

Retrofit, OkHttp, интерцепторы, kotlinx.serialization, обработка ошибок. Middle · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-networking/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое Retrofit и OkHttp и как они связаны?

OkHttp представляет собой HTTP-клиент, который реально передаёт байты; Retrofit работает поверх него и превращает аннотированный Kotlin-интерфейс в типизированные вызовы, которые выполняет OkHttp.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/what-are-retrofit-and-okhttp/)

### 2. Что делают `@Path`, `@Query`, `@Body`, `@Field`, `@Header` и `@Url` в интерфейсе Retrofit?

Они говорят Retrofit, куда в HTTP-запросе попадает каждый аргумент: в путь URL, в query-строку, в тело, в поле формы или в заголовок, а `@Url` подменяет URL целиком.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/what-do-path-query-body-field-header-and-url-do-in-a-retrofit-interface/)

### 3. `execute()`, `enqueue()` или `suspend`-функция в Retrofit: на каком потоке работает каждый вариант и нужен ли `suspend`-вызову `withContext(Dispatchers.IO)`?

`execute()` блокирует вызывающий поток, `enqueue()` выполняет вызов на пуле потоков OkHttp и зовёт колбэк, а `suspend`-функция внутри использует `enqueue()`, поэтому она main-safe, и `withContext(Dispatchers.IO)` ей не нужен.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64507)

### 4. Приложение падает или не работает на первом же сетевом вызове: какие обычные причины?

Четыре причины покрывают почти все случаи: вызов идёт на главном потоке, нет разрешения `INTERNET`, URL на обычном `http` при заблокированном cleartext-трафике или `localhost` указывает на сам эмулятор.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64518)

### 5. Как приложение узнаёт, что оно офлайн, и почему инстинкт проверять сеть перед каждым запросом неверен?

Состояние сети наблюдают через network callback у `ConnectivityManager`, но запрос никогда им не ограничивают: делайте вызов и считайте `IOException` сигналом офлайна.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64506)

### 6. Что меняется для Android-клиента между HTTP/1.1, HTTP/2 и HTTP/3 и какие из них поддерживает OkHttp?

HTTP/1.1 передаёт по одному запросу за раз на соединение, HTTP/2 мультиплексирует много стримов в одном TLS-соединении, а HTTP/3 делает то же поверх QUIC на UDP; OkHttp поддерживает HTTP/1.1 и HTTP/2, но не HTTP/3.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/what-changes-for-an-android-client-between-http-1-1-http-2-and-http-3/)

### 7. Что возвращает `retrofit.create()`, если вы не писали реализацию, и что делают конвертеры и call adapter-ы?

Он возвращает `java.lang.reflect.Proxy`, реализующий ваш интерфейс: каждый вызов метода попадает в один обработчик, который один раз разбирает аннотации метода, собирает запрос OkHttp и использует конвертер для тела и call adapter для возвращаемого типа.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/what-does-retrofit-create-return-when-you-never-wrote-an-implementation/)

### 8. Найдите баг: каждый запрос из этого репозитория медленный, даже когда сам сервер отвечает за 20 мс.

```kotlin
class UserRepository(private val context: Context, private val tokens: TokenStore) {
  suspend fun user(id: Long): UserDto {
    val client = OkHttpClient.Builder()
      .cache(Cache(File(context.cacheDir, "http"), 10L * 1024 * 1024))
      .addInterceptor(AuthInterceptor(tokens))
      .build()
    val api = Retrofit.Builder()
      .baseUrl("https://api.example.com/")
      .client(client)
      .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
      .build()
      .create<UserApi>()
    return api.user(id)
  }
}
```

Каждый вызов создаёт новые `OkHttpClient` и `Retrofit`, а вместе с ними новый пул соединений, пул потоков и кэш: соединения никогда не переиспользуются, каждый запрос платит за новое TCP- и TLS-рукопожатие, а простаивающие сокеты и потоки копятся.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64521)

### 9. При такой настройке какой URL запрашивает каждый вызов и почему `users()` получает 404?

```kotlin
val retrofit = Retrofit.Builder()
  .baseUrl("https://api.example.com/v2/")
  .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
  .build()

interface UserApi {
  @GET("/users")
  suspend fun users(): List<UserDto>

  @GET("users/{id}")
  suspend fun user(@Path("id") id: String): UserDto
}
```

Retrofit разрешает путь из аннотации относительно `baseUrl` так же, как браузер разрешает ссылку: ведущий `/` означает «от корня хоста», поэтому `@GET("/users")` идёт на `https://api.example.com/users` и теряет `/v2`.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64511)

### 10. Почему в Kotlin kotlinx.serialization предпочитают Gson и как настроить его для API, которое вы не контролируете?

Он генерирует сериализаторы во время компиляции, поэтому уважает nullability и значения по умолчанию из Kotlin, не требует рефлексии и keep-правил R8 и работает в мультиплатформенном коде; для чужого API экземпляр `Json` делают терпимым к лишним, отсутствующим и неожиданным значениям.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/why-is-kotlinx-serialization-preferred-over-gson-in-kotlin/)

### 11. Чем отличаются application- и network-интерсепторы в OkHttp и куда класть логирование и общие заголовки?

Оба реализуют `Interceptor`, но application-интерсептор выполняется один раз на вызов и видит логический запрос, а network-интерсептор выполняется на каждый реальный round trip, включая каждый редирект и повтор, и видит запрос в том виде, в каком он уходит в сеть.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/what-is-the-difference-between-application-and-network-interceptors-in-okhttp/)

### 12. После добавления этого интерсептора каждый вызов падает с `IllegalStateException: closed`. Почему и как логировать тело правильно?

```kotlin
class BodyLogger : Interceptor {
  override fun intercept(chain: Interceptor.Chain): Response {
    val response = chain.proceed(chain.request())
    Log.d("api", response.body?.string().orEmpty())
    return response
  }
}

val client = OkHttpClient.Builder()
  .addInterceptor(BodyLogger())
  .build()
```

`ResponseBody` представляет собой одноразовый поток поверх открытого соединения: `string()` читает его до конца и закрывает, поэтому когда конвертер Retrofit потом читает то же тело, он находит закрытый поток.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64510)

### 13. Найдите баг: сервер отвечает 401 на каждый вызов, хотя этот интерсептор добавляет access-токен.

```kotlin
class AuthInterceptor(private val tokens: TokenStore) : Interceptor {
  override fun intercept(chain: Interceptor.Chain): Response {
    val request = chain.request()
    val token = tokens.accessToken()
    if (token != null) {
      request.newBuilder()
        .header("Authorization", "Bearer $token")
        .build()
    }
    return chain.proceed(request)
  }
}

val client = OkHttpClient.Builder()
  .addInterceptor(AuthInterceptor(tokens))
  .build()
```

`Request` неизменяем: `newBuilder()…build()` возвращает новый запрос с заголовком, но код его выбрасывает и передаёт дальше исходный, поэтому ни один вызов не несёт `Authorization`, и сервер отвечает 401.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64520)

### 14. Как в Retrofit-репозитории отличить сетевые сбои, HTTP-ошибки и ошибки парсинга?

Бросающий `suspend`-вызов падает тремя разными способами: `IOException` (нет соединения, таймаут), `HttpException` (сервер ответил не 2xx) и `SerializationException` (тело не совпало с моделью), и репозиторий один раз превращает каждый в доменную ошибку.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/how-do-you-tell-network-failures-http-errors-and-parsing-errors-apart/)

### 15. Пользователь уходит с экрана, пока `suspend`-вызов Retrofit в полёте: что происходит с HTTP-вызовом и откатывается ли отменённый POST?

```kotlin
fun load(id: Long) {
  viewModelScope.launch {
    try {
      val user = repo.user(id)            // a Retrofit suspend call inside
      _state.value = UiState.Loaded(user)
    } catch (e: Exception) {
      _state.value = UiState.Failed(e.message)
      analytics.logError("user_load_failed", e)
    }
  }
}
```

`viewModelScope` отменяется, Retrofit вызывает `call.cancel()`, OkHttp закрывает сокет (HTTP/1.1) или сбрасывает стрим (HTTP/2), а корутина получает `CancellationException`, но сервер мог уже обработать запрос.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64509)

### 16. Какие таймауты есть в OkHttp, что он повторяет сам и как добавить свой retry?

В OkHttp есть таймауты connect, read, write и call; сам он повторяет только неудачную попытку соединения (другой маршрут или новое соединение) и следует редиректам, а повторять запрос, который сервер мог уже обработать, решаете вы.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64502)

### 17. Как обновить истёкший access-токен и повторить упавший вызов: через `Authenticator` или интерсептор?

Используйте `Authenticator` из OkHttp: он вызывается только когда сервер ответил 401, возвращает запрос для повтора с новым токеном (или `null`, чтобы сдаться), и OkHttp сам его повторяет; обновление, спрятанное в интерсепторе, легко зацикливается или устраивает гонку.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/how-do-you-refresh-an-expired-access-token-and-retry-the-failed-call/)

### 18. Как работает HTTP-кэширование в OkHttp и может ли оно отдавать данные, когда устройство офлайн?

В OkHttp есть дисковый кэш, который включают явно (`Cache(dir, maxSize)` на клиенте); он следует стандартному HTTP-кэшированию (`Cache-Control`, ревалидация через `ETag`) и отдаёт устаревшие ответы офлайн только для запросов с `only-if-cached`.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/how-does-http-caching-work-in-okhttp/)

### 19. Как загрузить файл через Retrofit и как показать прогресс загрузки?

Пометьте метод `@Multipart` и передайте файл как `MultipartBody.Part`, собранный из потокового `RequestBody`; прогресс получают, оборачивая это тело и считая байты по мере того, как OkHttp их пишет.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/how-do-you-upload-a-file-with-retrofit/)

### 20. Список картинок из сети тормозит при прокрутке, а память растёт: что за вас делает загрузчик вроде Coil и что остаётся на вас?

Загрузчик изображений качает их не на главном потоке, декодирует bitmap под отображаемый размер, а не под исходный, держит кэши в памяти и на диске и отменяет запрос, когда элемент уходит с экрана.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/a-list-of-remote-images-scrolls-badly-and-memory-keeps-climbing/)

### 21. Пагинация по offset или по курсору: что выбрать и как Paging 3 с `RemoteMediator` загружает страницы?

Пагинация по курсору считается безопасным выбором по умолчанию для меняющейся ленты, потому что offset-страницы сдвигаются при вставке строк; Paging 3 загружает страницы через `PagingSource`, а `RemoteMediator` записывает страницы из сети в Room, чтобы список работал и офлайн.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/offset-or-cursor-pagination/)

### 22. Как тестировать сетевой слой без настоящего сервера?

Запускайте Retrofit против `MockWebServer` (настоящего HTTP-сервера на localhost), чтобы реально отработали OkHttp, ваши интерсепторы, конвертер и маппинг ошибок, и проверяйте и запрос, который отправил клиент, и то, как он обработал заготовленный ответ.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/how-do-you-test-the-network-layer-without-a-real-server/)

### 23. REST, GraphQL или gRPC для мобильного клиента: в чём компромиссы?

REST служит простым и дружелюбным к кэшу вариантом по умолчанию; GraphQL позволяет экрану получить ровно нужные поля за один round trip; gRPC даёт строгие контракты на Protobuf, компактные бинарные сообщения и стриминг ценой инструментов и потери HTTP-кэширования.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/rest-graphql-or-grpc-for-a-mobile-client/)

### 24. WebSocket, Server-Sent Events, long polling или push: как выбрать транспорт реального времени для Android-приложения?

WebSocket подходит для двустороннего обмена вроде чата, SSE нужен для одностороннего потока с сервера, long polling годится только как запасной вариант, а FCM берут для всего, что должно дойти до устройства, пока приложение не запущено.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/websocket-server-sent-events-long-polling-or-push/)

### 25. Загрузка файла на 400 МБ на части телефонов падает по памяти и начинается с нуля при каждом обрыве соединения: как писать её потоком на диск и докачивать?

`@Streaming` не даёт Retrofit буферизовать всё тело в памяти, а запрос с `Range`, начинающийся с размера частичного файла на диске, позволяет продолжить загрузку после обрыва соединения.

[Полный ответ →](https://irbisa.com/ru/topic/android-networking/#q-64514)
