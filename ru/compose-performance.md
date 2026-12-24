# Производительность и стабильность Compose: вопросы на собеседовании

Стабильность, пропуск рекомпозиции, фазы, ключи Lazy, Modifier.Node, метрики компилятора. Senior · 19 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/compose-performance/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что вы делаете по умолчанию, ещё до профайлера, чтобы экран на Compose работал быстро?

Делать композицию дешёвой и редкой: давать lazy-спискам `key` и `contentType`, кешировать тяжёлую работу через `remember`, читать быстро меняющееся состояние как можно позже и как можно ниже по дереву, а оценивать результат только на release-сборке.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/before-you-open-a-profiler-what-do-you-do-by-default-to-keep-a-compose-screen/)

### 2. Почему список на Compose дёргается в debug-сборке и плавно скроллится в release, и какую сборку профилировать вместо debug?

Debug-сборка запускает рантайм Compose без R8 и с выключенными оптимизациями ART, поэтому она может быть в разы медленнее того, что получают пользователи: jank, замеренный там, в release может вообще не существовать.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/why-does-a-compose-list-stutter-in-a-debug-build-and-scroll-smoothly-in-release/)

### 3. Что не так с этим composable и почему экран держит процессор занятым, хотя на нём ничего не меняется?

```kotlin
@Composable
fun Feed(posts: List<Post>) {
  var renders by remember { mutableIntStateOf(0) }
  Text("Rendered $renders times")
  LazyColumn {
    items(posts, key = { it.id }) { PostRow(it) }
  }
  renders++
}
```

`renders++` выполняет обратную запись (backwards write): она меняет состояние, которое уже прочитано выше в этой же композиции. Запись инвалидирует скоуп, на следующем кадре он рекомпозируется и снова увеличивает счётчик, и так `Feed` рекомпозируется каждый кадр бесконечно.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67920)

### 4. Найдите баг: пока баннер сети выезжает, Layout Inspector показывает рекомпозицию `ChatScreen` на каждом кадре анимации.

```kotlin
@Composable
fun ChatScreen(messages: List<Message>, showBanner: Boolean) {
  val bannerOffset by animateDpAsState(
    targetValue = if (showBanner) 0.dp else (-64).dp,
    label = "banner",
  )
  Box(Modifier.fillMaxSize()) {
    MessageList(messages)
    NetworkBanner(Modifier.offset(y = bannerOffset).height(64.dp))
  }
}
```

`bannerOffset` читается в теле `ChatScreen` (контент `Box` выполняется inline), поэтому каждый кадр анимации инвалидирует композицию всего экрана. Перегрузка с лямбдой `offset { }` переносит чтение в фазу layout: на каждом кадре баннер только заново размещается, без рекомпозиции.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67922)

### 5. Найдите баг: список контактов не меняется, когда пользователь вводит текст в поле поиска.

```kotlin
@Composable
fun ContactList(contacts: List<Contact>, query: String) {
  // filtering is expensive, so cache it
  val visible by remember {
    derivedStateOf {
      contacts.filter { it.name.contains(query, ignoreCase = true) }
    }
  }
  LazyColumn {
    items(visible, key = { it.id }) { ContactRow(it) }
  }
}
```

`remember` без ключей выполняет свой блок один раз, а `derivedStateOf` пересчитывается только при изменении snapshot-состояния, прочитанного внутри. `contacts` и `query` являются обычными параметрами, захваченными при первой композиции, поэтому список навсегда остаётся отфильтрован по первому запросу.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67923)

### 6. Что именно контролируют `key` и `contentType` в `LazyColumn` и что идёт не так при быстром скролле, если `contentType` не задан?

`key` отвечает за идентичность, а `contentType` отвечает за переиспользование: без него любая строка подходит под любой освободившийся слот, так что слот из-под текстовой строки достанется строке с фото, и рантайм выбросит всё поддерево вместо того, чтобы обновить его.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/what-do-key-and-contenttype-each-control-in-a-lazycolumn/)

### 7. Layout Inspector показывает 300 рекомпозиций у шапки, содержимое которой никогда не меняется. Как читать это число и дойти от него до чтения состояния?

Счётчик рекомпозиций показывает, сколько раз restart scope реально перезапустился, и 300 у статичной шапки означают, что её инвалидировали 300 раз; соседняя колонка Skips говорит, удалось ли рантайму пропустить тело.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/the-layout-inspector-shows-300-recompositions-on-a-header-whose-content-never/)

### 8. Экран ленты перекомпонуется гораздо чаще, чем должен. Как заставить сам Compose-компилятор назвать виновный параметр?

Включите отчёты и метрики компилятора в блоке `composeCompiler`, соберите тот вариант, который выпускаете, и откройте `<module>-composables.txt`: там каждый composable напечатан с заголовком `restartable`/`skippable`, а каждый параметр помечен как `stable` или `unstable`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/your-feed-screen-recomposes-far-more-than-it-should/)

### 9. Что делает тип стабильным в Compose и что на самом деле обещают `@Stable` и `@Immutable`?

Тип стабилен, когда Compose может доверять `equals` в вопросе «изменился ли он», а любое изменение публичного свойства сообщается через snapshot-состояние; `@Immutable` обещает, что не меняется ничего, а `@Stable` обещает, что изменения идут через snapshot-состояние.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/what-makes-a-type-stable-in-compose/)

### 10. Strong skipping включён по умолчанию с Compose-компилятора из Kotlin 2.0.20. Что он изменил и что по-прежнему не чинит?

Strong skipping делает пропускаемым любой restartable-composable: нестабильные параметры сравниваются по идентичности ссылки вместо полного отказа от пропуска, а лямбды мемоизируются автоматически.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/strong-skipping-has-been-the-default-since-the-compose-compiler-shipped/)

### 11. `progress` меняется каждый кадр. Почему `Controls` тоже рекомпозируется каждый кадр и как это исправить, не получив устаревший колбэк?

```kotlin
@Composable
fun Player(progress: Float, onSeek: (Float) -> Unit) {
  Text("At ${progress.toInt()} s")
  Controls(onSkip = { onSeek(progress + 10f) })
}
```

Strong skipping мемоизирует лямбду, но с ключом по тому, что она захватывает: `progress` каждый кадр новый, значит, и лямбда каждый кадр новая, и `Controls` видит изменившийся параметр. Захватывайте держатель `State` вместо значения и читайте значение в момент вызова лямбды.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67909)

### 12. Что плагин Compose-компилятора делает с `@Composable`-функцией и что такое `$composer`, `$changed`, группы и slot table?

Он переписывает каждый composable в обычный код со скрытыми `$composer` и битовой маской `$changed`, оборачивает тело в группы slot table и добавляет логику пропуска и перезапуска; так Compose запоминает значения по позиции.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/what-does-the-compose-compiler-plugin-do-to-a-composable-function/)

### 13. Когда `wide` переключается (складной телефон раскладывается, меняется размер окна), `Column` меняется на `Row`, и видеоплеер начинает с нуля. Как перенести поддерево к новому родителю, не потеряв состояние?

Состояние в Compose определяется позицией в композиции, поэтому вызов того же composable из другого места вызова создаёт другую группу: старая уничтожается, новая строится с нуля. Перемещать группу, а не пересоздавать, умеет `movableContentOf`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67910)

### 14. Ваш собственный `Modifier.pulsingBorder()` написан через `composed { }`. Чего это стоит и что изменится, если переписать его на `Modifier.Node`?

Модификатор на `composed { }` представляет собой composable, который выполняется на каждое место применения при каждой композиции, а поскольку два экземпляра `composed` никогда не равны, он вдобавок ломает сравнение, которым цепочка модификаторов могла бы пропустить работу.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67911)

### 15. Кто-то поставил `BoxWithConstraints` внутрь каждого элемента `LazyColumn`, и скролл стал хуже. Чего на самом деле стоит субкомпозиция и что надо было использовать?

`BoxWithConstraints` построен на `SubcomposeLayout`: он переносит композицию своих детей в проход измерения, поэтому каждая строка теперь композируется во время layout, при каждом измерении, а не один раз при композиции.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67912)

### 16. Отчёт компилятора говорит, что строка ленты не skippable из-за модели из стороннего SDK. Какие есть варианты и чего стоит каждый?

Есть три реальных варианта: объявить класс стабильным в stability configuration file, отобразить его в собственный тип или подключить Compose-компилятор к модулю, который его производит. Только отображение в собственный тип не требует ни непроверяемого обещания, ни контроля над модулем SDK.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67913)

### 17. Свежеустановленная сборка лагает на первом скролле списка на Compose и идеально гладкая на всех последующих. Что делает рантайм и что это реально чинит?

На первом проходе всё холодное: ART интерпретирует код, который никогда не компилировался, классы загружаются на потоке кадра, а slot table, узлы layout и кеши строятся с нуля. Baseline Profile чинит часть с кодом; для остального нужно меньше разных раскладок элемента.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/a-freshly-installed-build-janks-through-the-first-scroll-of-a-compose-list/)

### 18. Счётчики рекомпозиций чистые, но кадры всё равно опаздывают, а время висит на RenderThread. Где Compose-интерфейс обычно жжёт время GPU?

Ищите offscreen-буферы и fill rate: alpha или blur, заставляющие рендерер выделить слой, тени и непрямоугольные обрезки, а также наслоенные непрозрачные фоны, которые красят одни и те же пиксели по несколько раз.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/#q-67916)

### 19. Как не дать регрессии производительности Compose попасть в main и что делает число со скролла достаточно стабильным, чтобы валить на нём pull request?

Ставьте два разных по характеру гейта: полностью детерминированный дифф метрик компилятора, отрабатывающий за секунды на каждом PR, и Macrobenchmark-скролл на одном фиксированном устройстве, который что-то значит только тогда, когда вы обуздали шум.

[Полный ответ →](https://irbisa.com/ru/topic/compose-performance/how-do-you-stop-a-compose-performance-regression-from-merging/)
