# Views, Layouts & RecyclerView interview questions

Layouts, ConstraintLayout, ViewBinding, custom views, measure/layout/draw, RecyclerView, DiffUtil. Middle · 26 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-views-recyclerview/)** · [All Android topics](../README.md#all-topics)

### 1. What is the difference between `View.VISIBLE`, `View.INVISIBLE` and `View.GONE`?

`INVISIBLE` hides the view but keeps its space in the layout; `GONE` hides it and removes it from the layout, so its neighbours move into the freed space. Neither draws or receives touches.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/what-is-the-difference-between-view-visible-view-invisible-and-view-gone/)

### 2. What is the difference between `px`, `dp` and `sp`, and which one goes where?

`px` is a physical pixel, `dp` is a density-independent pixel that has the same physical size on every screen, and `sp` is a `dp` that also scales with the user's font-size setting. Text sizes go in `sp`, everything else in `dp`.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/what-is-the-difference-between-px-dp-and-sp/)

### 3. What is the difference between a style and a theme, and what does `?attr/colorPrimary` mean?

A style is a set of attribute values for one view; a theme is a set applied to an app, Activity or view subtree, and it also defines theme attributes such as `colorPrimary` that any view can look up with `?attr/`.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/what-is-the-difference-between-a-style-and-a-theme/)

### 4. What is the difference between ViewBinding, DataBinding and `findViewById`?

`findViewById` looks a view up at runtime and can return null or the wrong type; ViewBinding generates a class per layout with a typed field for every `android:id` (nullable only if the view is missing from some variants); DataBinding adds expressions and two-way binding in XML.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/what-is-the-difference-between-viewbinding-databinding-and-findviewbyid/)

### 5. How does `RecyclerView` work, and when are `onCreateViewHolder` and `onBindViewHolder` called?

RecyclerView creates only enough rows to fill the screen plus a few spare ones and reuses them while scrolling: `onCreateViewHolder` inflates a new row when no recycled row of that view type is available, and `onBindViewHolder` fills an existing row with the data for a position.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/how-does-recyclerview-work/)

### 6. What do `ItemDecoration`, `ItemTouchHelper` and `SnapHelper` add to a `RecyclerView`?

They keep list decoration and gestures out of the row layout: `ItemDecoration` adds spacing and dividers, `ItemTouchHelper` adds swipe-to-dismiss and drag-to-reorder, and `SnapHelper` makes a fling stop with an item aligned.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67812)

### 7. What problems does `ConstraintLayout` solve, and what do `0dp`, chains, guidelines and barriers do?

It builds a complex screen as one flat level instead of nested `LinearLayout`s and `RelativeLayout`s. That matters because weighted `LinearLayout` and `RelativeLayout` measure children twice, and the cost multiplies with every level of nesting.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/what-problems-does-constraintlayout-solve/)

### 8. How does layout inflation work, and what do `<include>`, `<merge>` and `ViewStub` change?

`LayoutInflater` walks the compiled XML on the main thread and creates a View object for every tag; `<include>` reuses another layout file, `<merge>` removes that file's extra root, and `ViewStub` postpones inflating a part of the screen until it is needed.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/how-does-layout-inflation-work/)

### 9. This Fragment keeps its binding in a `lateinit var` and LeakCanary reports a leak. What is wrong, and how do you fix it?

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

A Fragment outlives its view: after `onDestroyView` it stays on the back stack and its `binding` field keeps the dead view tree alive. Null the binding in `onDestroyView` and collect on `viewLifecycleOwner`, not `lifecycleScope`.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67802)

### 10. What is the lifecycle of a `View`, from creation to `onDetachedFromWindow`?

A View is constructed (from XML or code), attached to a window, goes through measure, layout and draw on every frame that needs it, and is finally detached. `onAttachedToWindow` and `onDetachedFromWindow` are where you start and stop anything the view owns.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/what-is-the-lifecycle-of-a-view-from-creation-to-ondetachedfromwindow/)

### 11. What are `Window`, `DecorView` and `ViewRootImpl`, and what does `setContentView()` actually do?

Each Activity owns a `Window` (a `PhoneWindow`) whose root view is the `DecorView`; `setContentView()` inflates your layout into its content frame, `android.R.id.content`. Nothing is drawn until the window is added to `WindowManager` after `onResume()`, which creates a `ViewRootImpl`.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67826)

### 12. Why is `view.width` 0 in `onCreate`, and how do you get the real size?

In `onCreate` the view tree is only inflated; measure and layout run later, in the first frame after the window is attached, so until then every size is 0. Wait for layout with `doOnLayout` instead of guessing.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/why-is-view-width-0-in-oncreate/)

### 13. How do `onMeasure`, `onLayout` and `onDraw` work in a custom View, and when do you call `invalidate()` vs `requestLayout()`?

The parent measures each child with a `MeasureSpec`, positions it with `layout()`, and then each view paints itself in `onDraw`. Call `invalidate()` when only the pixels change and `requestLayout()` when the size or position may change.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/how-do-onmeasure-onlayout-and-ondraw-work-in-a-custom-view/)

### 14. How do you add custom XML attributes to a View and make it keep its state across rotation?

Declare the attributes in `<declare-styleable>` and read them in the constructor with `obtainStyledAttributes`; for state, override `onSaveInstanceState` and `onRestoreInstanceState` with a `BaseSavedState` subclass. The view must have an `android:id`, or nothing is saved.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67806)

### 15. When would you use `SurfaceView` or `TextureView` instead of a normal View?

When frames are produced off the main thread at a high rate: video, camera preview, a game or a map renderer. `SurfaceView` gives the producer its own surface that the system composites; `TextureView` puts the frames into the normal view hierarchy as a GPU texture.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/when-would-you-use-surfaceview-or-textureview-instead-of-a-normal-view/)

### 16. Which animation APIs exist for Views, and why does animating `translationX` stay smooth when animating a height stutters?

Views are animated with property animators (`ValueAnimator`, `ObjectAnimator`, `view.animate()`), Transitions, `MotionLayout` and spring/fling animations. Only translation, scale, rotation and alpha skip measure and layout; animating `layoutParams.height` re-lays out the branch every frame.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/which-animation-apis-exist-for-views/)

### 17. What do `DiffUtil` and `ListAdapter` give you over `notifyDataSetChanged()`, and how do you update one view in one row?

`notifyDataSetChanged()` says "everything changed": every visible row is rebound, nothing animates and scroll anchoring is lost. `ListAdapter` runs `DiffUtil` between the old and new list on a background thread and dispatches exact insert, remove, move and change events.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/what-do-diffutil-and-listadapter-give-you-over-notifydatasetchanged/)

### 18. Find the bug: tapping the like button does not fill the heart until the row scrolls off-screen and back.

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

`toggleLike` copies the list but mutates the shared `Post` in place, so the list the adapter already holds changes too. `StateFlow` sees an equal list and does not emit, and the row shows the new state only on its next rebind.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67824)

### 19. After scrolling, rows in this list show the previous item's badge and the wrong photo. What is wrong in `onBindViewHolder`?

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

The holder is a recycled row that still shows whatever the previous item set, so bind must assign every view on every path. Here the badge is never hidden again, and the photo callback writes into a row that may already show another item.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67809)

### 20. Find the bug: after scrolling a to-do list, tasks you never touched turn checked or unchecked by themselves.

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

Bind assigns `isChecked` while the recycled row still holds the previous item's listener, and `setChecked` fires it synchronously. The previous task is saved with the new task's state, so scrolling silently rewrites data.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67825)

### 21. How do you show several view types in one `RecyclerView`, such as headers, ads and cards?

Return a different `getItemViewType` for each kind of row and create the matching ViewHolder in `onCreateViewHolder`. Put separate sections such as a header or a load-more footer into their own adapters joined by `ConcatAdapter`.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/how-do-you-show-several-view-types-in-one-recyclerview-such-as-headers-ads/)

### 22. A `RecyclerView` stutters while scrolling. What do you check, and in what order?

Measure first: a system trace in Perfetto or the Android Studio profiler shows which RecyclerView slices (`RV OnBindView`, `RV CreateView`, `RV OnLayout`) overflow the frame. Then go through the causes below in order.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/a-recyclerview-stutters-while-scrolling/)

### 23. How do `CoordinatorLayout` and a collapsing toolbar work together with a `RecyclerView`?

Children of `CoordinatorLayout` react to each other through `Behavior`s, and the list reports its scroll through nested scrolling, so `AppBarLayout` can consume it and collapse first. `RecyclerView` and `NestedScrollView` support that; a plain `ScrollView` does not.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67813)

### 24. How is a touch event dispatched through the View hierarchy, and how does a parent take a gesture away from a child?

A `MotionEvent` travels down through `dispatchTouchEvent`: each ViewGroup may claim it in `onInterceptTouchEvent`, otherwise it goes to the child under the finger, and unhandled events bubble back up through `onTouchEvent`. Whoever returns `true` for `ACTION_DOWN` gets the rest of the gesture.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/how-is-a-touch-event-dispatched-through-the-view-hierarchy/)

### 25. Why does this code crash when the button is tapped, but usually not when the same kind of line runs in `onCreate`?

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

Views are not thread-safe, and the check lives in `ViewRootImpl.checkThread()`, which runs only once the view is attached to a window. In `onCreate` there is no `ViewRootImpl` yet, so the write slips through by luck; after attach it throws `CalledFromWrongThreadException`.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67823)

### 26. After raising `targetSdk` to 35 or higher, the toolbar sits under the status bar and the keyboard covers the input. What changed, and how do you fix it?

Apps targeting SDK 35 run edge-to-edge on Android 15 whether they want to or not: the window extends under the status and navigation bars, `setStatusBarColor` is ignored, and every view at an edge must apply `WindowInsets` itself.

[Full answer →](https://irbisa.com/topic/android-views-recyclerview/#q-67816)
