# Анимации и жесты в Compose: вопросы на собеседовании

animate*AsState, Transition, AnimatedContent, Animatable, pointerInput, drag, nestedScroll, Canvas. Middle · 24 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/compose-animation-gestures/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Как анимировать изменение размера composable, когда его содержимое растёт, например у раскрывающейся карточки?

Добавьте контейнеру `Modifier.animateContentSize()`: когда его измеренный размер меняется, он плавно анимируется от старого к новому вместо скачка.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69419)

### 2. Как анимировать появление и исчезновение composable и как настроить анимацию входа и выхода?

Оберните его в `AnimatedVisibility(visible = ...)`: он компонует содержимое, когда `visible` равно true, проигрывает `EnterTransition` при появлении и `ExitTransition` при исчезновении, а по окончании выхода убирает содержимое из композиции.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/how-do-you-animate-a-composable-appearing-and-disappearing/)

### 3. Как сделать бесконечно повторяющуюся анимацию, например пульсирующую точку или шиммер загрузки?

Создайте `rememberInfiniteTransition()` и анимируйте на нём значения через `animateFloat` или `animateColor` со спецификацией `infiniteRepeatable`; анимация стартует, когда попадает в композицию, и останавливается, когда из неё уходит.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69418)

### 4. Счётчик ниже анимируется, но и уходящий, и появляющийся текст показывают новое число. Что не так?

```kotlin
@Composable
fun Total(count: Int) {
  AnimatedContent(
    targetState = count,
    transitionSpec = {
      slideInVertically { it } togetherWith slideOutVertically { -it }
    },
    label = "total",
  ) {
    Text("Total: $count")
  }
}
```

Лямбда контента игнорирует свой параметр и читает захваченный `count`, поэтому уходящая копия тоже рекомпозируется с новым значением. Отображайте состояние, которое получает лямбда: `{ target -> Text("Total: $target") }`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69402)

### 5. Когда для обработки нажатий использовать `clickable`, `combinedClickable` или `pointerInput { detectTapGestures }`?

Для обычного нажатия подходит `clickable`, а если нужны ещё долгое нажатие или двойной тап, то `combinedClickable`; к `detectTapGestures` переходите, только когда тап не является «кликом», например когда важна позиция нажатия на графике.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69408)

### 6. Как рисовать произвольную графику в Compose и чем отличаются `Canvas`, `drawBehind` и `drawWithContent`?

Все три дают `DrawScope` с `drawCircle`, `drawLine`, `drawArc`, `drawPath` и прочими: `Canvas` служит самостоятельным пустым элементом, `drawBehind` рисует под существующим composable, а `drawWithContent` позволяет рисовать поверх его детей.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69417)

### 7. Чем отличаются `animate*AsState`, `updateTransition` и `Animatable` и когда что выбирать?

`animate*AsState` анимирует одно значение к цели; `updateTransition` ведёт несколько значений от одного состояния, чтобы они оставались синхронными; `Animatable` даёт императивное значение на корутинах, когда анимацией должен управлять жест или событие.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/what-is-the-difference-between-animate-asstate-updatetransition-and-animatable/)

### 8. Версии A и B анимируют одни и те же два `Animatable`. Сколько длится каждая и в каком порядке меняются значения?

```kotlin
val alpha = remember { Animatable(0f) }
val offsetY = remember { Animatable(40f) }

// version A
LaunchedEffect(Unit) {
  alpha.animateTo(1f, tween(300))
  offsetY.animateTo(0f, tween(300))
}

// version B
LaunchedEffect(Unit) {
  launch { alpha.animateTo(1f, tween(300)) }
  launch { offsetY.animateTo(0f, tween(300)) }
}
```

A выполняет их друг за другом (сначала `alpha`, затем `offsetY`) и длится 600 мс, потому что `animateTo` является suspend-функцией, которая возвращается только по окончании анимации. B запускает их одновременно и укладывается в 300 мс, потому что каждый `launch` стартует свою дочернюю корутину.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69420)

### 9. Найдите баг: при каждом изменении `progress` эта полоска падает до нуля и заполняется заново, вместо того чтобы продолжить с текущей ширины.

```kotlin
@Composable
fun ProgressBar(progress: Float, modifier: Modifier = Modifier) {
  val animated = Animatable(0f)
  LaunchedEffect(progress) {
    animated.animateTo(progress, animationSpec = tween(500))
  }
  Box(
    modifier
      .fillMaxWidth()
      .height(8.dp)
      .drawBehind {
        drawRect(Color(0xFF3D7BFF), size = size.copy(width = size.width * animated.value))
      }
  )
}
```

`Animatable(0f)` создаётся в теле composable без `remember`, поэтому каждая рекомпозиция строит новый экземпляр со значением 0; перезапущенный `LaunchedEffect` анимирует уже его с нуля, а прежнее значение теряется.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69423)

### 10. Когда выбирать `spring`, `tween` или `keyframes` как спецификацию анимации и зачем нужен `visibilityThreshold`?

`spring` подходит для движения, которое могут прервать или которое следует за жестом: он переносит текущую скорость в новую цель; `tween` берут, когда дизайнер задал точную длительность и кривую; `keyframes` нужен для многошагового движения, например с перелётом.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69405)

### 11. Как анимировать добавление, удаление и перестановку элементов в `LazyColumn`?

Добавьте `Modifier.animateItem()` на корень каждого элемента и задайте стабильные `key`; тогда новые элементы проявляются, удалённые исчезают, а переставленные плавно едут на новое место.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69403)

### 12. Как работают shared element transitions в Compose и как подключить их к Navigation Compose?

Оберните оба экрана в один `SharedTransitionLayout`, пометьте совпадающие элементы `Modifier.sharedElement` с одинаковым ключом и передайте каждому `AnimatedVisibilityScope` перехода, который меняет экраны; в `NavHost` это receiver лямбды `composable { }`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69404)

### 13. Как Compose учитывает системную настройку «Удалить анимации» и что всё равно нужно обработать самому?

Compose масштабирует анимации по системному коэффициенту длительности анимаций, поэтому при 0 анимация, запущенная из композиции, сразу перескакивает в конец; самим нужно обработать зацикленное движение и анимации, которые управляются извне композиции.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69416)

### 14. Что делает `Modifier.graphicsLayer` и почему через него лучше всего анимировать прозрачность, масштаб и поворот?

`graphicsLayer` рисует composable в отдельный слой рендеринга со свойствами трансформации (`alpha`, `scaleX/Y`, `rotationZ`, `translationX/Y`, `shadowElevation`, `clip`); их изменение перерисовывает слой без рекомпозиции и повторного измерения контента.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69412)

### 15. Как написать собственный жест через `Modifier.pointerInput` и за что отвечают его ключи?

`pointerInput(key) { }` запускает suspend-блок, в котором вы ждёте события указателя (через хелперы вроде `detectDragGestures` или вручную через `awaitEachGesture` и `awaitFirstDown`); блок перезапускается только при смене ключа.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69407)

### 16. Найдите баг: при перетаскивании этот чип убегает вперёд пальца, и разрыв растёт тем больше, чем дальше тянуть.

```kotlin
@Composable
fun DraggableChip(label: String) {
  var offsetX by remember { mutableFloatStateOf(0f) }
  Text(
    text = label,
    modifier = Modifier
      .offset(x = offsetX.dp)
      .pointerInput(Unit) {
        detectHorizontalDragGestures { change, dragAmount ->
          change.consume()
          offsetX += dragAmount
        }
      }
  )
}
```

Смещения жеста приходят в пикселях, а `offsetX.dp` считает накопленную сумму пикселей в dp, поэтому чип сдвигается в `density` раз дальше пальца (в 2,75 раза на типичном телефоне с 440 dpi); правильно это выглядит только на экране с плотностью 1,0.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69424)

### 17. Ручка перетаскивания на `detectDragGestures` внутри строки `LazyColumn` блокирует прокрутку списка. Как Compose решает, какой жест побеждает?

Жест принадлежит первому узлу, который вызвал `consume()` для изменения указателя. `detectDragGestures` забирает перетаскивание в любом направлении, как только пройден touch slop, и поэтому крадёт у списка вертикальные свайпы; исправляется детектором с фиксированной ориентацией.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69411)

### 18. Как реализовать pinch-to-zoom и перемещение картинки в Compose?

Используйте `Modifier.transformable` с `rememberTransformableState` или `detectTransformGestures` внутри `pointerInput`; оба на каждое событие отдают изменения масштаба, сдвига и поворота, которые вы накапливаете в стейте и применяете через `graphicsLayer`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69421)

### 19. Как сделать строку со свайпом для удаления или любой перетаскиваемый элемент, который защёлкивается в фиксированных позициях?

Для стандартного случая берите `SwipeToDismissBox` из Material 3; для своих точек фиксации используйте `AnchoredDraggableState` с `DraggableAnchors` и `Modifier.anchoredDraggable`, а сдвигать контент по его смещению нужно самим.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69409)

### 20. Ваша отрисовка создаёт `Path` и `Brush` на каждом кадре внутри `drawBehind`. Что меняет `drawWithCache`?

`drawWithCache` делит отрисовку на две части: внешний блок выполняется только при смене размера или прочитанного в нём стейта, а возвращаемый им блок `onDrawBehind` или `onDrawWithContent` выполняется на каждом кадре, поэтому дорогие объекты создаются один раз и переиспользуются.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69413)

### 21. Как сделать, чтобы перетаскиваемый элемент после отпускания продолжал двигаться со скоростью пальца, и что для этого нужно `Animatable` во время и после жеста?

Во время перетаскивания делайте `snapTo` в позицию пальца, чтобы ничего не анимировалось; при отпускании передайте измеренную скорость в `animateDecay`, чтобы элемент катился по инерции, или в `animateTo(target, initialVelocity = v)`, чтобы пружиной вернуться в точку покоя, не потеряв бросок.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69406)

### 22. Как работает вложенная прокрутка (nested scroll) в Compose и как сделать сворачивающийся заголовок через `NestedScrollConnection`?

Дельта прокрутки сначала идёт в `onPreScroll` родителей, начиная с внешнего, затем в прокручиваемый дочерний элемент, а остаток возвращается через `onPostScroll`; сворачивающийся заголовок сжимается в pre-scroll и разворачивается в post-scroll, когда список уже наверху.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69410)

### 23. Как анимировать изменение раскладки, при котором элементы переезжают на новые позиции, например переключение списка в сетку из двух колонок?

Оставьте один лейаут, у которого меняются параметры, оберните его в `LookaheadScope` и повесьте на каждый элемент `Modifier.animateBounds(lookaheadScope)`: lookahead-проход вычисляет, куда едет каждый элемент, и тот анимирует размер и позицию к этой цели.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69415)

### 24. Как размыть composable или применить собственный шейдер и что показывать на версиях Android, где это недоступно?

`Modifier.blur` работает только на Android 12 (API 31) и новее, а AGSL `RuntimeShader` работает только на Android 13 (API 33); ниже размытие молча ничего не делает, поэтому сначала спроектируйте запасной вариант (градиент или полупрозрачную подложку), а эффект добавляйте поверх.

[Полный ответ →](https://irbisa.com/ru/topic/compose-animation-gestures/#q-69414)
