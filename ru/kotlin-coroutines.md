# Корутины Kotlin: вопросы на собеседовании

Suspend-функции, scope, dispatcher-ы, структурная конкурентность, отмена, обработка исключений. Middle · 17 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/kotlin-coroutines/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое корутины, чем они отличаются от потоков и почему их называют легковесными?

Корутиной называют вычисление, которое умеет приостанавливаться: в точке приостановки она отпускает поток и продолжается позже, возможно, уже на другом потоке. Поток является ресурсом ОС с собственным стеком; приостановленная корутина хранится как небольшой объект в куче, поэтому 100 000 корутин помещаются на нескольких потоках.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-are-coroutines-how-do-they-differ-from-threads/)

### 2. Что делают `runBlocking` и `GlobalScope` и почему им не место в коде Android-приложения?

`runBlocking` запускает корутину и блокирует текущий поток, пока она не завершится; `GlobalScope` запускает корутины без родителя, которые живут столько же, сколько процесс. Первое замораживает поток, на котором вызвано, второе даёт утечку работы, которую никто не может отменить.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-do-runblocking-and-globalscope-do/)

### 3. Чем `launch` отличается от `async` и как по-разному они обрабатывают исключения?

`launch` запускает работу «выстрелил и забыл» и возвращает `Job`; `async` вычисляет значение и возвращает `Deferred<T>`, которое ждут через `await()`. Ошибка в `launch` сразу уходит родителю; в `async` она ещё и сохраняется в `Deferred` и пробрасывается из `await()`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-is-the-difference-between-launch-and-async/)

### 4. Что такое structured concurrency и почему это важно на Android?

Structured concurrency (структурированная конкурентность) означает, что каждая корутина стартует внутри скоупа и становится потомком его `Job`: родитель не завершается, пока не завершатся потомки, отмена родителя отменяет их, а ошибка потомка сообщается родителю. Ничто не переживает скоуп, которому принадлежит.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-is-structured-concurrency/)

### 5. Чем `CoroutineScope` отличается от `CoroutineContext` и какие элементы хранит контекст?

`CoroutineContext` устроен как индексированный набор элементов, которые настраивают корутину; `CoroutineScope` является интерфейсом с одним контекстом и ресивером для `launch` и `async`, поэтому новые корутины его наследуют. Типичные элементы: `Job`, диспетчер, `CoroutineExceptionHandler`, `CoroutineName`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-is-the-difference-between-coroutinescope-and-coroutinecontext/)

### 6. Какой диспетчер выбрать для CPU-работы, блокирующего I/O и обновления UI и чем `Dispatchers.Default` отличается от `Dispatchers.IO`?

`Dispatchers.Main` нужен для UI, `Dispatchers.Default` для CPU-нагрузки (столько потоков, сколько ядер), `Dispatchers.IO` для блокирующих вызовов (по умолчанию до 64 потоков). `Default` и `IO` делят один пул потоков, поэтому переход между ними часто даже не меняет поток.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/which-dispatcher-do-you-pick-for-cpu-work-blocking-i-o-and-ui-updates/)

### 7. Что на самом деле делает ключевое слово `suspend` и во что компилятор превращает suspend-функцию?

`suspend` помечает функцию, которая может приостановиться, не блокируя поток. Компилятор переписывает её в стиле continuation-passing: скрытый параметр `Continuation`, результат либо `COROUTINE_SUSPENDED`, а тело становится машиной состояний с состоянием на каждую точку приостановки.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-does-the-suspend-keyword-actually-do/)

### 8. Когда использовать `withContext`, а когда `async`/`await`, и как запустить три независимых сетевых вызова параллельно?

`withContext` выполняет один блок в другом контексте и приостанавливается до его возврата, то есть работает последовательно. `async` запускает конкурентного потомка: сначала запустите все, потом вызывайте `await`. Три `async` внутри `coroutineScope { }` занимают столько, сколько самый медленный вызов, а не сумму.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/when-do-you-use-withcontext-and-when-async-await/)

### 9. Поймает ли `try/catch` в этом коде исключение и как правильно обрабатывать исключения в корутинах?

```kotlin
fun load() {
  try {
    viewModelScope.launch {
      val feed = api.feed()       // throws IOException
      _state.value = FeedState.Ready(feed)
    }
  } catch (e: IOException) {
    _state.value = FeedState.Error(e)
  }
}
```

Нет. `launch` только планирует корутину и сразу возвращается; исключение выбрасывается позже, внутри корутины, когда блок `try` уже завершён. Оно уходит в скоуп и без обработчика роняет приложение.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/#q-4006)

### 10. Как работает отмена корутин, почему она кооперативная и почему нельзя глотать `CancellationException`?

`cancel()` только помечает `Job` как отменяемый; код останавливается в ближайшей точке приостановки вроде `delay` или `withContext`, которая проверяет job и выбрасывает `CancellationException`. Код, который не приостанавливается, продолжает работать, как и код, который ловит это исключение и идёт дальше.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/how-does-coroutine-cancellation-work-why-is-it-cooperative/)

### 11. Чем отличаются `viewModelScope`, `lifecycleScope` и `repeatOnLifecycle` и почему `launchWhenStarted` объявили устаревшим?

`viewModelScope` живёт до `onCleared()`, `lifecycleScope` живёт, пока не уничтожены Activity или Fragment, а `repeatOnLifecycle(STARTED)` запускает свой блок на STARTED и отменяет его на STOPPED. `launchWhenStarted` блок только приостанавливал, поэтому апстрим продолжал производить данные в фоне.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/how-do-viewmodelscope-lifecyclescope-and-repeatonlifecycle-differ/)

### 12. Как обернуть API на колбэках в suspend-функцию или `Flow`?

Для одного результата берите `suspendCancellableCoroutine`: запустите вызов, возобновите continuation из колбэка и отмените исходный вызов в `invokeOnCancellation`. Для потока колбэков берите `callbackFlow`: отправляйте каждое значение через `trySend` и отписывайте слушателя в `awaitClose`.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/how-do-you-wrap-a-callback-based-api-in-a-suspend-function-or-a-flow/)

### 13. Тысяча корутин по тысяче раз увеличивают один и тот же счётчик, и итог получается меньше миллиона. Почему и как это исправить, не блокируя поток?

`counter++` означает «прочитать, изменить, записать», а `Dispatchers.Default` выполняет эти корутины на нескольких потоках одновременно, и обновления перезаписывают друг друга. Исправляется атомиком, `Mutex` или привязкой состояния к одному потоку.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/a-thousand-coroutines-each-increment-the-same-counter-a-thousand-times/)

### 14. Корутины и Flow против RxJava: в чём компромиссы и чем отличаются их пулы потоков?

Корутины дают код, выглядящий последовательным, отмену, привязанную к скоупам, и обычный `try/catch`. RxJava зрелая и дружелюбная к Java, с более богатым набором операторов, но `Disposable` приходится контролировать вручную, а порог входа выше.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/coroutines-and-flow-vs-rxjava/)

### 15. Что меняют `SupervisorJob` и `supervisorScope` и почему `scope.launch(SupervisorJob()) { }` ломает отмену?

Под `SupervisorJob` или `supervisorScope` упавший потомок не отменяет ни родителя, ни соседей. Но `Job`, переданный в `launch`, становится родителем новой корутины вместо job скоупа, поэтому `scope.launch(SupervisorJob())` создаёт сироту, до которой `scope.cancel()` не дотягивается.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/what-do-supervisorjob-and-supervisorscope-change/)

### 16. `api.promo()` бросает исключение, а `promo.await()` нигде не вызывается. Упадёт ли этот код и что будет с лентой?

```kotlin
fun refresh() {
  viewModelScope.launch {
    val promo = async { api.promo() }   // throws IOException
    val feed = api.feed()
    _state.value = FeedState.Ready(feed)
    // promo.await() is never called
  }
}
```

Да, упадёт. `async` стартует сразу и, как потомок `launch`, сообщает об ошибке родителю немедленно, не дожидаясь `await()`. `launch` отменяется, лента так и не показывается, а необработанное `IOException` доходит до обработчика крэшей.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/#q-64023)

### 17. Найдите баг: первый же вызов API, которому нужен токен, зависает навсегда, а за ним и все остальные.

```kotlin
class TokenProvider(private val auth: AuthApi) {
  private val mutex = Mutex()
  private var token: Token? = null

  suspend fun validToken(): Token = mutex.withLock {
    val current = token
    if (current != null && !current.isExpired()) current else refresh()
  }

  suspend fun refresh(): Token = mutex.withLock {
    auth.refresh().also { token = it }
  }
}
```

`validToken()` держит `Mutex` и вызывает `refresh()`, который пытается захватить его повторно. `Mutex` не реентерабельный, поэтому корутина приостанавливается в ожидании самой себя: первый же вызов без токена или с истёкшим токеном приводит к deadlock, и все последующие вызовы навсегда встают в очередь за ней.

[Полный ответ →](https://irbisa.com/ru/topic/kotlin-coroutines/#q-64025)
