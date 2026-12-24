# Android Dependency Injection interview questions

Hilt, Dagger, Koin, scopes, modules, testability. Middle · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-di/)** · [All Android topics](../README.md#all-topics)

### 1. What is dependency injection, and how does it relate to Dependency Inversion, IoC and a service locator?

Dependency injection means a class receives its dependencies from outside, usually through the constructor, instead of creating them or fetching them from a global.

[Full answer →](https://irbisa.com/topic/android-di/what-is-dependency-injection/)

### 2. Constructor or field injection: which do you prefer, and why does Hilt fall back to field injection in Activities and Fragments?

Constructor injection is the default because the object cannot exist without its dependencies; Activities and Fragments are created by the system through a no-arg constructor, so Hilt has to assign `@Inject` fields after creation instead.

[Full answer →](https://irbisa.com/topic/android-di/constructor-or-field-injection/)

### 3. What do `@Inject`, `@Module`, `@Provides` and `@Component` do in Dagger, and when is the graph actually built?

`@Inject` marks constructors Dagger may call, `@Module` with `@Provides` builds types it cannot construct itself, and `@Component` is the interface Dagger implements to connect them; the graph is validated at compile time, instances are created lazily at runtime.

[Full answer →](https://irbisa.com/topic/android-di/what-do-inject-module-provides-and-component-do-in-dagger/)

### 4. What is Hilt, and what does it add on top of Dagger 2?

Hilt is Google's DI library for Android: Dagger 2 with a predefined component tree tied to Android lifecycles, so you annotate classes instead of writing and wiring components yourself.

[Full answer →](https://irbisa.com/topic/android-di/what-is-hilt-and-what-does-it-add-on-top-of-dagger-2/)

### 5. When do you use `@Binds` instead of `@Provides`, and can both live in one module?

`@Binds` tells Dagger that one type is satisfied by an existing binding of another type, so it generates nothing but an alias; `@Provides` runs a function body you wrote. Both fit one module if `@Provides` goes in a `companion object`.

[Full answer →](https://irbisa.com/topic/android-di/when-do-you-use-binds-instead-of-provides/)

### 6. How do Hilt scopes map to component lifetimes, and why shouldn't you scope everything?

A scope makes a binding one instance per instance of its component, so picking a scope is a claim about how long the object lives; unscoped bindings are built fresh at every injection point, and that is the right default.

[Full answer →](https://irbisa.com/topic/android-di/how-do-hilt-scopes-map-to-component-lifetimes/)

### 7. The Memory Profiler shows three live `OkHttpClient` instances, yet this module provides only one. What went wrong?

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
  @Provides
  fun okHttp(auth: AuthInterceptor): OkHttpClient =
    OkHttpClient.Builder().addInterceptor(auth).build()
}

class FeedApiClient @Inject constructor(private val client: OkHttpClient)
class ImageLoader @Inject constructor(private val client: OkHttpClient)
class UploadService @Inject constructor(private val client: OkHttpClient)
```

The `@Provides` method has no scope, so it is a recipe rather than an instance: Dagger runs it again for every injection point, and three consumers get three clients.

[Full answer →](https://irbisa.com/topic/android-di/#q-64712)

### 8. Find the bug: the product screen adds an item to the cart, but the cart badge in the toolbar stays at 0.

```kotlin
@ViewModelScoped
class CartState @Inject constructor() {
  private val _items = MutableStateFlow<List<Item>>(emptyList())
  val items: StateFlow<List<Item>> = _items.asStateFlow()
  fun add(item: Item) = _items.update { it + item }
}

@HiltViewModel
class ProductViewModel @Inject constructor(private val cart: CartState) : ViewModel() {
  fun addToCart(item: Item) = cart.add(item)
}

@HiltViewModel
class CartBadgeViewModel @Inject constructor(cart: CartState) : ViewModel() {
  val count: Flow<Int> = cart.items.map { it.size }
}
```

`@ViewModelScoped` means one instance per ViewModel, not one shared between ViewModels: each `@HiltViewModel` gets its own `ViewModelComponent`, so `ProductViewModel` and `CartBadgeViewModel` hold two different `CartState` objects and the badge watches the empty one.

[Full answer →](https://irbisa.com/topic/android-di/#q-64720)

### 9. This `@HiltViewModel` asks for an `@ActivityContext`. What happens when you build it, and which `Context` should it take?

```kotlin
@HiltViewModel
class ProfileViewModel @Inject constructor(
  private val repo: ProfileRepository,
  @ActivityContext private val context: Context
) : ViewModel() {
  private val prefs =
    context.getSharedPreferences("profile", Context.MODE_PRIVATE)
}
```

The build fails with `[Dagger/MissingBinding]`: `ViewModelComponent` sits under `ActivityRetainedComponent`, which outlives any single Activity, so there is no `@ActivityContext` to give it. The error is Hilt's way of preventing a leak. Take `@ApplicationContext Context` instead.

[Full answer →](https://irbisa.com/topic/android-di/#q-64707)

### 10. What are `@Qualifier` and multibindings (`@IntoSet`, `@IntoMap`) for, with a practical example?

A `@Qualifier` tells Dagger which of several bindings of the same type you mean, and multibinding collects many bindings into one `Set` or `Map`.

[Full answer →](https://irbisa.com/topic/android-di/what-are-qualifier-and-multibindings-intoset-intomap-for-with-a-practical/)

### 11. A repository test burns real seconds and times out on slow CI because the repository hard-codes `Dispatchers.IO`. How do you restructure it with DI?

A hard-coded dispatcher is a dependency in disguise: inject a `CoroutineDispatcher` behind a qualifier so the test can pass a `TestDispatcher` and control time.

[Full answer →](https://irbisa.com/topic/android-di/#q-64708)

### 12. A detail screen's ViewModel needs the `orderId` it was opened with. How does a runtime value get into an injected class?

A value known only at runtime cannot be a binding, so it arrives through `SavedStateHandle` or through an assisted factory.

[Full answer →](https://irbisa.com/topic/android-di/a-detail-screens-viewmodel-needs-the-orderid-it-was-opened-with/)

### 13. What do `Provider<T>` and `Lazy<T>` give you over injecting `T` directly?

Both defer construction until you call `get()`; `Provider` resolves the binding on every call, while `Lazy` builds once on first call and caches the result.

[Full answer →](https://irbisa.com/topic/android-di/#q-64704)

### 14. Find the bug: after the access token is refreshed, every request still goes out with the old one until the app restarts.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
  @Provides
  fun authToken(store: TokenStore): AuthToken = store.current()

  @Provides @Singleton
  fun client(auth: AuthInterceptor): OkHttpClient =
    OkHttpClient.Builder().addInterceptor(auth).build()
}

class AuthInterceptor @Inject constructor(private val token: AuthToken) : Interceptor {
  override fun intercept(chain: Interceptor.Chain): Response = chain.proceed(
    chain.request().newBuilder().header("Authorization", "Bearer ${token.value}").build()
  )
}
```

`AuthInterceptor` reads `AuthToken` once, in its constructor, and the `@Singleton` `OkHttpClient` builds that interceptor once. Unscoped means a new instance per injection, not per use, so the token stays frozen at the value it had when the client was built.

[Full answer →](https://irbisa.com/topic/android-di/#q-64719)

### 15. This network module fails with `[Dagger/DependencyCycle]`. Where is the cycle, and what is the right way to break it?

```kotlin
class AuthInterceptor @Inject constructor(
  private val tokens: TokenRefresher
) : Interceptor { /* adds the Authorization header */ }

class TokenRefresher @Inject constructor(private val api: AuthApi)

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
  @Provides @Singleton
  fun client(auth: AuthInterceptor): OkHttpClient =
    OkHttpClient.Builder().addInterceptor(auth).build()

  @Provides @Singleton
  fun authApi(client: OkHttpClient): AuthApi =
    Retrofit.Builder().baseUrl("https://api.example.com/").client(client).build().create(AuthApi::class.java)
}
```

The cycle is `OkHttpClient` -&gt; `AuthInterceptor` -&gt; `TokenRefresher` -&gt; `AuthApi` -&gt; `OkHttpClient`; break it by giving the refresh `AuthApi` its own qualified client without the auth interceptor, not by hiding the loop behind `Provider`.

[Full answer →](https://irbisa.com/topic/android-di/#q-64717)

### 16. How do you inject into a class Hilt does not own, such as a WorkManager `Worker`, a ContentProvider, or an object a third-party library constructs?

Hilt has a dedicated integration for Workers and an `@EntryPoint` escape hatch for everything else.

[Full answer →](https://irbisa.com/topic/android-di/how-do-you-inject-into-a-class-hilt-does-not-own-such-as-a-workmanager-worker/)

### 17. The build fails with `[Dagger/MissingBinding]` for `PaymentGateway`. How do you read the error and find the cause?

Dagger reached a type it has no recipe for, and the request chain printed under the message shows which component asked for it and through whom.

[Full answer →](https://irbisa.com/topic/android-di/#q-64709)

### 18. How do you replace dependencies with fakes in tests when the app uses Hilt?

In unit tests you skip Hilt and call constructors with fakes; in instrumented and Robolectric tests you use `@HiltAndroidTest` with `@TestInstallIn`, `@UninstallModules` or `@BindValue` to swap bindings.

[Full answer →](https://irbisa.com/topic/android-di/how-do-you-replace-dependencies-with-fakes-in-tests-when-the-app-uses-hilt/)

### 19. Hilt or Koin: what actually differs, and when would you choose each?

Hilt builds and checks the whole graph at compile time; Koin resolves dependencies at runtime from a registry, which is simpler to set up but moves a missing binding from the build to the running app.

[Full answer →](https://irbisa.com/topic/android-di/hilt-or-koin-what-actually-differs-and-when-would-you-choose-each/)

### 20. You never wrote a class called `Hilt_MainActivity`, yet it shows up in stack traces. What do Hilt and Dagger actually generate at build time?

Dagger writes a factory per binding and the component implementations, and the Hilt Gradle plugin rewrites each `@AndroidEntryPoint` class to extend a generated `Hilt_` base class that performs the injection. Nothing is resolved by reflection at runtime.

[Full answer →](https://irbisa.com/topic/android-di/you-never-wrote-a-class-called-hilt-mainactivity-yet-it-shows-up-in-stack/)

### 21. Subcomponents or component dependencies: what differs under the hood, and which fits a multi-module app?

A subcomponent is generated inside its parent and inherits every parent binding; a component dependency is a separately generated component that sees only what the parent explicitly exposes through provision methods.

[Full answer →](https://irbisa.com/topic/android-di/subcomponents-or-component-dependencies/)

### 22. After logging out and signing in as a different user, the app briefly shows the previous user's orders. What does the DI graph have to do with it?

A `@Singleton` outlives the user session: the repository that cached user A's orders is the same object user B gets, because nothing in the graph is tied to being logged in.

[Full answer →](https://irbisa.com/topic/android-di/#q-64714)

### 23. In a Gradle project with forty modules, where does Hilt actually assemble the graph, and what does that do to build times?

Hilt collects every `@InstallIn` module and entry point on the app's classpath and generates all components once, in the application module, which is why that module becomes the build bottleneck as the graph grows.

[Full answer →](https://irbisa.com/topic/android-di/#q-64706)

### 24. What does Dagger cost a large Kotlin codebase, and why are teams evaluating Metro or kotlin-inject in 2026?

Dagger's costs are build time, a Java-centred code generator and an Android-only Hilt layer; Metro (a Kotlin compiler plugin) and kotlin-inject (KSP) keep compile-time checking while running inside the Kotlin toolchain and supporting Multiplatform.

[Full answer →](https://irbisa.com/topic/android-di/what-does-dagger-cost-a-large-kotlin-codebase/)
