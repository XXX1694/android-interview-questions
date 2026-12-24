# View, разметка и RecyclerView: вопросы на собеседовании

Разметка, ConstraintLayout, ViewBinding, свои View, measure/layout/draw, RecyclerView, DiffUtil. Middle · 26 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-views-recyclerview/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Чем отличаются `View.VISIBLE`, `View.INVISIBLE` и `View.GONE`?

`INVISIBLE` прячет view, но оставляет за ней место в разметке; `GONE` прячет её и убирает из разметки, так что соседи занимают освободившееся место. В обоих случаях view не рисуется и не получает касаний.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/what-is-the-difference-between-view-visible-view-invisible-and-view-gone/)

### 2. Чем отличаются `px`, `dp` и `sp`, и что где использовать?

`px` обозначает физический пиксель, `dp` обозначает независимый от плотности пиксель, который имеет один и тот же физический размер на любом экране, а `sp` работает как `dp`, который ещё и масштабируется вместе с настройкой размера шрифта. Размеры текста задаются в `sp`, а всё остальное в `dp`.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/what-is-the-difference-between-px-dp-and-sp/)

### 3. Чем стиль отличается от темы, и что означает `?attr/colorPrimary`?

Стиль представляет собой набор значений атрибутов для одной view; тема является набором, применённым к приложению, Activity или поддереву view, и она же задаёт атрибуты темы вроде `colorPrimary`, которые любая view может найти через `?attr/`.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/what-is-the-difference-between-a-style-and-a-theme/)

### 4. Чем отличаются ViewBinding, DataBinding и `findViewById`?

`findViewById` ищет view в рантайме и может вернуть null или не тот тип; ViewBinding генерирует на каждую разметку класс с типизированным полем для каждого `android:id` (nullable, только если view есть не во всех вариантах); DataBinding добавляет выражения и двустороннее связывание в XML.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/what-is-the-difference-between-viewbinding-databinding-and-findviewbyid/)

### 5. Как работает `RecyclerView`, и когда вызываются `onCreateViewHolder` и `onBindViewHolder`?

RecyclerView создаёт ровно столько строк, сколько нужно для экрана, плюс несколько запасных, и переиспользует их при скролле: `onCreateViewHolder` инфлейтит новую строку, только когда в пуле нет свободной строки этого view type, а `onBindViewHolder` заполняет строку данными для позиции.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/how-does-recyclerview-work/)

### 6. Что добавляют `RecyclerView` классы `ItemDecoration`, `ItemTouchHelper` и `SnapHelper`?

Они выносят оформление и жесты списка из разметки строки: `ItemDecoration` добавляет отступы и разделители, `ItemTouchHelper` добавляет смахивание для удаления и перетаскивание для сортировки, а `SnapHelper` останавливает флинг так, чтобы элемент был выровнен.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67812)

### 7. Какие проблемы решает `ConstraintLayout`, и что делают `0dp`, цепочки, guideline и barrier?

Он позволяет собрать сложный экран одним плоским уровнем вместо вложенных `LinearLayout` и `RelativeLayout`. Это важно, потому что `LinearLayout` с весами и `RelativeLayout` измеряют детей дважды, и стоимость умножается на каждом уровне вложенности.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/what-problems-does-constraintlayout-solve/)

### 8. Как работает инфлейт разметки, и что меняют `<include>`, `<merge>` и `ViewStub`?

`LayoutInflater` проходит по скомпилированному XML на главном потоке и создаёт объект View для каждого тега; `<include>` переиспользует другой файл разметки, `<merge>` убирает лишний корень этого файла, а `ViewStub` откладывает инфлейт части экрана до момента, когда она понадобится.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/how-does-layout-inflation-work/)

### 9. Этот Fragment держит binding в `lateinit var`, и LeakCanary сообщает об утечке. Что не так и как это исправить?

```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {
  private lateinit var binding: FragmentProfileBinding

  override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    binding = FragmentProfileBinding.bind(view)
    lifecycleScope.launch {
      viewModel.state.collect { binding.title.text = it.title }
    }
  }
}
```

Fragment живёт дольше своей view: после `onDestroyView` он остаётся в back stack, и поле `binding` удерживает мёртвое дерево view. Обнуляйте binding в `onDestroyView` и подписывайтесь через `viewLifecycleOwner`, а не `lifecycleScope`.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67802)

### 10. Какой жизненный цикл у `View`, от создания до `onDetachedFromWindow`?

View создаётся (из XML или в коде), присоединяется к окну, проходит measure, layout и draw в каждом кадре, где это нужно, и в конце отсоединяется. `onAttachedToWindow` и `onDetachedFromWindow` служат местами, где стоит запускать и останавливать всё, чем владеет view.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/what-is-the-lifecycle-of-a-view-from-creation-to-ondetachedfromwindow/)

### 11. Что такое `Window`, `DecorView` и `ViewRootImpl` и что на самом деле делает `setContentView()`?

У каждой Activity есть `Window` (`PhoneWindow`) с корневой view `DecorView`; `setContentView()` инфлейтит вашу разметку в её контентный контейнер, `android.R.id.content`. Ничего не рисуется, пока окно не добавят в `WindowManager` после `onResume()`: в этот момент создаётся `ViewRootImpl`.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67826)

### 12. Почему `view.width` равен 0 в `onCreate`, и как получить настоящий размер?

В `onCreate` дерево view только заинфлейчено; measure и layout выполняются позже, в первом кадре после присоединения окна, так что до этого любой размер равен 0. Дождитесь раскладки через `doOnLayout`, а не угадывайте.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/why-is-view-width-0-in-oncreate/)

### 13. Как работают `onMeasure`, `onLayout` и `onDraw` в кастомной View, и когда вызывать `invalidate()`, а когда `requestLayout()`?

Родитель измеряет каждого ребёнка с помощью `MeasureSpec`, расставляет его через `layout()`, а затем каждая view рисует себя в `onDraw`. `invalidate()` вызывают, когда меняются только пиксели, а `requestLayout()` вызывают, когда может измениться размер или положение.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/how-do-onmeasure-onlayout-and-ondraw-work-in-a-custom-view/)

### 14. Как добавить View собственные XML-атрибуты и сделать так, чтобы она сохраняла состояние при повороте?

Объявите атрибуты в `<declare-styleable>` и прочитайте их в конструкторе через `obtainStyledAttributes`; для состояния переопределите `onSaveInstanceState` и `onRestoreInstanceState` с подклассом `BaseSavedState`. У view должен быть `android:id`, иначе ничего не сохранится.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67806)

### 15. Когда стоит использовать `SurfaceView` или `TextureView` вместо обычной View?

Когда кадры производятся вне главного потока и с высокой частотой: видео, превью камеры, игра или рендерер карты. `SurfaceView` даёт производителю собственную поверхность, которую компонует система; `TextureView` встраивает кадры в обычную иерархию view как GPU-текстуру.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/when-would-you-use-surfaceview-or-textureview-instead-of-a-normal-view/)

### 16. Какие API анимации есть у View, и почему анимация `translationX` плавная, а анимация высоты дёргается?

View анимируют через property-аниматоры (`ValueAnimator`, `ObjectAnimator`, `view.animate()`), Transitions, `MotionLayout` и spring/fling-анимации. Measure и layout пропускают только translation, scale, rotation и alpha; анимация `layoutParams.height` перекладывает ветку в каждом кадре.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/which-animation-apis-exist-for-views/)

### 17. Что дают `DiffUtil` и `ListAdapter` по сравнению с `notifyDataSetChanged()`, и как обновить одну view в одной строке?

`notifyDataSetChanged()` говорит «изменилось всё»: каждая видимая строка биндится заново, ничего не анимируется, позиция скролла теряется. `ListAdapter` запускает `DiffUtil` между старым и новым списком в фоне и отправляет точные события вставки, удаления, перемещения и изменения.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/what-do-diffutil-and-listadapter-give-you-over-notifydatasetchanged/)

### 18. Найдите баг: после нажатия на лайк сердечко не закрашивается, пока строка не уйдёт за экран и не вернётся.

```kotlin
data class Post(val id: Long, val text: String, var liked: Boolean)

object PostDiff : DiffUtil.ItemCallback<Post>() {
  override fun areItemsTheSame(old: Post, new: Post) = old.id == new.id
  override fun areContentsTheSame(old: Post, new: Post) = old == new
}

class FeedViewModel : ViewModel() {
  private val _posts = MutableStateFlow<List<Post>>(emptyList())
  val posts: StateFlow<List<Post>> = _posts // the Fragment calls adapter.submitList(it)
  fun toggleLike(id: Long) {
    val copy = _posts.value.toMutableList()
    copy.first { it.id == id }.apply { liked = !liked }
    _posts.value = copy
  }
}
```

`toggleLike` копирует список, но меняет общий `Post` на месте, поэтому меняется и список, который уже лежит в адаптере. `StateFlow` видит равный список и ничего не эмитит, а строка показывает новое состояние только при следующем ребинде.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67824)

### 19. После скролла строки этого списка показывают бейдж предыдущего элемента и чужое фото. Что не так в `onBindViewHolder`?

```kotlin
override fun onBindViewHolder(holder: Holder, position: Int) {
  val item = items[position]
  holder.binding.title.text = item.title
  if (item.isUrgent) {
    holder.binding.badge.visibility = View.VISIBLE
  }
  holder.binding.root.setOnClickListener { onClick(items[position]) }
  imageLoader.load(item.photoUrl) { bitmap ->
    holder.binding.photo.setImageBitmap(bitmap)
  }
}
```

Holder представляет собой переиспользованную строку, на которой всё ещё видно то, что выставил предыдущий элемент, поэтому bind обязан задавать каждую view на каждой ветке. Здесь бейдж больше никогда не прячется, а колбэк с фото пишет в строку, которая, возможно, уже показывает другой элемент.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67809)

### 20. Найдите баг: после прокрутки списка задач те, которых вы не касались, сами становятся отмеченными или снимаются.

```kotlin
class TaskAdapter(
  private val onToggle: (Task, Boolean) -> Unit,
) : ListAdapter<Task, TaskAdapter.Holder>(TaskDiff) {

  class Holder(val binding: ItemTaskBinding) : RecyclerView.ViewHolder(binding.root)

  override fun onCreateViewHolder(parent: ViewGroup, viewType: Int) =
    Holder(ItemTaskBinding.inflate(LayoutInflater.from(parent.context), parent, false))

  override fun onBindViewHolder(holder: Holder, position: Int) {
    val task = getItem(position)
    holder.binding.title.text = task.title
    holder.binding.done.isChecked = task.done
    holder.binding.done.setOnCheckedChangeListener { _, checked -> onToggle(task, checked) }
  }
}
```

Bind присваивает `isChecked`, пока на переиспользованной строке ещё висит листенер предыдущего элемента, а `setChecked` вызывает его синхронно. Предыдущая задача сохраняется с состоянием новой, и скролл незаметно переписывает данные.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67825)

### 21. Как показать в одном `RecyclerView` несколько типов строк: заголовки, рекламу и карточки?

Возвращайте свой `getItemViewType` для каждого вида строки и создавайте соответствующий ViewHolder в `onCreateViewHolder`. Отдельные секции вроде шапки или футера «загрузить ещё» выносите в собственные адаптеры, объединённые `ConcatAdapter`.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/how-do-you-show-several-view-types-in-one-recyclerview-such-as-headers-ads/)

### 22. `RecyclerView` дёргается при скролле. Что проверять и в каком порядке?

Сначала измерьте: трасса в Perfetto или профайлер Android Studio покажет, какие слайсы RecyclerView (`RV OnBindView`, `RV CreateView`, `RV OnLayout`) не укладываются в кадр. Затем идите по причинам ниже по порядку.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/a-recyclerview-stutters-while-scrolling/)

### 23. Как `CoordinatorLayout` и сворачивающийся тулбар работают вместе с `RecyclerView`?

Дети `CoordinatorLayout` реагируют друг на друга через `Behavior`, а список сообщает о своём скролле через nested scrolling, поэтому `AppBarLayout` может поглотить скролл и свернуться первым. `RecyclerView` и `NestedScrollView` это поддерживают; обычный `ScrollView` не поддерживает.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67813)

### 24. Как touch-событие проходит по иерархии View, и как родитель забирает жест у ребёнка?

`MotionEvent` спускается через `dispatchTouchEvent`: каждая ViewGroup может перехватить его в `onInterceptTouchEvent`, иначе оно уходит ребёнку под пальцем, а необработанные события всплывают обратно через `onTouchEvent`. Кто вернул `true` на `ACTION_DOWN`, тот получает весь остальной жест.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/how-is-a-touch-event-dispatched-through-the-view-hierarchy/)

### 25. Почему этот код падает при нажатии на кнопку, но обычно не падает, когда похожая строка выполняется в `onCreate`?

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
  super.onCreate(savedInstanceState)
  setContentView(binding.root)

  thread { binding.status.text = "Loading" }            // usually no crash

  binding.refresh.setOnClickListener {
    thread { binding.status.text = repository.load() }  // crashes
  }
}
```

View не потокобезопасны, а проверка живёт в `ViewRootImpl.checkThread()`, которая работает только после присоединения view к окну. В `onCreate` `ViewRootImpl` ещё нет, поэтому запись проскакивает по везению; после присоединения она бросает `CalledFromWrongThreadException`.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67823)

### 26. После повышения `targetSdk` до 35 и выше тулбар уехал под статус-бар, а клавиатура закрывает поле ввода. Что изменилось и как это исправить?

Приложения с targetSdk 35 на Android 15 работают в режиме edge-to-edge принудительно: окно заходит под статус-бар и панель навигации, `setStatusBarColor` игнорируется, и каждая view у края должна сама применять `WindowInsets`.

[Полный ответ →](https://irbisa.com/ru/topic/android-views-recyclerview/#q-67816)
