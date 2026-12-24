# ООП, SOLID и паттерны проектирования: вопросы на собеседовании

ООП и SOLID в Kotlin, DRY, KISS и YAGNI, связность и зацепление, внедрение зависимостей, паттерны GoF и где их используют Android и его библиотеки, антипаттерны. Middle · 19 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-design-patterns/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что означают DRY, KISS и YAGNI, и когда следование DRY делает код хуже?

DRY требует, чтобы у каждого знания было одно место, KISS предлагает выбирать самое простое работающее решение, а YAGNI запрещает строить под требования, которых ещё нет. DRY вредит, когда объединяют код, который лишь выглядит похоже, но меняется по разным причинам.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75601)

### 2. Что такое связанность (coupling) и связность (cohesion), и почему стремятся к низкой связанности и высокой связности?

Связанность (coupling) показывает, насколько один класс зависит от того, как устроен другой; связность (cohesion) показывает, насколько части одного класса относятся к одному делу. Низкая связанность позволяет менять класс, не трогая соседей, а высокая связность даёт каждому классу одну понятную задачу.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75602)

### 3. Что такое паттерн Observer, и в каких формах он встречается на Android?

Observer позволяет объекту (субъекту) оповещать любое число зависимых об изменениях, не зная, кто они. На Android им служат каждый листенер и колбэк, `LiveData` и `Flow`, где сбор (`collect`) означает подписку, а отмена корутины означает отписку.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/what-is-the-observer-pattern/)

### 4. Что такое паттерн Strategy, и как его записать на Kotlin?

Strategy прячет каждый вариант алгоритма за одним интерфейсом, чтобы вызывающий код выбирал или подменял его во время работы, а не ветвился. В Kotlin стратегия без состояния с одним методом часто оказывается просто функциональным типом, а `Comparator` и `TimeInterpolator` вы и так передаёте как стратегии.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/what-is-the-strategy-pattern/)

### 5. Что выведет этот код, и какой принцип SOLID нарушает `Square`?

```kotlin
open class Rectangle {
    open var width = 0
    open var height = 0
    val area get() = width * height
}

class Square : Rectangle() {
    override var width: Int
        get() = super.width
        set(value) { super.width = value; super.height = value }
    override var height: Int
        get() = super.height
        set(value) { super.width = value; super.height = value }
}

fun resize(r: Rectangle) { r.width = 5; r.height = 4; println(r.area) }
fun main() { resize(Rectangle()); resize(Square()) }
```

Код выведет `20`, а затем `16`. `Square` нарушает принцип подстановки Лисков: код, написанный под `Rectangle`, рассчитывает, что ширина и высота меняются независимо, а переданный `Square` молча ломает это ожидание.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75605)

### 6. Как принцип разделения интерфейсов (Interface Segregation) применяется к листенерам и репозиториям на Android, и спасают ли толстый интерфейс методы по умолчанию?

Ни один клиент не должен зависеть от методов, которыми не пользуется: толстый интерфейс разбивают на маленькие ролевые, и один класс по-прежнему может реализовать их все. Методы по умолчанию избавляют от пустых переопределений лишь реализующих; вызывающие всё так же зависят от всего интерфейса.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/how-does-interface-segregation-apply-to-android-listeners-and-repositories/)

### 7. Нужен ли каждому классу интерфейс? Когда оправдан интерфейс с единственной реализацией?

Нет. Интерфейс оправдан там, где реализацию нужно подменять: фейк в тестах, другая платформа, граница модуля, которая не должна видеть настоящий класс. `IUserRepository` в паре с единственным `UserRepositoryImpl`, который никто не заменяет, превращается в церемонию, удваивающую файлы и переходы.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75607)

### 8. Чем фабричная функция отличается от Factory Method и Abstract Factory, и где Android использует каждую?

Фабричная функция прячет за именем то, как строится один объект; Factory Method позволяет подклассу решить, что создавать, переопределив метод, который вызывает фреймворк; Abstract Factory представляет собой один объект, создающий целое семейство связанных объектов, которые должны подходить друг к другу.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/what-is-the-difference-between-a-factory-function-factory-method-and-abstract/)

### 9. Именованные аргументы и значения по умолчанию заменяют в Kotlin большинство Builder'ов. Когда Builder всё ещё уместен, и почему он остался в OkHttp и Retrofit?

Builder по-прежнему окупается, когда объект настраивают по шагам в разных местах, когда `build()` должен проверить опции вместе, когда из готового объекта выводят варианты и когда API библиотеки должен оставаться бинарно совместимым; OkHttp и Retrofit попадают во все четыре случая.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/named-and-default-arguments-replace-most-builders-in-kotlin/)

### 10. Найдите баг: запросы картинок к стороннему CDN уносят access token пользователя.

```kotlin
val base = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(20, TimeUnit.SECONDS)

val apiClient = base
    .addInterceptor(AuthInterceptor(tokens))
    .build()

// meant to be: the same timeouts, without auth
val cdnClient = base.build()
```

`OkHttpClient.Builder` изменяемый: `addInterceptor` добавляет интерсептор в сам `base` и возвращает тот же билдер, поэтому последующий `base.build()` создаёт второй клиент, в котором тоже есть `AuthInterceptor`, и каждый запрос картинки отправляет `Authorization` на CDN.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75610)

### 11. Adapter, Decorator, Proxy и Facade все оборачивают другой объект. Как их различить, и является ли `RecyclerView.Adapter` настоящим Adapter?

По намерению: Adapter меняет интерфейс, чтобы несовместимый код подошёл друг к другу, Decorator сохраняет интерфейс и добавляет поведение, Proxy сохраняет интерфейс и управляет доступом к настоящему объекту, а Facade ставит один более простой интерфейс перед целой подсистемой.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/adapter-decorator-proxy-and-facade-all-wrap-another-object/)

### 12. Что такое Flyweight и Object Pool, и зачем существуют `Drawable.mutate()` и `Message.obtain()`?

Flyweight разделяет одно тяжёлое состояние между многими лёгкими объектами; Object Pool переиспользует изменяемые объекты вместо создания новых. Drawable из одного ресурса разделяют состояние, поэтому перед изменением одного нужен `mutate()`, а `Message.obtain()` берёт сообщение из пула.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75612)

### 13. Как работает Chain of Responsibility, и как построить её на Kotlin, например для маршрутизации диплинков?

Запрос проходит по упорядоченному списку обработчиков, и каждый либо обрабатывает его, либо передаёт дальше, так что отправитель не знает, кто ответит. Интерсепторы OkHttp и диспатч касаний служат платформенными версиями; список `DeepLinkHandler`, перебираемых по порядку, вы пишете сами.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75613)

### 14. Что такое паттерн Template Method, почему `Activity` обязана вызывать `super.onCreate()`, и что заменило переопределение в новых API Android?

Template Method фиксирует шаги алгоритма в базовом классе и даёт подклассам заполнить хуки. `Activity` устроена именно так: фреймворк выполняет свою работу вокруг вашего `onCreate`, поэтому без `super` приложение падает. Jetpack теперь передаёт поведение колбэками и наблюдателями вместо переопределения.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75614)

### 15. Что такое паттерн Command, и как с его помощью сделать undo в редакторе?

Command превращает запрос в объект, который можно сохранить, поставить в очередь, залогировать или откатить. `Runnable`, отправленный в `Handler`, `WorkRequest` и action в MVI служат командами, а undo представляет собой стек команд, каждая из которых умеет откатить себя.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75615)

### 16. Как написать конечный автомат на Kotlin с sealed-классами, и чем паттерн State отличается от Strategy?

Сделайте каждое состояние sealed-подтипом, который несёт только свои данные, и соберите все переходы в одну функцию `(State, Event) -> State`, которую компилятор проверяет на полноту. State отличается от Strategy тем, кто переключает: автомат переходит сам по событиям, а стратегию выбирают снаружи.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75616)

### 17. Open/Closed в Kotlin: когда sealed-иерархия с `when` лучше полиморфного интерфейса, и почему Kotlin редко нужен Visitor?

Интерфейс, методы которого реализует каждый тип, открыт для новых типов и закрыт для новых операций; sealed-иерархия с `when` устроена наоборот: новая операция становится просто новой функцией, а новый подтип ломает каждый `when` на этапе компиляции. Выбирайте по тому, какая ось меняется чаще.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/open-closed-in-kotlin-when-is-a-sealed-hierarchy-with-when-a-better-design-than/)

### 18. Каждый экран приложения наследует `BaseActivity` глубиной в пять уровней. Что идёт не так, и как перевести это на композицию?

Каждый уровень добавляет поведение всем экранам, даже тем, кому оно не нужно, порядок вызовов `super` становится скрытой связанностью, а одно изменение может сломать любой экран. Вынесите каждую задачу в то, что экран подключает сам: наблюдатель жизненного цикла, функцию-расширение, ViewModel или общий composable.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75618)

### 19. Какие антипаттерны вы ищете, когда получаете чужую Android-кодовую базу, и в каком порядке их рефакторите?

Обычные подозреваемые: god Activity, свалки `Utils` и `Manager`, глобальные изменяемые синглтоны и скопированная логика. Рефакторить стоит там, где концентрируются изменения и падения, под защитой характеризационных тестов, по одному маленькому шагу на коммит и никогда не переписывая с нуля.

[Полный ответ →](https://irbisa.com/ru/topic/android-design-patterns/#q-75619)
