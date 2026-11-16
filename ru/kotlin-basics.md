# Основы Kotlin: вопросы на собеседовании

val/var, типы, null safety, control flow, функции, лямбды. Junior · 24 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/kotlin-basics/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Какие преимущества у Kotlin перед Java в Android-разработке и какие у него недостатки?

Kotlin убирает целые классы багов и бойлерплейта Java (nullability в системе типов, data-классы, корутины) и при этом работает на той же JVM и напрямую вызывает Java; плата за это: время сборки, скрытые накладные расходы в рантайме и слабое место на границе с Java.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63715)

### 2. В чём разница между `val`, `var` и `const val` в Kotlin?

`val` объявляет ссылку только для чтения, присваиваемую один раз, `var` можно переприсвоить, а `const val` объявляет константу времени компиляции, значение которой компилятор подставляет в каждое место использования.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-3701)

### 3. Как работает null safety в Kotlin: nullable-типы, `?.`, `?:`, `!!` и `let`?

Nullability входит в тип: `String` никогда не содержит null, `String?` может, и компилятор не даст использовать `String?` как `String`, пока вы не обработали случай null.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-3702)

### 4. Что напечатает `describe(null)` в этом коде, построчно?

```kotlin
fun describe(name: String?) {
    println(name?.length)
    println(name?.length ?: -1)
    println(name.isNullOrEmpty())
    println("Hello, $name")
    println(name!!.length)
}

fun main() {
    describe(null)
}
```

Код напечатает `null`, `-1`, `true` и `Hello, null`, а затем последняя строка бросит NullPointerException: падает только `!!`, все остальные операторы здесь обрабатывают null намеренно.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63717)

### 5. `lateinit` или `by lazy`: когда что использовать и как проверить, что `lateinit`-свойство инициализировано?

`lateinit var` нужен для non-null значения, которое позже присвоит кто-то другой, например Hilt или `onCreate`; `by lazy` нужен для `val`, который вычисляет себя при первом чтении и кеширует результат. Проверка для `lateinit`: `::prop.isInitialized`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63702)

### 6. В чём разница между `==` и `===` в Kotlin?

`==` проверяет структурное равенство через вызов `equals()`, а `===` проверяет ссылочное: указывают ли обе ссылки на один и тот же объект.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63701)

### 7. Как `when` работает как выражение в Kotlin и когда он обязан быть исчерпывающим?

`when` играет в Kotlin роль `switch`, но он является выражением и возвращает значение сработавшей ветки; если это значение используется, ветки должны покрывать все входные данные: через `else` или перечислением всех вариантов enum, sealed-типа или `Boolean`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-3705)

### 8. Как работают диапазоны в Kotlin: `..`, `..<`, `until`, `downTo` и `step`?

Диапазон `start..end` включает оба конца; `..<` и `until` исключают конец, `downTo` считает в обратную сторону, а `step` меняет шаг.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63708)

### 9. Что такое лямбды и функции высшего порядка в Kotlin и во что компилируется лямбда?

Лямбдой называют функциональный литерал вроде `{ x: Int -> x * 2 }`, который можно сохранить или передать; функция высшего порядка принимает функцию параметром или возвращает её, как `filter`, `map` или ваша собственная `retry(block: () -> Boolean)`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-3704)

### 10. Что напечатает этот код со счётчиком и где живёт `count` после того, как `makeCounter()` вернула управление?

```kotlin
fun makeCounter(): () -> Int {
    var count = 0
    return { ++count }
}

fun main() {
    val first = makeCounter()
    val second = makeCounter()
    println(first())
    println(first())
    println(second())
}
```

Код напечатает `1`, `2`, `1`: каждый вызов `makeCounter()` создаёт свой `count`, а возвращённая лямбда его захватывает, поэтому у `first` и `second` отдельные счётчики, которые переживают вызов функции.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63718)

### 11. Как работают аргументы по умолчанию и именованные аргументы в Kotlin и как они заменяют паттерн Builder?

Параметр может объявить значение по умолчанию, и вызывающий код передаёт только то, что отличается, а любой аргумент можно передать по имени; вместе они заменяют телескопические конструкторы и большинство рукописных Builder-ов.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63710)

### 12. В чём разница между `List` и `MutableList`, а также между `val` с изменяемым списком и `var` со списком только для чтения?

`List` является интерфейсом только для чтения без `add` и `remove`, `MutableList` их добавляет; `val` или `var` остаётся отдельным выбором: он решает, может ли переменная указывать на другой список, а не может ли меняться сам список.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-3703)

### 13. Что делают `map`, `flatMap`, `fold`, `reduce`, `groupBy`, `associateBy`, `partition` и `zip` над коллекцией в Kotlin?

Это расширения стандартной библиотеки, которые строят новую коллекцию или значение, не меняя исходную: `map` преобразует каждый элемент, `fold`/`reduce` сворачивают все элементы в одно значение, а остальные перегруппировывают элементы в списки, мапы или пары.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63716)

### 14. Когда использовать `Array` вместо `List` и почему `arrayOf(1, 2) == arrayOf(1, 2)` возвращает false?

Массивы компилируются в JVM-массивы фиксированного размера, которые сравниваются по ссылке, поэтому `==` для двух массивов с одинаковым содержимым даёт false; по умолчанию берите `List`, а массивы берите только там, где их требует API, `vararg` или производительность на примитивах.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63713)

### 15. Как работают деструктурирующие объявления в Kotlin?

`val (a, b) = obj` по порядку вызывает `obj.component1()` и `obj.component2()`; имена, которые вы пишете, не важны, важна только позиция.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63703)

### 16. Почему сборка строки через `+=` в цикле медленная и что использовать вместо неё?

`String` неизменяем, поэтому каждый `+=` создаёт новую строку и копирует все символы, накопленные к этому моменту, так что n добавлений стоят O(n²); `StringBuilder`, обычно через `buildString { }` или `joinToString()`, дописывает в один растущий буфер.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63707)

### 17. Что такое smart cast в Kotlin, когда компилятор от него отказывается и чем отличаются `as` и `as?`?

После проверки вроде `x is String` или `x != null` компилятор считает `x` более узким типом в этой ветке без явного приведения, но только если может доказать, что значение не изменится между проверкой и использованием.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-3706)

### 18. Найдите баг: залогиненный пользователь, впервые открывший профиль, тоже видит баннер для гостей.

```kotlin
data class User(val id: String, val name: String)

class ProfileScreen {
    private val lastSeenName = mutableMapOf<String, String>()

    fun render(user: User?) {
        user?.let { lastSeenName.put(it.id, it.name) } ?: showGuestBanner()
        showGreeting(user?.name ?: "guest")
    }

    private fun showGuestBanner() = println("Sign in to sync your progress")
    private fun showGreeting(name: String) = println("Hello, $name")
}
```

`?.let { } ?: showGuestBanner()` проверяет результат лямбды, а не `user`: `lastSeenName.put()` возвращает предыдущее значение, а при первом заходе оно null, поэтому баннер для гостя видит и залогиненный пользователь.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63719)

### 19. Может ли `val`-свойство возвращать разное значение при каждом чтении?

Да, `val` означает лишь отсутствие сеттера; у `val` с кастомным геттером нет backing field, и геттер выполняется при каждом чтении, так что он может каждый раз возвращать новое значение.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63705)

### 20. Найдите баг: после того как один пользователь вышел, а другой вошёл, все запросы падают с 401 до перезапуска приложения.

```kotlin
data class Request(val path: String, val headers: Map<String, String>)

class Session {
    var token: String? = null              // replaced on every login
}

class ApiClient(private val session: Session) {  // one instance for the app
    private val authHeader by lazy { "Bearer ${session.token}" }

    fun request(path: String): Request =
        Request(path, headers = mapOf("Authorization" to authHeader))
}
```

`by lazy` вычисляет `authHeader` один раз, при первом запросе, и кеширует его на всё время жизни единственного `ApiClient`, поэтому после повторного входа каждый запрос по-прежнему уходит с токеном предыдущего пользователя, и сервер отвечает 401.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63720)

### 21. Есть ли в Kotlin примитивные типы и когда `Int` боксируется?

Отдельных примитивных типов в языке Kotlin нет (`Int` выглядит как обычный класс), но компилятор хранит non-null `Int`, `Long`, `Double` или `Boolean` как JVM-примитив везде, где может, и боксирует его, только когда нужен объект.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63704)

### 22. Что такое `Any`, `Unit` и `Nothing` в Kotlin и сколько экземпляров каждого может существовать?

`Any` служит корнем всех non-null типов, экземпляров у него сколько угодно, у `Unit` ровно один экземпляр и он играет роль `void` из Java, а у `Nothing` экземпляров нет вовсе: это тип выражения, которое никогда не завершается.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63712)

### 23. Есть ли в Kotlin checked exceptions и как тогда сообщать об ошибках и обрабатывать их?

Нет, ничто в сигнатуре Kotlin-функции не заставляет вызывающий код ловить исключение, поэтому ожидаемые ошибки уходят в тип возврата (sealed-результат или `Result<T>`), а исключения остаются для багов и действительно исключительных ситуаций.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63706)

### 24. Что напечатает этот код с `forEach` и как сделать, чтобы он пропускал только пробельный элемент?

```kotlin
fun printVisible(items: List<String>) {
    items.forEach {
        if (it.isBlank()) return
        println(it)
    }
    println("done")
}

fun main() {
    printVisible(listOf("a", " ", "b"))
}
```

Код напечатает только `a`: `forEach` объявлена как inline-функция, поэтому голый `return` внутри её лямбды возвращает из самой `printVisible`, и ни `b`, ни `done` не печатаются. Запись `return@forEach` пропускает только текущий элемент.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-basics/#q-63711)
