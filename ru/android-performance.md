# Производительность Android и память: вопросы на собеседовании

Профилировщики, leak-и, ANR, baseline profiles, R8, startup, перформанс рекомпозиции. Senior · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-performance/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое ANR, из-за чего он возникает и как его избежать?

ANR (Application Not Responding) система фиксирует, когда главный поток заблокирован слишком долго: около 5 секунд для необработанного input-события, около 10 секунд для `BroadcastReceiver` на переднем плане.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-is-an-anr-what-triggers-one/)

### 2. Этот обработчик клика вызывает ANR на медленной сети, хотя `loadUser()` переключается на `Dispatchers.IO`. Почему?

```kotlin
class ProfileActivity : ComponentActivity() {
  private val repo = UserRepository()

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_profile)
    findViewById<Button>(R.id.refresh).setOnClickListener {
      // loadUser() is a suspend fun that uses withContext(Dispatchers.IO)
      val user = runBlocking { repo.loadUser() }
      findViewById<TextView>(R.id.name).text = user.name
    }
  }
}
```

`runBlocking` блокирует вызывающий поток, пока корутина не завершится, а вызывающим потоком здесь выступает главный. Сетевой вызов действительно идёт на IO, но UI-поток стоит и ждёт его.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64815)

### 3. Что такое `StrictMode` и как он ловит чтение с диска на главном потоке или незакрытый `Cursor`?

Отладочный инструмент `StrictMode` вы включаете в `Application.onCreate`: его политика потока сообщает об обращениях к диску и сети на главном потоке, а политика VM сообщает о незакрытых ресурсах, утёкших Activity и похожих ошибках.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-is-strictmode-and-how-does-it-catch-a-disk-read-on-the-main-thread/)

### 4. Какие частые причины утечек памяти на Android, и как их найти и исправить?

За утечкой на Android почти всегда стоит что-то долгоживущее (синглтон, статическое поле, работающий колбэк), что всё ещё ссылается на уничтоженные `Activity`, `Fragment` или `View`, поэтому весь экран никогда не может быть собран сборщиком мусора.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-are-the-common-causes-of-memory-leaks-on-android/)

### 5. LeakCanary сообщает, что `ProfileActivity` удерживается после каждого поворота экрана. Что в этом коде её держит?

```kotlin
object SessionManager {
  private val listeners = mutableListOf<(Session) -> Unit>()
  fun addListener(listener: (Session) -> Unit) { listeners += listener }
  fun removeListener(listener: (Session) -> Unit) { listeners -= listener }
}

class ProfileActivity : ComponentActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_profile)
    SessionManager.addListener { session ->
      findViewById<TextView>(R.id.name).text = session.userName
    }
  }
}
```

Лямбда вызывает `findViewById` у Activity, значит, захватывает `this`, а `SessionManager` является синглтоном на весь процесс, который хранит лямбду вечно. Каждый поворот добавляет в его список ещё одну уничтоженную Activity.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64816)

### 6. Как LeakCanary находит утечку под капотом?

Он держит каждую уничтоженную `Activity`, `Fragment`, `ViewModel` и `Service` через `WeakReference`, после короткой паузы запускает GC, и если ссылка всё ещё не очищена, снимает heap dump и ищет кратчайший путь сильных ссылок до объекта.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/how-does-leakcanary-detect-a-leak-under-the-hood/)

### 7. Как работает сборка мусора на Android, и что такое strong, soft, weak и phantom ссылки?

ART освобождает объекты, до которых больше нельзя дойти от GC roots (стеки потоков, статические поля, JNI-ссылки); тип каждой ссылки решает, держит ли она объект живым.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/how-does-garbage-collection-work-on-android/)

### 8. Этот кастомный график дёргается во время анимации, LeakCanary молчит, а график памяти похож на пилу. Что не так?

```kotlin
class Sparkline(context: Context) : View(context) {
  var points: List<Float> = emptyList()

  override fun onDraw(canvas: Canvas) {
    val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
      color = Color.BLUE; strokeWidth = 4f; style = Paint.Style.STROKE
    }
    val path = Path()
    val step = width / (points.size - 1).coerceAtLeast(1).toFloat()
    points.forEachIndexed { i, y -> if (i == 0) path.moveTo(0f, y) else path.lineTo(i * step, y) }
    canvas.drawPath(path, paint)
    canvas.drawText("max ${points.maxOrNull()}", 8f, 24f, paint)
  }
}
```

`onDraw` вызывается на каждом кадре анимации, и здесь он каждый раз создаёт `Paint`, `Path` и `String` (плюс упакованный `Float` из `maxOrNull()`). Это churn аллокаций, а не утечка: сборщик мусора постоянно работает во время анимации и отнимает время у кадров.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64807)

### 9. Зачем в Android есть `SparseArray` и `ArrayMap` и когда они лучше `HashMap`?

`SparseArray` и `ArrayMap` хранят ключи и значения в плоских массивах и ищут ключ бинарным поиском, поэтому не упаковывают ключи и не создают объект-узел на каждую запись; они занимают меньше памяти и меньше аллоцируют, но поиск занимает O(log n), так что выигрывают на небольших коллекциях (от сотен до нескольких тысяч записей) и проигрывают на больших.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/why-does-android-offer-sparsearray-and-arraymap/)

### 10. Почему большие bitmap вызывают `OutOfMemoryError`, и чем OOM отличается от утечки памяти?

Декодированный bitmap стоит ширина × высота × байты на пиксель, независимо от размера файла: фото 4000×3000 весит 2 МБ в JPEG, но 48 МБ в `ARGB_8888`. Несколько декодирований в полном размере исчерпывают память, даже когда ничего не утекает.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/why-do-large-bitmaps-cause-outofmemoryerror/)

### 11. Что такое `onTrimMemory()` и `onLowMemory()`, и как приложению реагировать на нехватку памяти?

Это колбэки памяти, которые система присылает вашему `Application`, Activity и Service, когда ваш UI скрыт или памяти мало. Правильная реакция: сбросить кэши, которые можно восстановить, чтобы процесс было дешевле держать живым.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64819)

### 12. Что такое jank, как измерить пропущенные кадры и что обычно их вызывает?

Под jank понимают кадр, который не уложился в дедлайн дисплея (16,7 мс при 60 Гц, 8,3 мс при 120 Гц), поэтому экран снова показывает предыдущий кадр, и пользователь видит рывок.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-is-jank-how-do-you-measure-dropped-frames/)

### 13. Что такое overdraw, как его заметить и что убрать, чтобы его уменьшить?

Overdraw возникает, когда GPU за один кадр закрашивает один и тот же пиксель несколько раз (фон окна, под ним фон экрана, под ним карточка), и на дешёвом телефоне это потраченное впустую заполнение съедает бюджет кадра.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-is-overdraw-how-do-you-spot-it/)

### 14. Что такое холодный, тёплый и горячий старт, и как измерить и ускорить холодный старт?

Холодный старт создаёт процесс, `Application` и первую `Activity` с нуля; тёплый переиспользует живой процесс, но пересоздаёт Activity; горячий только выводит существующую Activity на передний план. Холодный старт самый медленный, и оптимизировать нужно именно его.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-are-cold-warm-and-hot-starts/)

### 15. Что такое Baseline Profiles, как они ускоряют запуск и как доказать выигрыш?

Baseline Profile представляет собой список классов и методов, поставляемый внутри приложения, который ART компилирует заранее при установке, чтобы запуск и первые прокрутки шли на скомпилированном коде, а не интерпретировались и JIT-компилировались на лету.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-are-baseline-profiles-how-do-they-speed-up-startup/)

### 16. Что R8 делает с release-сборкой, что такое keep-правила и что ломается, когда они неверны?

R8 за один проход сжимает, оптимизирует и обфусцирует ваш код (а с `isShrinkResources` также и ресурсы) при сборке релиза. Keep-правила говорят ему, какие классы и члены должны сохраниться без изменений, потому что что-то ищет их по имени в рантайме.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/what-does-r8-do-to-a-release-build-what-are-keep-rules/)

### 17. Как уменьшить размер загрузки приложения и откуда обычно берётся вес?

Публикуйте Android App Bundle, включите R8 со сжатием ресурсов и найдите самые тяжёлые части в APK Analyzer: обычно это нативные библиотеки, картинки или одна раздутая зависимость.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/how-do-you-reduce-your-apps-download-size/)

### 18. Пользователи жалуются, что приложение сажает батарею. Как найти, что оно делает в фоне, и исправить это?

Жалобы на батарею почти всегда вызывает работа, которую приложение делает, пока на него никто не смотрит: пробуждения, поллинг, геолокация или wake lock, который так и не отпустили.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64801)

### 19. Microbenchmark, Macrobenchmark и JankStats: на какой вопрос отвечает каждый, и как добиться, чтобы цифрам можно было доверять?

Они измеряют три масштаба: одну функцию, один пользовательский сценарий и сессию одного реального пользователя. Лабораторные цифры имеют смысл только на сборке, похожей на релиз, на реальном устройстве и при сравнении по многим прогонам.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/microbenchmark-macrobenchmark-and-jankstats/)

### 20. Главный поток укладывается со своей работой над кадром в 5 мс, а пользователи всё равно видят рывки на 120 Гц. Что ещё входит в бюджет кадра?

Кадр проходит конвейер из главного потока, RenderThread и GPU, и каждая стадия должна уложиться в один интервал vsync (8,3 мс при 120 Гц). Время главного потока покрывает лишь первую стадию; опоздать может RenderThread или GPU.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64811)

### 21. Найдите баг: список цен иногда замирает на несколько секунд и заканчивается ANR, хотя `current()` всего лишь возвращает закэшированный список.

```kotlin
class PriceRepository(private val api: PriceApi) {
  private val lock = Any()
  private var cached: List<Price> = emptyList()

  // Called by a periodic worker on a background thread.
  fun refresh() = synchronized(lock) {
    cached = api.fetchPrices() // 2-10 s on a slow network
  }

  // Called on the main thread when the list screen binds.
  fun current(): List<Price> = synchronized(lock) { cached }
}
```

`refresh()` держит лок на всё время сетевого вызова, а `current()` нужен тот же лок. Если главный поток биндит список во время обновления, он ждёт окончания запроса: секунды замёрзшего UI и ANR, когда ввод не обработан около 5 с.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64823)

### 22. Play Vitals показывает, что приложение убивают из-за памяти, но Java-куча в профайлере не превышает 40 МБ. Где остальное?

Low-memory killer смотрит на весь объём памяти процесса, а нативные выделения, графическая память, код и стеки потоков в него входят, хотя ни одно из них не видно на графике Java-кучи.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64812)

### 23. Тестировщики говорят, что приложение «перезапускается само», когда они в него возвращаются, а в Crashlytics нет крашей. Как выяснить, что произошло?

Система записывает, как завершился предыдущий процесс, а `ApplicationExitInfo` (API 30+) позволяет прочитать эту запись при следующем запуске.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64805)

### 24. Какие метрики производительности вы отслеживаете в проде и какие пороги требует Google Play?

Отслеживайте то, что чувствует пользователь: доли крашей и ANR, время старта, медленные и замёрзшие кадры, убийства из-за памяти и батарею. Core vitals в Play включают user-perceived crash rate (плохо выше 1,09%) и user-perceived ANR rate (плохо выше 0,47%), плюс 8% на любой отдельной модели телефона.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64820)

### 25. Что меняет для приложения требование поддержки страниц памяти 16 КБ и как сделать нативный код совместимым?

Устройства на Android 15+ могут работать со страницами памяти 16 КБ вместо 4 КБ, и с ноября 2025 года Google Play требует, чтобы приложения с target Android 15+ их поддерживали. Для приложений с нативными файлами `.so` это значит пересобрать их с выравниванием ELF по 16 КБ.

[Полный ответ →](https://irbisa.com/ru/topic/android-performance/#q-64821)
