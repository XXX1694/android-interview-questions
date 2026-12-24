# Доступность и локализация в Android: вопросы на собеседовании

TalkBack, contentDescription, semantics в Compose, plurals, язык приложения, RTL, масштаб шрифта. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-accessibility-localization/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что входит в доступность Android-приложения?

Доступность означает, что любую задачу в приложении можно выполнить, не видя экрана, без точных касаний и при крупном шрифте: подписанные контролы, понятный порядок фокуса, зоны касания 48dp, достаточный контраст и масштабируемый текст.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/what-does-making-an-android-app-accessible-involve/)

### 2. Что такое `contentDescription` и как подписать кнопку-иконку в Compose и во View?

`contentDescription` задаёт текст, который TalkBack читает для элемента без видимого текста. Кнопке-иконке нужна одна короткая строка из ресурсов, называющая действие: на `Icon` в Compose или `android:contentDescription` на `ImageButton`.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/what-is-contentdescription-and-how-do-you-label-an-icon-only-button-in-compose/)

### 3. Как локализовать Android-приложение и что в нём должно быть с самого начала, чтобы его можно было перевести?

Все строки, которые видит пользователь, держите в `res/values/strings.xml`, переводы кладите в папки `values-<язык>`, а грамматику отдайте ресурсам: позиционные плейсхолдеры, `<plurals>`, разметка через `start`/`end`, форматирование с учётом локали и поддержка per-app language.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/how-do-you-localize-an-android-app/)

### 4. Как скрыть от TalkBack декоративный элемент или целое поддерево в Compose и во View?

Декор помечается `contentDescription = null` в Compose или `importantForAccessibility="no"` во View; целое поддерево убирается через `Modifier.clearAndSetSemantics { }` или `noHideDescendants`. Скрывать стоит только то, о чём нечего сказать; дубли обычно решаются группировкой.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69102)

### 5. Каким должен быть минимальный размер зоны касания и контраст в Android UI и как получить 48dp, не перерисовывая иконку?

Дайте каждому контролу зону касания 48x48dp с 8dp между зонами и держите контраст основного текста не ниже 4.5:1: зона вырастает вокруг иконки 24dp без перерисовки, а контраст зависит от реальных цветов за пикселем.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69108)

### 6. Что в Compose меняют в речи TalkBack `mergeDescendants`, `clearAndSetSemantics`, `stateDescription` и `role`?

`mergeDescendants` превращает поддерево в одну остановку фокуса, `clearAndSetSemantics` целиком его заменяет, `stateDescription` переименовывает произносимое состояние («Подписан» вместо «вкл.»), а `role` говорит, что это за контрол.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/in-compose-what-do-mergedescendants-clearandsetsemantics-statedescription/)

### 7. Что TalkBack озвучит для этой строки настроек и как это исправить?

```kotlin
@Composable
fun WifiRow(checked: Boolean, onToggle: (Boolean) -> Unit) {
  Row(
    Modifier
      .fillMaxWidth()
      .clickable { onToggle(!checked) }
      .padding(16.dp),
    verticalAlignment = Alignment.CenterVertically,
  ) {
    Text("Wi-Fi", Modifier.weight(1f))
    Switch(checked = checked, onCheckedChange = onToggle)
  }
}
```

TalkBack делает две остановки: строка («Wi-Fi», без состояния) и `Switch` («Вкл., переключатель», без метки). Сделайте всю строку одним `toggleable`-контролом с `Role.Switch` и передайте в `Switch` `onCheckedChange = null`.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69119)

### 8. Как сделать удаление свайпом и перетаскивание доступными для пользователей TalkBack и Switch Access?

Кастомные действия доступности: у каждой возможности, доступной только жестом, должно быть именованное действие на узле, и TalkBack покажет его в меню действий.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69105)

### 9. Как сообщить пользователю TalkBack об изменении, например о завершении загрузки, и почему `announceForAccessibility` объявлен устаревшим?

Используйте live region: узел сам озвучивается при изменении своего текста, а фокус не переезжает. В Android 16 `announceForAccessibility` и `TYPE_ANNOUNCEMENT` объявили устаревшими: они перебивают, не повторяются по запросу и по-разному ведут себя в разных службах.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69106)

### 10. Открывается самописная шторка фильтров, TalkBack продолжает читать список под ней, а после закрытия фокус прыгает наверх. Как это исправить?

Шторка не модальна в дереве узлов, и никто не возвращает фокус на кнопку, открывшую её: используйте настоящее модальное окно (`ModalBottomSheet`, `Dialog`) или скройте содержимое под ней, а при закрытии верните фокус на открывшую кнопку.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69107)

### 11. Почему размер текста задают в `sp` и что изменило нелинейное масштабирование шрифта в Android 14?

Настройке размера шрифта следует только текст в `sp`. С Android 14 масштаб доходит до 200% и стал нелинейным, так что контейнеры с текстом должны уметь расти, а пересчёт единиц должен идти через системную кривую.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69109)

### 12. Как тестировать доступность на Android и чего не видят Accessibility Scanner и автоматические проверки?

Автоматические проверки доказывают, что подпись, размер таргета и контраст существуют; понять, значит ли подпись хоть что-нибудь и можно ли довести сценарий до конца, способен только человек с включённым TalkBack.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69110)

### 13. Найдите баг: кнопка лайка работает от пальца, но когда пользователь TalkBack делает на ней двойное касание, ничего не происходит.

```kotlin
// Like button: shrinks while pressed, toggles the like on release
binding.likeButton.setOnTouchListener { view, event ->
  when (event.actionMasked) {
    MotionEvent.ACTION_DOWN -> view.animate().scaleX(0.85f).scaleY(0.85f)
    MotionEvent.ACTION_UP -> {
      view.animate().scaleX(1f).scaleY(1f)
      viewModel.toggleLike(post.id)
    }
    MotionEvent.ACTION_CANCEL -> view.animate().scaleX(1f).scaleY(1f)
  }
  true
}
```

Лайк переключается только внутри `OnTouchListener`, который поглощает все события, а TalkBack, Switch Access и клавиатура касаний не присылают: они вызывают `performClick()`, у которого нет click-листенера, поэтому для них кнопка ничего не делает.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69120)

### 14. Откуда TalkBack берёт дерево узлов и как открыть для него части графика, нарисованного на Canvas?

Узла не существует, пока служба доступности его не запросила: фреймворк собирает объекты `AccessibilityNodeInfo` по требованию из дерева View, а у всего, что вы нарисовали, а не разложили, узла нет, пока вы его не создадите.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69104)

### 15. Что не так с этими строковыми ресурсами, когда приложение выходит на русском, и как это исправить?

```xml
<!-- res/values/strings.xml -->
<string name="cart_count">%d items in cart</string>
<string name="moved">Moved %s to %s</string>

<!-- res/values-ru/strings.xml -->
<string name="cart_count">%d товаров в корзине</string>
<string name="moved">В папку %s перемещён файл %s</string>

<!-- call sites
  getString(R.string.cart_count, count)
  getString(R.string.moved, file.name, folder.name)
-->
```

`cart_count` должен быть ресурсом `<plurals>`: в русском разные формы слова для 1, 2–4 и 5+. А `moved` требует позиционных плейсхолдеров: два голых `%s` дают ошибку сборки aapt2, к тому же русская фраза ставит папку первой.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69111)

### 16. В `values/` у вас английский, есть `values-ru`; в списке языков пользователя украинский, затем русский. Какие строки он увидит и почему?

Русские. Начиная с API 24 у пользователя упорядоченный `LocaleList`, и Android проходит его целиком, прежде чем откатиться к `values/` без квалификатора, так что второй выбор пользователя побеждает ваш язык по умолчанию.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69112)

### 17. Как реализовать переключатель языка внутри приложения через per-app language на Android 13+ и на старых версиях?

Объявите поставляемые локали в `locales_config.xml` и меняйте язык только через `AppCompatDelegate.setApplicationLocales()`: на Android 13+ вызов уходит в системный `LocaleManager`, ниже 13 AppCompat сам сохраняет и применяет выбор.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69113)

### 18. Найдите баг: поиск мест рядом работает на телефонах с английским языком, но ничего не находит, если язык телефона русский или немецкий.

```kotlin
class PlacesRepository(private val http: HttpClient) {

  suspend fun nearby(lat: Double, lon: Double, radiusKm: Double): List<Place> {
    val url = "https://api.example.com/places?lat=%.6f&lon=%.6f&radius=%.1f"
      .format(lat, lon, radiusKm)
    return http.get(url).body()
  }
}
```

`.format` берёт локаль устройства по умолчанию, поэтому на телефоне с русским или немецким языком в URL уходит `lat=55,755800` с запятой, которую сервер не может распарсить, и поиск падает. Текст, который читает машина, нужно форматировать с `Locale.ROOT`.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69121)

### 19. Как поддержать языки с письмом справа налево и что Android не отзеркалит за вас?

С `android:supportsRtl="true"` фреймворк зеркалит атрибуты вёрстки и drawable с автозеркалированием, и это весь список: всё, что вы позиционировали абсолютно, нарисовали сами или положили как обычный направленный ассет, останется смотреть туда, куда вы его нарисовали.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69114)

### 20. Как форматировать даты, числа и валюты под локаль пользователя и что ломается с самописными паттернами и `toDouble()`?

Всегда идите через форматтер, знающий про локаль (`DateTimeFormatter.ofLocalizedDate`, `NumberFormat.getCurrencyInstance` с явной `Currency`, `NumberFormat.parse`), потому что написанные руками паттерны, вставленные вручную символы валют и `toDouble()` ломаются на других цифрах, разделителях и соглашениях.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69115)

### 21. Как выстроить процесс локализации, чтобы переводы, пришедшие за несколько дней до релиза, ничего не сломали?

Всё, кроме самих переводов, можно сделать заранее: псевдолокали доказывают, что вёрстка выживет, lint доказывает, что не осталось захардкоженных строк, а заморозка строк определяет, что именно получат переводчики.

[Полный ответ →](https://irbisa.com/ru/topic/android-accessibility-localization/#q-69116)
