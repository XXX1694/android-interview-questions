# Java Concurrency & Collections interview questions

Threads and the Java memory model, volatile and synchronized, locks, executors, concurrent collections, HashMap internals. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/jvm-concurrency-collections/)** · [All Android topics](../README.md#all-topics)

### 1. What is the difference between a process and a thread, and which states can a JVM thread be in?

A process is a running program with its own memory; threads run inside a process, share its heap and each have their own stack. A JVM thread is always in one of six states: `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING` or `TERMINATED`.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/what-is-the-difference-between-a-process-and-a-thread/)

### 2. Where do local variables, primitives and objects live in the JVM, stack or heap, and which of them can two threads share?

Each thread has its own stack of call frames holding locals, parameters and references; every object lives on the one heap all threads share. A local `Int` belongs to its thread alone, while any object two threads can reach is shared and needs synchronization.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/where-do-local-variables-primitives-and-objects-live-in-the-jvm-stack-or-heap/)

### 3. Before coroutines, how did Android apps move work off the main thread (`Thread`, `HandlerThread`, `Executor`, `AsyncTask`), and why was `AsyncTask` deprecated?

With a raw `Thread`, a `HandlerThread` that has its own `Looper`, an `ExecutorService` plus a main-thread `Handler`, or `AsyncTask`, which bundled that pair. `AsyncTask` was deprecated in API 30: it leaked Activities, lost results on rotation and behaved differently across Android versions.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/before-coroutines-how-did-android-apps-move-work-off-the-main-thread-thread/)

### 4. `ArrayList` vs `LinkedList`: what do `get`, `add` and `remove` cost in each, and why is `ArrayList` almost always the faster choice?

`ArrayList` is a resizable array: `get(i)` is O(1), appending is amortised O(1), inserting or removing in the middle is O(n). `LinkedList` is a chain of nodes: O(1) at both ends, O(n) to reach an index. `ArrayList` still wins in practice: one compact array suits the CPU cache.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/arraylist-vs-linkedlist-what-do-get-add-and-remove-cost-in-each/)

### 5. `HashMap`, `LinkedHashMap` or `TreeMap` (and their sets): what order and lookup cost does each give, and which one does `mutableMapOf()` return?

`HashMap` gives O(1) average lookups in no defined order, `LinkedHashMap` also keeps insertion order, and `TreeMap` keeps keys sorted at O(log n) per operation. The sets mirror them. Kotlin's `mapOf`, `mutableMapOf`, `setOf` and `mutableSetOf` return the linked versions.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/hashmap-linkedhashmap-or-treemap-and-their-sets/)

### 6. How does `HashMap` work internally: buckets, `hashCode` and `equals`, collisions, load factor, resizing and treeification?

`HashMap` keeps an array of buckets: the key's `hashCode` picks a bucket and `equals` finds the entry inside it. Keys that share a bucket form a linked list, which turns into a red-black tree past 8 entries, and the array doubles once the map is 75% full.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/how-does-hashmap-work-internally/)

### 7. What is happens-before in the Java Memory Model, and what do `synchronized`, `@Volatile` and `AtomicInteger` each guarantee?

Happens-before is the Java Memory Model's rule for when one thread must see another's writes; without that edge the JIT and CPU may cache or reorder them. `synchronized` gives exclusion plus visibility, `@Volatile` visibility for one field, `AtomicInteger` atomic read-modify-write.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/what-is-happens-before-in-the-java-memory-model/)

### 8. Find the bug: `stop()` sets `running = false`, but sometimes the worker thread never leaves its loop.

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

`running` is a plain field, so nothing guarantees the worker ever sees the main thread's write: the compiler may read it once before the loop and spin on that copy forever. Marking it `@Volatile` makes every check read the current value.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74308)

### 9. How do you stop a thread correctly, what does `interrupt()` actually do, and why must you never swallow `InterruptedException`?

You ask it to stop and it stops itself: `interrupt()` only sets a flag on the target thread. Blocking calls such as `sleep`, `wait`, `join` and `BlockingQueue.take` react by throwing `InterruptedException`; code that never blocks has to check `isInterrupted` on its own.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/how-do-you-stop-a-thread-correctly-what-does-interrupt-actually-do/)

### 10. `synchronized` vs `ReentrantLock` vs `ReentrantReadWriteLock`: what does an explicit lock add, and what does reentrant mean?

All three are reentrant: a thread that holds the lock can take it again without blocking itself. `ReentrantLock` adds what `synchronized` lacks: `tryLock` with a timeout, interruptible waiting, fairness and several conditions. `ReentrantReadWriteLock` admits many readers at once but only one writer.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74310)

### 11. Two threads call `transfer(a, b)` and `transfer(b, a)` at the same moment and both freeze forever. Why, and how do lock ordering and `tryLock` prevent it?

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

Thread 1 holds `a` and waits for `b`, thread 2 holds `b` and waits for `a`: a cycle neither can leave, which is a deadlock. Breaking any of its four conditions prevents it; the usual fix is to take locks in one global order, here by account id.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74311)

### 12. How do you hand work from producer threads to a consumer thread: `wait`/`notify` or a `BlockingQueue`, and why must `wait()` sit in a loop?

Use a `BlockingQueue`: `put` blocks while the queue is full, `take` blocks while it is empty, and the library does the locking. `wait`/`notify` is the primitive underneath, and `wait()` must sit in a `while` loop because a thread can wake up while its condition is still false.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/how-do-you-hand-work-from-producer-threads-to-a-consumer-thread/)

### 13. How does a thread pool work, how do `newFixedThreadPool`, `newCachedThreadPool` and `newSingleThreadExecutor` differ, and what happens when tasks pile up?

A pool keeps threads alive and feeds them tasks from a queue, so you pay for creating a thread once. The three factories are one `ThreadPoolExecutor` with different settings: n threads and an unbounded queue, unlimited threads and no queue, or one thread and an unbounded queue.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/how-does-a-thread-pool-work-how-do-newfixedthreadpool-newcachedthreadpool/)

### 14. `ConcurrentHashMap`, `Collections.synchronizedMap` and `CopyOnWriteArrayList`: how does each make access thread-safe, and what does each cost?

`synchronizedMap` wraps every call in one lock, so all threads queue for it. `ConcurrentHashMap` locks only the bucket being written and reads without locking. `CopyOnWriteArrayList` copies its whole array on every write, so reads and iteration never lock and never see a change midway.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74314)

### 15. Find the bug: two screens ask for the same user at once and the cache loads it from the network twice, although the map is a `ConcurrentHashMap`.

```kotlin
class UserCache(private val api: UserApi) {
    private val users = ConcurrentHashMap<Long, User>()

    // Called from several threads at once.
    fun user(id: Long): User =
        users.getOrPut(id) { api.loadUser(id) }   // blocking network call
}
```

`getOrPut` is check-then-act: it reads the map and, on a miss, runs the loader and stores the result with `putIfAbsent`. Two threads that miss at the same moment both run the loader, so the user is fetched twice and only one of the results is kept.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74315)

### 16. How do CAS-based atomics like `AtomicReference` work without a lock, and where do they stop helping: contention, ABA, multi-field updates?

Compare-and-set is one atomic hardware operation: write the new value only if the field still holds the expected one, and report whether it did. Atomics loop on it (read, compute, CAS, retry), so no thread blocks, but contention means wasted retries and one CAS covers one variable.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74316)

### 17. What can go wrong when two threads write to a plain `HashMap` at the same time, and why is wrapping only `put` in `synchronized` not enough?

Entries silently disappear: two `put`s into one bucket overwrite each other's link, a write during a resize lands in the old array, and `size` drifts from the real count. Locking only the writers still leaves readers without a happens-before edge, so `get` can return `null` for a key that is there.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74317)

### 18. What is `ThreadLocal`, how does it leak or hand stale values to the next task on a thread pool, and what changes inside coroutines?

`ThreadLocal` gives each thread its own copy of a value, stored in a map inside the `Thread` object and keyed by the `ThreadLocal`. Pool threads never die, so a value nobody removes stays alive and the next task on that thread sees it; a coroutine that resumes on another thread loses it.

[Full answer →](https://irbisa.com/topic/jvm-concurrency-collections/#q-74318)
