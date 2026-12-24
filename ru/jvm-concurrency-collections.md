# Многопоточность и коллекции JVM: вопросы на собеседовании

Потоки и Java Memory Model, volatile и synchronized, блокировки, executors, потокобезопасные коллекции, устройство HashMap. Middle · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/jvm-concurrency-collections/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Чем процесс отличается от потока, и в каких состояниях может находиться поток JVM?

Процесс представляет собой запущенную программу со своей памятью; потоки работают внутри процесса, делят его кучу, и у каждого есть свой стек. Поток JVM всегда находится в одном из шести состояний: `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING` или `TERMINATED`.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/what-is-the-difference-between-a-process-and-a-thread/)

### 2. Где в JVM живут локальные переменные, примитивы и объекты, в стеке или в куче, и что из этого могут делить два потока?

У каждого потока свой стек кадров вызовов с локальными переменными, параметрами и ссылками; все объекты лежат в одной куче, общей для всех потоков. Локальный `Int` принадлежит только своему потоку, а любой объект, до которого могут добраться два потока, становится общим и требует синхронизации.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/where-do-local-variables-primitives-and-objects-live-in-the-jvm-stack-or-heap/)

### 3. Как до корутин Android-приложения уводили работу с главного потока (`Thread`, `HandlerThread`, `Executor`, `AsyncTask`), и почему `AsyncTask` объявили устаревшим?

Через голый `Thread`, `HandlerThread` со своим `Looper`, `ExecutorService` плюс `Handler` главного потока или `AsyncTask`, который упаковывал эту пару. `AsyncTask` объявлен устаревшим в API 30: он приводил к утечкам Activity, терял результаты при повороте и вёл себя по-разному на разных версиях Android.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/before-coroutines-how-did-android-apps-move-work-off-the-main-thread-thread/)

### 4. `ArrayList` или `LinkedList`: сколько стоят `get`, `add` и `remove` в каждом, и почему `ArrayList` почти всегда быстрее?

`ArrayList` устроен как растущий массив: `get(i)` за O(1), добавление в конец за амортизированное O(1), вставка или удаление в середине за O(n). `LinkedList` представляет собой цепочку узлов: O(1) на обоих концах, но O(n), чтобы дойти до индекса. На практике `ArrayList` всё равно выигрывает: один компактный массив хорошо ложится в кеш процессора.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/arraylist-vs-linkedlist-what-do-get-add-and-remove-cost-in-each/)

### 5. `HashMap`, `LinkedHashMap` или `TreeMap` (и их множества): какой порядок и какую стоимость поиска даёт каждый, и что возвращает `mutableMapOf()`?

`HashMap` даёт поиск в среднем за O(1) без определённого порядка, `LinkedHashMap` вдобавок сохраняет порядок вставки, а `TreeMap` держит ключи отсортированными за O(log n) на операцию. Множества устроены так же. `mapOf`, `mutableMapOf`, `setOf` и `mutableSetOf` в Kotlin возвращают связанные версии.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/hashmap-linkedhashmap-or-treemap-and-their-sets/)

### 6. Как `HashMap` устроен внутри: бакеты, `hashCode` и `equals`, коллизии, load factor, ресайз и превращение бакета в дерево?

`HashMap` хранит массив бакетов: `hashCode` ключа выбирает бакет, а `equals` находит запись внутри него. Ключи из одного бакета образуют связный список, который после 8 записей превращается в красно-чёрное дерево, а массив удваивается, когда мапа заполнена на 75%.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/how-does-hashmap-work-internally/)

### 7. Что такое happens-before в модели памяти Java, и что гарантируют `synchronized`, `@Volatile` и `AtomicInteger`?

Happens-before определяет в Java Memory Model, когда один поток обязан увидеть записи другого; без такого ребра JIT и процессор могут кешировать или переставлять их. `synchronized` даёт взаимоисключение и видимость, `@Volatile` видимость одного поля, `AtomicInteger` атомарное чтение-изменение-запись.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/what-is-happens-before-in-the-java-memory-model/)

### 8. Найдите баг: `stop()` выставляет `running = false`, но иногда рабочий поток так и не выходит из цикла.

```kotlin
class Worker {
    private var running = true
    private var processed = 0L

    fun start() {
        Thread {
            while (running) {
                processed++        // stands in for work with no calls or locks
            }
            println("stopped after $processed steps")
        }.start()
    }

    fun stop() {
        running = false            // called from the main thread
    }
}
```

`running` объявлено обычным полем, поэтому ничто не гарантирует, что рабочий поток вообще увидит запись главного: компилятор может прочитать поле один раз до цикла и вечно крутиться на этой копии. Пометьте его `@Volatile`, и каждая проверка будет читать текущее значение.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74308)

### 9. Как правильно остановить поток, что на самом деле делает `interrupt()`, и почему нельзя глотать `InterruptedException`?

Поток просят остановиться, и он останавливается сам: `interrupt()` лишь выставляет флаг целевому потоку. Блокирующие вызовы вроде `sleep`, `wait`, `join` и `BlockingQueue.take` реагируют на него, бросая `InterruptedException`; код, который никогда не блокируется, должен сам проверять `isInterrupted`.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/how-do-you-stop-a-thread-correctly-what-does-interrupt-actually-do/)

### 10. `synchronized`, `ReentrantLock` или `ReentrantReadWriteLock`: что добавляет явная блокировка, и что значит «реентерабельная»?

Все три реентерабельны: поток, который держит блокировку, может взять её повторно и не заблокировать сам себя. `ReentrantLock` добавляет то, чего нет у `synchronized`: `tryLock` с таймаутом, прерываемое ожидание, честность (fairness) и несколько условий. `ReentrantReadWriteLock` пускает много читателей сразу, но только одного писателя.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74310)

### 11. Два потока одновременно вызывают `transfer(a, b)` и `transfer(b, a)`, и оба зависают навсегда. Почему, и как от этого защищают порядок блокировок и `tryLock`?

```kotlin
class Account(val id: Long, var balance: Long)

fun transfer(from: Account, to: Account, amount: Long) {
    synchronized(from) {
        synchronized(to) {
            from.balance -= amount
            to.balance += amount
        }
    }
}

// thread 1: transfer(a, b, 10)
// thread 2: transfer(b, a, 5)
```

Поток 1 держит `a` и ждёт `b`, поток 2 держит `b` и ждёт `a`: из этого цикла не выйдет ни один, и так возникает deadlock (взаимная блокировка). Чтобы его не было, достаточно сломать любое из четырёх условий; обычное решение: брать блокировки в одном глобальном порядке, здесь по id счёта.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74311)

### 12. Как передавать работу от потоков-производителей потоку-потребителю: `wait`/`notify` или `BlockingQueue`, и почему `wait()` должен стоять в цикле?

Берите `BlockingQueue`: `put` блокируется, пока очередь полна, `take` блокируется, пока она пуста, а всю синхронизацию делает библиотека. `wait`/`notify` служат примитивом под ней, и `wait()` должен стоять в цикле `while`, потому что поток может проснуться, когда его условие всё ещё ложно.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/how-do-you-hand-work-from-producer-threads-to-a-consumer-thread/)

### 13. Как работает пул потоков, чем отличаются `newFixedThreadPool`, `newCachedThreadPool` и `newSingleThreadExecutor`, и что происходит, когда задачи копятся?

Пул держит потоки живыми и кормит их задачами из очереди, так что за создание потока вы платите один раз. Три фабрики возвращают один и тот же `ThreadPoolExecutor` с разными настройками: n потоков и неограниченная очередь, сколько угодно потоков без очереди или один поток и неограниченная очередь.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/how-does-a-thread-pool-work-how-do-newfixedthreadpool-newcachedthreadpool/)

### 14. `ConcurrentHashMap`, `Collections.synchronizedMap` и `CopyOnWriteArrayList`: как каждый обеспечивает потокобезопасность, и чего это стоит?

`synchronizedMap` оборачивает каждый вызов в одну блокировку, и все потоки стоят к ней в очереди. `ConcurrentHashMap` блокирует только бакет, в который пишет, а читает без блокировок. `CopyOnWriteArrayList` копирует весь массив при каждой записи, поэтому чтение и обход никогда не блокируются и никогда не видят изменение на полпути.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74314)

### 15. Найдите баг: два экрана одновременно запрашивают одного пользователя, и кеш дважды грузит его из сети, хотя мапа у него `ConcurrentHashMap`.

```kotlin
class UserCache(private val api: UserApi) {
    private val users = ConcurrentHashMap<Long, User>()

    // Called from several threads at once.
    fun user(id: Long): User =
        users.getOrPut(id) { api.loadUser(id) }   // blocking network call
}
```

`getOrPut` работает по схеме «проверить, потом действовать»: читает мапу и при промахе запускает загрузку и сохраняет результат через `putIfAbsent`. Два потока, промахнувшиеся одновременно, оба запускают загрузку, поэтому пользователь скачивается дважды, а сохраняется только один из результатов.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74315)

### 16. Как атомики на CAS вроде `AtomicReference` работают без блокировки, и где они перестают помогать: конкуренция, ABA, обновление нескольких полей?

Compare-and-set выполняется одной атомарной операцией процессора: записать новое значение, только если в поле всё ещё лежит ожидаемое, и сообщить, получилось ли. Атомики крутят её в цикле (прочитать, вычислить, CAS, повторить), поэтому ни один поток не блокируется, но при конкуренции попытки тратятся впустую, а один CAS покрывает одну переменную.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74316)

### 17. Что может пойти не так, когда два потока одновременно пишут в обычный `HashMap`, и почему недостаточно обернуть в `synchronized` только `put`?

Записи молча пропадают: два `put` в один бакет перезаписывают ссылки друг друга, запись во время ресайза попадает в старый массив, а `size` расходится с реальным числом записей. Если блокировать только писателей, у читателей всё равно нет ребра happens-before, и `get` может вернуть `null` для ключа, который в мапе есть.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74317)

### 18. Что такое `ThreadLocal`, как он приводит к утечкам или подсовывает устаревшие значения следующей задаче в пуле потоков, и что меняется внутри корутин?

`ThreadLocal` даёт каждому потоку свою копию значения: она хранится в мапе внутри объекта `Thread`, а ключом служит сам `ThreadLocal`. Потоки пула не умирают, поэтому значение, которое никто не удалил, остаётся живым и достаётся следующей задаче на этом потоке; корутина, возобновившаяся на другом потоке, его теряет.

[Полный ответ →](https://irbisa.com/ru/topic/jvm-concurrency-collections/#q-74318)
