# Вопросы на собеседовании по Android с ответами

[English version](README.md)

835 вопросов на собеседовании по Android, Kotlin и Jetpack Compose в 40 темах, от junior до senior, к каждому краткий ответ. Каждый вопрос ведёт к полному ответу и коду на **[irbisa.com](https://irbisa.com/ru/android/)**: там их можно тренировать с интервальным повторением, на mock-интервью на время и пройти пятиминутную диагностику, которая покажет слабые темы.

**По уровням:** [Junior Android](https://irbisa.com/ru/android/junior/) · [Middle Android](https://irbisa.com/ru/android/middle/) · [Senior Android](https://irbisa.com/ru/android/senior/)

## Содержание

- [Самые частые вопросы](#самые-частые-вопросы)
- [Все темы](#все-темы)
- [Тренировка](#тренировка)

## Самые частые вопросы

Вопросы по Android, которые чаще всего задают на реальных собеседованиях.

### 1. В чём разница между `val`, `var` и `const val` в Kotlin?

`val` объявляет ссылку только для чтения, присваиваемую один раз, `var` можно переприсвоить, а `const val` объявляет константу времени компиляции, значение которой компилятор подставляет в каждое место использования.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/what-is-the-difference-between-val-var-and-const-val-in-kotlin/) · [Основы Kotlin](ru/kotlin-basics.md)

### 2. Что такое `data class`, что для него генерирует компилятор и какие у него ограничения?

`data class` предназначен для хранения значений: по свойствам primary-конструктора компилятор генерирует `equals()`/`hashCode()`, `toString()`, `copy()` и `componentN()` для деструктуризации.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-oop/what-is-a-data-class-what-does-the-compiler-generate-for-it/) · [Kotlin: ООП и функциональщина](ru/kotlin-oop.md)

### 3. Что такое sealed-классы и sealed-интерфейсы и как они делают `when` исчерпывающим?

У sealed-класса или sealed-интерфейса закрытый набор прямых подтипов, известный на этапе компиляции, поэтому `when` по нему покрывает все случаи без `else`, а компилятор подсвечивает каждый такой `when` сразу, как только вы добавляете новый подтип.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-oop/what-are-sealed-classes-and-sealed-interfaces/) · [Kotlin: ООП и функциональщина](ru/kotlin-oop.md)

### 4. Назовите четыре принципа ООП. Чем перегрузка отличается от переопределения?

Четыре принципа: инкапсуляция, абстракция, наследование и полиморфизм; перегрузка (overloading) даёт одно имя с разными параметрами и выбирается при компиляции, а переопределение (overriding) заменяет метод в подклассе и выбирается во время выполнения по реальному типу.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-oop/what-are-the-four-oop-principles/) · [Kotlin: ООП и функциональщина](ru/kotlin-oop.md)

### 5. Чем отличаются scope-функции `let`, `run`, `with`, `apply` и `also`?

Все они выполняют блок над объектом и различаются двумя вещами: доступен ли объект внутри блока как `this` или как `it` и что возвращает вызов (сам объект или результат блока).

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-oop/what-is-the-difference-between-the-scope-functions-let-run-with-apply-and-also/) · [Kotlin: ООП и функциональщина](ru/kotlin-oop.md)

### 6. Чем отличаются `class`, `object` и `companion object` и потокобезопасен ли синглтон `object`?

`class` служит шаблоном, по которому создаётся сколько угодно экземпляров, `object` задаёт синглтон, который объявляется и создаётся за один шаг, а `companion object` описывает синглтон, привязанный к классу, в котором живёт то, что в Java было бы `static`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-oop/what-is-the-difference-between-class-object-and-companion-object/) · [Kotlin: ООП и функциональщина](ru/kotlin-oop.md)

### 7. Что такое Jetpack Compose и чем он отличается от View-системы?

Jetpack Compose представляет собой декларативный UI-тулкит Android: вы пишете Kotlin-функции с `@Composable`, которые описывают UI для текущего состояния, а Compose вызывает их заново, когда это состояние меняется.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-jetpack-compose/) · [Основы Jetpack Compose](ru/compose-fundamentals.md)

### 8. Что такое рекомпозиция, когда она происходит и как Compose решает, что перезапустить?

Рекомпозицией называют повторный вызов composable-функций, когда прочитанное ими состояние изменилось, чтобы UI соответствовал новому состоянию. Перезапускаются только скоупы, которые читали изменившееся состояние, а дочерние composable-функции с неизменными аргументами пропускаются.

[Полный ответ →](https://irbisa.com/ru/topic/compose-fundamentals/what-is-recomposition-when-does-it-happen/) · [Основы Jetpack Compose](ru/compose-fundamentals.md)

### 9. Какие четыре основных компонента есть у Android-приложения и почему `Application` к ним не относится?

Activity, Service, BroadcastReceiver и ContentProvider. Каждый объявляется в манифесте и служит точкой входа, через которую система сама может запустить ваше приложение; `Application` не точка входа, а объект на весь процесс, который создаётся раньше любого из них.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-are-the-four-main-android-app-components/) · [Основы Android](ru/android-fundamentals.md)

### 10. Расскажите о жизненном цикле Activity: почему `setContentView()` вызывают в `onCreate()` и когда `onDestroy()` приходит без `onPause()`/`onStop()`?

`onCreate → onStart → onResume` выводят Activity на экран, `onPause → onStop → onDestroy` убирают её. `onCreate` выполняется один раз на экземпляр, поэтому разовую настройку вроде `setContentView()` делают там. Activity-маршрутизатор, вызвавшая `finish()` в `onCreate`, сразу попадает в `onDestroy`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/walk-through-the-activity-lifecycle/) · [Основы Android](ru/android-fundamentals.md)

### 11. Что происходит с Activity при повороте экрана и где хранить состояние, чтобы оно пережило поворот: `ViewModel`, `onSaveInstanceState` или `rememberSaveable`?

Поворот означает смену конфигурации: Activity уничтожается и создаётся заново с новыми ресурсами, поэтому её поля теряются. `ViewModel` переживает пересоздание, а saved-state `Bundle` (`onSaveInstanceState`, `SavedStateHandle`, `rememberSaveable`) переживает ещё и смерть процесса.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-happens-to-an-activity-on-screen-rotation/) · [Основы Android](ru/android-fundamentals.md)

### 12. Что такое `Intent`: явный и неявный, как система находит обработчик неявного и как получить результат обратно?

`Intent` представляет собой сообщение с просьбой к системе запустить компонент. Явный интент называет конкретный класс; неявный называет действие и данные, и система ищет приложение, чей `<intent-filter>` им соответствует.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-an-intent/) · [Основы Android](ru/android-fundamentals.md)

### 13. Что такое Fragment, как его жизненный цикл связан с Activity-хостом и зачем ему отдельный `viewLifecycleOwner`?

Fragment представляет собой переиспользуемый кусок UI со своим жизненным циклом, живущий внутри Activity. Его состояние никогда не опережает состояние хоста, а его вью может быть уничтожена, пока сам объект Fragment жив, поэтому у вью свой жизненный цикл: `viewLifecycleOwner`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/what-is-a-fragment-how-is-its-lifecycle-tied-to-the-host-activity/) · [Основы Android](ru/android-fundamentals.md)

### 14. Почему объекты между экранами передают как `Parcelable`, а не `Serializable`, и почему большой `Bundle` может упасть с `TransactionTooLargeException`?

Extras и сохранённое состояние сплющиваются в `Parcel` и уходят через Binder; `Parcelable` даёт явный и быстрый формат, `Serializable` опирается на рефлексию и медленнее. Буфер Binder занимает около 1 МБ на процесс, поэтому большой Bundle падает с `TransactionTooLargeException`.

[Полный ответ →](https://irbisa.com/ru/topic/android-fundamentals/why-do-you-pass-objects-between-screens-as-parcelable-rather-than-serializable/) · [Основы Android](ru/android-fundamentals.md)

### 15. Дайте короткий обзор вашего Android-опыта и того, над чем вы работаете сейчас.

Расскажите о **приложении, над которым работаете сегодня**, о прошлом опыте, который сформировал вас как Android-разработчика, и о том, почему эта роль стала нужным шагом, минуты за две.

[Полный ответ →](https://irbisa.com/ru/topic/android-behavioral-interview/give-me-a-quick-overview-of-your-android-experience-and-what-you-are-working/) · [Поведенческое интервью](ru/android-behavioral-interview.md)

### 16. Что подталкивает вас сменить работу и почему именно эта Android-команда?

Объясните переход одной **причиной, обращённой в будущее**, и двумя конкретными вещами об этой команде, чтобы интервьюер поверил, что вы не уйдёте от них по той же причине.

[Полный ответ →](https://irbisa.com/ru/topic/android-behavioral-interview/what-is-pushing-you-to-change-jobs/) · [Поведенческое интервью](ru/android-behavioral-interview.md)

### 17. Расскажите об Android-проекте, которым гордитесь, и о части, которую сделали лично вы.

Выберите проект, где **ограничения Android определили архитектуру**, например смерть процесса, фоновые лимиты или нестабильная сеть, и покажите, какие решения были вашими и чем всё закончилось.

[Полный ответ →](https://irbisa.com/ru/topic/android-behavioral-interview/describe-an-android-project-you-are-proud-of-and-the-part-you-personally-built/) · [Поведенческое интервью](ru/android-behavioral-interview.md)

### 18. Какую зарплату вы держите в голове для этой Android-роли?

Назовите **изученную вилку** для Android-инженеров вашего уровня, уточните основу (до налогов или на руки, в месяц или в год) и скажите, что итоговая цифра зависит от всего оффера.

[Полный ответ →](https://irbisa.com/ru/topic/android-behavioral-interview/what-salary-do-you-have-in-mind-for-this-android-role/) · [Поведенческое интервью](ru/android-behavioral-interview.md)

### 19. Что делает `inline` в Kotlin, для чего нужны `noinline` и `crossinline` и когда `inline` становится плохой идеей?

Тело `inline`-функции и переданные ей лямбды копируются в каждое место вызова, поэтому объект `Function` не создаётся и лишнего вызова нет; `noinline` оставляет конкретную лямбду настоящим объектом, а `crossinline` запрещает нелокальный `return` из лямбды, которая выполняется в другом контексте.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-advanced/what-does-inline-do-in-kotlin-what-are-noinline-and-crossinline-for/) · [Продвинутый Kotlin](ru/kotlin-advanced.md)

### 20. Что такое корутины, чем они отличаются от потоков и почему их называют легковесными?

Корутиной называют вычисление, которое умеет приостанавливаться: в точке приостановки она отпускает поток и продолжается позже, возможно, уже на другом потоке. Поток является ресурсом ОС с собственным стеком; приостановленная корутина хранится как небольшой объект в куче, поэтому 100 000 корутин помещаются на нескольких потоках.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-are-coroutines-how-do-they-differ-from-threads/) · [Корутины Kotlin](ru/kotlin-coroutines.md)

### 21. Что на самом деле делает ключевое слово `suspend` и во что компилятор превращает suspend-функцию?

`suspend` помечает функцию, которая может приостановиться, не блокируя поток. Компилятор переписывает её в стиле continuation-passing: скрытый параметр `Continuation`, результат либо `COROUTINE_SUSPENDED`, а тело становится машиной состояний с состоянием на каждую точку приостановки.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-does-the-suspend-keyword-actually-do/) · [Корутины Kotlin](ru/kotlin-coroutines.md)

### 22. Чем `remember` отличается от `rememberSaveable`: что переживает рекомпозицию, поворот экрана и смерть процесса?

`remember` сохраняет значение только между рекомпозициями; `rememberSaveable` дополнительно записывает его в saved instance state, поэтому оно переживает смену конфигурации и смерть процесса.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-is-the-difference-between-remember-and-remembersaveable/) · [Состояние в Compose](ru/compose-state.md)

### 23. Что такое state hoisting, чем stateful-composable отличается от stateless и где должно жить состояние?

State hoisting (подъём состояния) выносит стейт из composable в вызывающий код: composable становится stateless и получает текущее `value` и колбэк `onValueChange`, а stateful-composable сам владеет стейтом через `remember`.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-is-state-hoisting-what-is-the-difference-between-stateful-and-stateless/) · [Состояние в Compose](ru/compose-state.md)

### 24. Что такое side effects в Compose и когда использовать `LaunchedEffect`, `DisposableEffect`, `SideEffect` и `produceState`?

Под side effect (побочным эффектом) понимают всё, что меняет мир за пределами composable; так как тело composable может перезапуститься в любой момент, эффекты идут через effect-API, которые запускаются, перезапускаются и убираются синхронно с композицией.

[Полный ответ →](https://irbisa.com/ru/topic/compose-state/what-are-side-effects-in-compose/) · [Состояние в Compose](ru/compose-state.md)

### 25. MVC, MVP, MVVM и MVI на Android: чем они на самом деле различаются и к чему приходит приложение на Compose?

Различие в том, как UI узнаёт об изменении: в MVC и MVP изменения проталкиваются во вью вызовами методов, MVVM выставляет наблюдаемое состояние, а MVI сужает его до одного неизменяемого объекта, который меняется только через объявленные действия.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/mvc-mvp-mvvm-and-mvi-on-android/) · [Архитектура Android](ru/android-architecture.md)

### 26. Что такое Clean Architecture на Android: какие в ней слои, что такое правило зависимостей и где живут UseCase?

Код делится на слои presentation, domain и data, а зависимости направлены только внутрь: UI зависит от domain, data-слой реализует интерфейсы, объявленные в domain, а сам domain ничего не импортирует из Android, Retrofit или Room.

[Полный ответ →](https://irbisa.com/ru/topic/android-architecture/what-is-clean-architecture-on-android/) · [Архитектура Android](ru/android-architecture.md)

### 27. Какие способы хранения данных есть в Android и когда использовать каждый?

Выбор зависит от формы данных: DataStore подходит для небольших настроек, Room для структурированных данных с запросами, приватные файлы для бинарных данных и документов, MediaStore или системный пикер для файлов, видимых пользователю, а Keystore для ключей, которыми шифруется остальное.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-ways-are-there-to-store-data-on-android/) · [Хранилище Android](ru/android-persistence.md)

### 28. Что такое Room, из каких частей он состоит и зачем он вместо «голого» SQLite?

Room представляет собой слой Jetpack поверх SQLite: таблицы описываются через `@Entity`, запросы через `@Dao`, база через `@Database`, а Room генерирует код и проверяет SQL при компиляции.

[Полный ответ →](https://irbisa.com/ru/topic/android-persistence/what-is-room-what-are-its-main-parts/) · [Хранилище Android](ru/android-persistence.md)

### 29. Что такое внедрение зависимостей и как оно связано с Dependency Inversion, IoC и service locator?

Внедрение зависимостей (DI) означает, что класс получает свои зависимости снаружи, обычно через конструктор, а не создаёт их сам и не достаёт из глобального объекта.

[Полный ответ →](https://irbisa.com/ru/topic/android-di/what-is-dependency-injection/) · [Dependency Injection в Android](ru/android-di.md)

### 30. Что такое `Service`, чем отличаются started-, bound- и foreground-сервисы и в каком потоке работает Service?

`Service` представляет собой компонент приложения для работы без UI. Он работает в главном потоке и сам никаких потоков не создаёт. Started-сервис живёт, пока его не остановят, bound-сервис живёт, пока к нему привязаны клиенты, а foreground-сервис работает как started-сервис с видимым уведомлением.

[Полный ответ →](https://irbisa.com/ru/topic/android-background-work/what-is-a-service-how-do-started-bound-and-foreground-services-differ/) · [Фоновая работа и сервисы](ru/android-background-work.md)

## Все темы

| Тема | Уровень | Вопросов |
|---|---|---:|
| [Основы Kotlin](ru/kotlin-basics.md) | Junior | 24 |
| [Kotlin: ООП и функциональщина](ru/kotlin-oop.md) | Junior | 25 |
| [Основы Jetpack Compose](ru/compose-fundamentals.md) | Junior | 23 |
| [Основы Android](ru/android-fundamentals.md) | Junior | 26 |
| [Git и командная работа](ru/android-git-workflow.md) | Junior | 18 |
| [Поведенческое интервью](ru/android-behavioral-interview.md) | Junior | 17 |
| [Продвинутый Kotlin](ru/kotlin-advanced.md) | Middle | 23 |
| [Корутины Kotlin](ru/kotlin-coroutines.md) | Middle | 17 |
| [Состояние в Compose](ru/compose-state.md) | Middle | 20 |
| [Архитектура Android](ru/android-architecture.md) | Middle | 23 |
| [Сеть в Android](ru/android-networking.md) | Middle | 25 |
| [Хранилище Android](ru/android-persistence.md) | Middle | 24 |
| [Dependency Injection в Android](ru/android-di.md) | Middle | 24 |
| [Тестирование в Android](ru/android-testing.md) | Middle | 20 |
| [Фоновая работа и сервисы](ru/android-background-work.md) | Middle | 22 |
| [View, разметка и RecyclerView](ru/android-views-recyclerview.md) | Middle | 26 |
| [Навигация в Android](ru/android-navigation.md) | Middle | 21 |
| [Уведомления и push](ru/android-notifications.md) | Middle | 19 |
| [Релиз и ревью в сторах](ru/mobile-release-store.md) | Middle | 16 |
| [Аналитика и эксперименты](ru/mobile-analytics.md) | Middle | 20 |
| [Shared-модуль KMP на практике](ru/kmp-shared-module.md) | Middle | 21 |
| [Доступность и локализация в Android](ru/android-accessibility-localization.md) | Middle | 21 |
| [Анимации и жесты в Compose](ru/compose-animation-gestures.md) | Middle | 24 |
| [Встроенные покупки и подписки](ru/mobile-payments.md) | Middle | 23 |
| [Разрешения и приватность](ru/mobile-permissions-privacy.md) | Middle | 19 |
| [Kotlin Flow](ru/kotlin-flow.md) | Middle | 20 |
| [Многопоточность и коллекции JVM](ru/jvm-concurrency-collections.md) | Middle | 18 |
| [Live coding на Kotlin](ru/kotlin-coding-round.md) | Middle | 18 |
| [ООП, SOLID и паттерны проектирования](ru/android-design-patterns.md) | Middle | 19 |
| [Производительность Android и память](ru/android-performance.md) | Senior | 25 |
| [Kotlin Multiplatform (KMP)](ru/kmp.md) | Senior | 16 |
| [Compose Multiplatform](ru/compose-multiplatform.md) | Senior | 22 |
| [System Design мобилки](ru/mobile-system-design.md) | Senior | 21 |
| [Безопасность мобилки](ru/mobile-security.md) | Senior | 24 |
| [CI/CD мобилки](ru/mobile-cicd.md) | Senior | 19 |
| [Производительность и стабильность Compose](ru/compose-performance.md) | Senior | 19 |
| [Gradle и модуляризация](ru/android-gradle-build.md) | Senior | 20 |
| [Interop KMP и Swift](ru/kmp-ios-interop.md) | Senior | 15 |
| [Офлайн-синхронизация и конфликты](ru/offline-sync.md) | Senior | 21 |
| [AI-функции в мобильных приложениях](ru/mobile-ai-features.md) | Senior | 17 |

## Тренировка

Прочитать ответ и ответить самому: не одно и то же. На [irbisa.com](https://irbisa.com/ru/android/) ты сначала отвечаешь, потом сверяешься с ответом, а вопросы, на которых споткнулся, возвращаются, пока не запомнятся.

---

Вопросы и ответы пишутся и обновляются на [irbisa.com](https://irbisa.com/ru/). Этот список собран из того же источника.
