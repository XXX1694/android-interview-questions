# Уведомления и push: вопросы на собеседовании

NotificationCompat, каналы, POST_NOTIFICATIONS, FCM, data- и notification-сообщения, deep links. Middle · 19 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-notifications/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Что такое notification channel и почему повышение его важности в коде позже ничего не меняет?

Канал задаёт категорию, к которой на Android 8+ обязано относиться каждое уведомление; уведомление в несозданный канал молча отбрасывается, а важность, звук и вибрация канала фиксируются при создании, потому что дальше ими управляет пользователь.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/what-is-a-notification-channel/)

### 2. Что минимально нужно `NotificationCompat.Builder`, чтобы показать рабочее уведомление?

Id канала и маленькая иконка составляют жёсткий минимум; заголовок, текст и content intent на тап делают уведомление полезным, а показывает его `notify(id, notification)`.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68102)

### 3. Какие стили уведомлений есть в `NotificationCompat` и какую часть уведомления меняет стиль?

`BigTextStyle`, `BigPictureStyle` и `InboxStyle` меняют только развёрнутый вид, а свёрнутая строка по-прежнему берётся из `setContentTitle` и `setContentText`; `MessagingStyle` и `CallStyle` заменяют ещё и свёрнутый вид.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/which-notification-styles-does-notificationcompat-offer/)

### 4. Как обновить или убрать уже показанное уведомление?

Снова вызвать `notify()` с тем же id (и тегом), чтобы обновить его на месте, и `cancel(id)` или `cancelAll()`, чтобы убрать; id задаёт идентичность уведомления, поэтому он должен быть стабильным для каждой показываемой сущности.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68118)

### 5. Что изменилось с `POST_NOTIFICATIONS` в Android 13 и что делать, если пользователь отказал?

С Android 13 для показа уведомлений нужно runtime-разрешение, которое на новых установках выключено, поэтому его объявляют в манифесте, запрашивают в контексте через Activity Result API и дают контенту другое место, если пользователь отказал.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68103)

### 6. Что определяет громкость уведомления: важность канала, `setPriority` или приоритет сообщения FCM?

На Android 8+ только важность канала; `setPriority` читается лишь ниже API 26, а приоритет FCM определяет, как быстро сообщение пройдёт через Doze, а не как оно будет звучать.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68106)

### 7. Content intent уведомления указывает на этот receiver. На Android 12+ экран так и не открывается. Почему и что делать вместо этого?

```kotlin
// setContentIntent(PendingIntent.getBroadcast(ctx, 0, openIntent, FLAG_IMMUTABLE))
class OpenReceiver : BroadcastReceiver() {
  override fun onReceive(ctx: Context, intent: Intent) {
    val route = intent.getStringExtra("route")
    analytics.log("notification_open", route)
    ctx.startActivity(
      Intent(ctx, MainActivity::class.java)
        .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        .putExtra("route", route)
    )
  }
}
```

Это notification trampoline: у приложений с target API 31+ receiver или сервис, запущенные тапом по уведомлению, не могут стартовать Activity, поэтому запуск молча отбрасывается; направляйте content intent прямо на Activity.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68105)

### 8. Найдите баг: в шторке два уведомления из разных чатов, а тап по любому из них открывает чат с последним сообщением.

```kotlin
fun showChatNotification(ctx: Context, chat: Chat, text: String) {
  val open = Intent(ctx, MainActivity::class.java)
    .putExtra("chat_id", chat.id)
  val pi = PendingIntent.getActivity(
    ctx, 0, open,
    PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
  )
  val notification = NotificationCompat.Builder(ctx, CHANNEL_CHATS)
    .setSmallIcon(R.drawable.ic_stat_chat)
    .setContentTitle(chat.title)
    .setContentText(text)
    .setContentIntent(pi)
    .setAutoCancel(true)
    .build()
  NotificationManagerCompat.from(ctx).notify(chat.id, notification)
}
```

Все чаты получают один и тот же `PendingIntent`: его идентичность определяют request code плюс компонент, action и data интента, но не extras, поэтому `FLAG_UPDATE_CURRENT` перезаписывает `chat_id` и любое уведомление открывает последний чат.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68120)

### 9. Как сгруппировать уведомления под сводкой, чтобы десять результатов давали один звук, а не десять?

Дайте всем уведомлениям одинаковый ключ `setGroup`, покажите одну дополнительную сводку с `setGroupSummary(true)` и поставьте всем `setGroupAlertBehavior(GROUP_ALERT_SUMMARY)`, чтобы оповещала только сводка.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/how-do-you-group-notifications-under-a-summary-so-that-ten-results-produce-one/)

### 10. Эта загрузка обновляет уведомление с прогрессом на каждом чанке. Что услышит пользователь и почему полоса остаётся полной, а текст «Готово» так и не появляется?

```kotlin
suspend fun download(ctx: Context, file: RemoteFile) {
  val nm = NotificationManagerCompat.from(ctx)
  val builder = NotificationCompat.Builder(ctx, "downloads")  // IMPORTANCE_DEFAULT
    .setSmallIcon(R.drawable.ic_stat_download)
    .setContentTitle(file.name)

  file.chunks().collectIndexed { i, chunk ->
    sink.write(chunk)
    builder.setProgress(100, (i + 1) * 100 / file.chunkCount, false)
    nm.notify(DOWNLOAD_ID, builder.build())
  }
  builder.setContentText("Done").setProgress(0, 0, false)
  nm.notify(DOWNLOAD_ID, builder.build())
}
```

Каждый `notify()` в звучащем канале оповещает заново, поэтому телефон каждый раз проигрывает звук на очередном чанке; система ограничивает обновления существующего уведомления примерно пятью в секунду на приложение и молча отбрасывает остальные, включая финальное обновление «Готово», потому что `setProgress(0, 0, false)` от лимита не освобождено.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68119)

### 11. В этом direct reply `getResultsFromIntent` возвращает `null`, а после исправления поле ответа бесконечно крутится. Что не так?

```kotlin
val replyPi = PendingIntent.getBroadcast(
  ctx, 0, Intent(ctx, ReplyReceiver::class.java), PendingIntent.FLAG_IMMUTABLE
)
val action = NotificationCompat.Action.Builder(R.drawable.ic_send, "Reply", replyPi)
  .addRemoteInput(RemoteInput.Builder(KEY_REPLY).setLabel("Message").build())
  .build()

class ReplyReceiver : BroadcastReceiver() {
  override fun onReceive(ctx: Context, intent: Intent) {
    val text = RemoteInput.getResultsFromIntent(intent)
      ?.getCharSequence(KEY_REPLY) ?: return
    SendReplyWorker.enqueue(ctx, text.toString())
  }
}
```

`PendingIntent` неизменяемый, поэтому система не может записать в него введённый текст; а receiver не перепоказывает уведомление, хотя только это завершает состояние «отправка» у поля ответа.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68109)

### 12. Что нужно уведомлению чата, чтобы попасть в раздел «Разговоры» и поддерживать bubbles?

`MessagingStyle` с `Person` у каждого сообщения плюс `setShortcutId`, указывающий на долгоживущий динамический ярлык этого чата; без ярлыка уведомление молча остаётся в обычном разделе.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68107)

### 13. Чем notification-сообщения FCM отличаются от data-сообщений и когда на самом деле вызывается `onMessageReceived`?

Сообщение с блоком `notification` рисует сам FCM SDK, пока приложение в фоне, и `onMessageReceived` пропускается; data-only сообщение всегда приходит в `onMessageReceived`, а уведомление вы собираете сами.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/what-is-the-difference-between-fcm-notification-messages-and-data-messages/)

### 14. Как управлять жизненным циклом регистрационных токенов FCM на клиенте и на сервере?

Токен обозначает одну установку приложения, а не пользователя и не устройство, и может смениться в любой момент, поэтому клиент перезаливает его, как только он отличается от последнего отправленного, а сервер удаляет токены, о которых FCM сообщает `UNREGISTERED`.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/how-do-you-manage-fcm-registration-tokens-over-their-lifetime-on-the-client/)

### 15. Как убрать одноразовый код с экрана блокировки и что вместо вас решают пользователь и администратор?

Вы управляете видимостью уведомления (`VISIBILITY_PRIVATE` с урезанной `setPublicVersion` или `VISIBILITY_SECRET`), а показывает ли экран блокировки содержимое вообще, решает пользователь, а на управляемом устройстве и администратор.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68116)

### 16. Что такое full-screen intent и что изменилось с `USE_FULL_SCREEN_INTENT` в Android 14?

Full-screen intent просит систему запустить Activity поверх экрана блокировки для срочных событий вроде звонков и будильников; с Android 14 это разрешение по умолчанию дают только звонилкам и будильникам, а без него уведомление молча становится обычным heads-up.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68114)

### 17. Пуш из чата приходит, пока пользователь читает именно этот разговор. Что должно произойти и где в архитектуре это решается?

Ничего не должно вибрировать: сообщение попадает в репозиторий, открытый экран обновляется из него, а единственный notification presenter, который знает, что сейчас на экране, решает ничего не показывать.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68112)

### 18. Как `collapse_key`, `ttl` и приоритет сообщения в FCM влияют на доставку и как выбирать их для разных типов сообщений?

`collapse_key` позволяет новому сообщению заменить недоставленное, `ttl` ограничивает срок хранения в FCM, а приоритет решает, будить ли устройство в Doze сейчас или ждать окна обслуживания; если ошибётесь, сообщения чата пропадут, а пуш «водитель приехал» опоздает.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68113)

### 19. Пользователи некоторых OEM-телефонов говорят, что уведомления не приходят, а у вас не воспроизводится. Как найти, где они теряются?

Разбейте путь на отрезки, которые можно посчитать (принято FCM, доставлено на устройство, получено процессом, показано в шторке), потому что «уведомления не приходят» объединяет несколько не связанных поломок, и только одна из них на совести OEM.

[Полный ответ →](https://irbisa.com/ru/topic/android-notifications/#q-68115)
