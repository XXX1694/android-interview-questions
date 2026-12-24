# Compose Multiplatform: вопросы на собеседовании

Compose для iOS/desktop/web, ресурсы, навигация, мост с платформенным UI. Senior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/compose-multiplatform/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое Compose Multiplatform и как он связан с Jetpack Compose?

Compose Multiplatform (CMP) представляет собой сборку Jetpack Compose от JetBrains для не-Android-таргетов: iOS, desktop на JVM и web на Wasm. Знакомые composable-API (`Column`, `Row`, `Modifier`, Material 3) здесь ровно те же самые.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/what-is-compose-multiplatform-and-how-does-it-relate-to-jetpack-compose/)

### 2. Jetpack Compose называют Android-тулкитом для UI. Как тогда тот же исходник вообще рисуется на iOS, из каких слоёв всё состоит?

Потому что специфичен для Android только один слой Compose. Стек состоит из компиляторного плагина Kotlin, рантайма, ничего не знающего про UI, и слоя `ui`, единственного, который JetBrains пришлось портировать.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65013)

### 3. В CMP-проекте один `App()` в общем коде. Что нужно каждой платформе, чтобы вывести его на экран?

У каждого таргета есть тонкая точка входа, единственная задача которой состоит в том, чтобы захостить общий корневой composable.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65001)

### 4. Где в проекте Compose Multiplatform лежат картинки, строки и шрифты и как на них ссылаться?

У CMP собственная система ресурсов, которая генерирует типизированный объект `Res` из файлов в ваших source-set; она не использует ни Android-класс `R`, ни iOS asset catalogs.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-5002)

### 5. Этот composable компилировался в `androidMain`, но не собирается в `commonMain`. Какие Android-only API он использует и чем заменить каждое?

```kotlin
@Composable
fun ShareRow(text: String) {
  val context = LocalContext.current
  Row {
    Image(painterResource(R.drawable.ic_share), contentDescription = null)
    Text(stringResource(R.string.share_title))
    Button(onClick = {
      val send = Intent(Intent.ACTION_SEND).putExtra(Intent.EXTRA_TEXT, text).setType("text/plain")
      context.startActivity(Intent.createChooser(send, null))
    }) { Text("Share") }
  }
}
```

Android-only здесь три вещи: класс `R` вместе с функциями из `androidx.compose.ui.res`, `LocalContext` и `Intent`. Ресурсы переезжают в мультиплатформенный класс `Res`, а действие «поделиться» становится колбэком, который подставляет каждая платформа.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65015)

### 6. Общему экрану нужен настоящий WebView на Android и iOS и просто ссылка на desktop. Как выразить это без `if (isIOS)` в общем коде?

Есть два механизма, и выбор зависит от того, насколько зафиксирован список таргетов: `expect`/`actual` на composable-функции либо composable-слот, который заполняет точка входа платформы.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/a-shared-screen-needs-a-real-webview-on-android-and-ios-and-a-link-on-desktop/)

### 7. Как встроить настоящую нативную вью (MapKit, AVPlayer, WebView) в экран Compose Multiplatform?

У каждого таргета CMP есть interop-composable, который хостит настоящую платформенную вью внутри Compose-дерева, поэтому «нам тут нужен MapKit» ещё не повод отдавать платформе целый экран.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-5003)

### 8. Пользователь выбирает другой город, `center` меняется, а карта не двигается. Почему и как это исправить?

```kotlin
// iosMain
@OptIn(ExperimentalForeignApi::class)
@Composable
fun CityMap(center: LatLng, modifier: Modifier = Modifier) {
  UIKitView(
    factory = {
      MKMapView().apply {
        setCenterCoordinate(CLLocationCoordinate2DMake(center.lat, center.lng), animated = false)
      }
    },
    modifier = modifier
  )
}
```

`factory` выполняется один раз, при создании нативного view, поэтому видит только первый `center`. Значения, которые меняются потом, должны жить в `update`, который выполняется снова, когда composable рекомпозируется с новыми данными.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65016)

### 9. Какую библиотеку навигации брать в Compose Multiplatform и что меняется в обработке «назад» и deep links вне Android?

Берите multiplatform-версию AndroidX Navigation Compose (`NavHost`, type-safe маршруты, deep links). Вне Android работа уходит в обработку «назад» (свайп от края на iOS, история браузера), подключение deep links под каждую платформу и отсутствие восстановления после process death.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-5004)

### 10. Найдите баг: этот экран с фильтром работает на desktop, а на Android падает сразу при открытии.

```kotlin
// commonMain
data class Filter(val query: String = "", val onlyOpen: Boolean = false)

@Composable
fun OrdersScreen(orders: List<Order>) {
  var filter by rememberSaveable { mutableStateOf(Filter()) }
  Column {
    TextField(filter.query, onValueChange = { filter = filter.copy(query = it) })
    Switch(filter.onlyOpen, onCheckedChange = { filter = filter.copy(onlyOpen = it) })
    OrderList(orders.filter { it.matches(filter) })
  }
}
```

`rememberSaveable` без `Saver` принимает только значения, которые помещаются в Android `Bundle`, а `Filter` объявлен как обычный data class из общего кода. Реестр на Android отвергает его с `IllegalArgumentException` уже при первой композиции; desktop значение не сериализует и поэтому ничего не проверяет.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65017)

### 11. Как в общем Compose-коде учитывать вырез, домашний индикатор и клавиатуру и по чему ветвиться вместо платформы?

Compose Multiplatform отображает информацию о безопасных зонах и клавиатуре каждой платформы на тот же самый API `WindowInsets`, который вы уже используете на Android.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65002)

### 12. VoiceOver читает общий экран как набор безымянных кусков и полностью пропускает рейтинг, нарисованный через Canvas. Что чинить?

Опишите нарисованное и склейте то, что читается как одно целое: `semantics { contentDescription = ... }` на `Canvas`, `semantics(mergeDescendants = true)` на карточке. Compose отдаёт VoiceOver и TalkBack только дерево семантики, поэтому чего в нём нет, того для скринридера не существует.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/voiceover-reads-your-shared-screen-as-a-pile-of-unlabelled-fragments-and-skips/)

### 13. Как настроить быстрый цикл правок для общего Compose UI: превью в `commonMain`, hot reload и где всё ещё нужен Xcode?

Превьюйте stateless-composable из `commonMain`, итерируйтесь на desktop-таргете с Compose Hot Reload, а Xcode открывайте, чтобы проверить поведение на iOS, а не чтобы верстать. Код вёрстки одинаков на всех таргетах, поэтому правьте на самом быстром.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/how-do-you-set-up-a-fast-edit-loop-for-shared-compose-ui/)

### 14. Какие Gradle-плагины подключает модуль Compose Multiplatform и почему обновление Kotlin ломает сборку?

Модуль CMP подключает `org.jetbrains.kotlin.multiplatform`, `org.jetbrains.kotlin.plugin.compose` (компилятор Compose) и `org.jetbrains.compose`. Обновление Kotlin ломает сборку, потому что плагины компилятора и библиотеки с klib собраны под конкретную версию Kotlin.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65006)

### 15. Что реально можно выпустить на Compose Multiplatform для веба и что там до сих пор больно?

Compose для веба компилируется в WebAssembly и рисует всю страницу на одном canvas. Отсюда и сильные, и слабые стороны.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65003)

### 16. Нужно отдать тестировщикам подписанный .dmg и .msi desktop-таргета. Что делает конвейер упаковки Compose и где он обычно ломается?

Gradle-плагин управляет jlink и jpackage: собирает урезанный JDK-runtime (модули по умолчанию плюс те, что вы перечислили в `modules(...)`), кладёт его рядом с вашими jar'ами и делает нативный инсталлятор для той ОС, на которой вы запустились.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65010)

### 17. Compose Multiplatform для iOS стабилен с 2025 года. Что именно это покрывает и чем он всё ещё отличается от нативного приложения на SwiftUI?

Stable означает замороженный публичный API, поддержку в продакшене и закрытые базовые вещи: VoiceOver, ввод текста с нативным поведением, interop с UIKit и SwiftUI в обе стороны. Нативным UI это не делает: CMP рисует свои виджеты через Skia на поверхности Metal, поэтому приложение выглядит как ваша дизайн-система, а не как iOS.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-5005)

### 18. Во что реально обходится внедрение Compose Multiplatform в тестах, размере бинаря и повседневном тулинге?

Общие Compose-UI-тесты действительно гоняются на всех таргетах, iOS-бинарь прибавляет примерно на размер Skia-фреймворка, а оставшийся разрыв в тулинге касается цикла сборки под iOS.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-5006)

### 19. У вас работающее SwiftUI-приложение. Как добавить один экран на Compose Multiplatform, не переписывая его?

Единицей внедрения служит один экран, обёрнутый в `ComposeUIViewController` и показанный как любой другой view controller.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65005)

### 20. Состояние общего экрана переживает поворот на Android, но обнуляется каждый раз, когда SwiftUI показывает Compose-экран. Где это состояние на самом деле живёт?

`ViewModel` живёт ровно столько, сколько живёт создавший её `ViewModelStoreOwner`, а на iOS этим владельцем выступает `ComposeUIViewController`, который строит ваш Swift-код: пересоздали контроллер, получили новый store, `onCleared()` у старого и чистое состояние.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65011)

### 21. Один и тот же общий экран плавно скроллится на Android и дёргается на iOS. Как к этому подступиться?

Начните с того, что исключите обычные причины Compose: чаще всего проблема оказывается вовсе не iOS-специфичной.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65004)

### 22. Память растёт каждый раз, когда пользователь открывает и закрывает один Compose-экран в iOS-приложении, а Instruments никаких утечек не показывает. Что происходит?

Цикл ссылок между Kotlin и Swift не виден ни одному сборщику: GC Kotlin/Native не видит ссылок ARC, а ARC не видит ссылок Kotlin, поэтому Leaks молчит, а экран не освобождается.

[Полный ответ →](https://irbisa.com/ru/topic/compose-multiplatform/#q-65014)
