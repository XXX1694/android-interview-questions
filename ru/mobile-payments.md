# Встроенные покупки и подписки: вопросы на собеседовании

StoreKit 2, Play Billing, права доступа, серверная валидация, восстановление, офферы, тестирование. Middle · 23 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/mobile-payments/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Приложение продаёт месячную подписку, физическую толстовку и запись в барбершоп: что из этого обязано проходить через биллинг стора?

Только месячная подписка. Всё цифровое, что потребляется внутри приложения, обязано идти через StoreKit или Play Billing; физические товары и услуги в реальном мире через биллинг стора проводить запрещено.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69501)

### 2. Пройдитесь по разовой покупке через Play Billing Library: какие вызовы происходят и в каком порядке?

Подключаете один `BillingClient`, получаете `ProductDetails` через `queryProductDetailsAsync`, открываете окно оплаты через `launchBillingFlow`, получаете результат в `PurchasesUpdatedListener`, затем проверяете токен на своём сервере и делаете acknowledge или consume.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69517)

### 3. Как устроена подписка в Google Play (subscription, base plan, offer) и что такое `offerToken`?

Подписка представляет собой продукт, которым владеет пользователь, base plan задаёт её период оплаты, цену и тип продления, а offer означает пробный период или скидку, привязанные к одному base plan. Каждый вариант, доступный пользователю, приходит как `SubscriptionOfferDetails` со своим `offerToken`.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69518)

### 4. Пользователь купил 500 монет, вечное отключение рекламы и месячную подписку: что каждая из этих трёх покупок обязывает делать клиент по-разному?

Монеты списывайте (consume) только после того, как сервер их начислил, разблокировку спрашивайте у стора, а не храните, а состояние подписки читайте с вашего бэкенда.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69502)

### 5. В каких состояниях бывает покупка в Play Billing и почему её нужно подтвердить (acknowledge) за три дня?

`Purchase` бывает `PURCHASED`, `PENDING` или `UNSPECIFIED_STATE`; подтверждённость хранится в отдельном флаге `isAcknowledged`. Покупку, которую не подтвердили и не списали (consume) в течение трёх дней после перехода в `PURCHASED`, Play автоматически возвращает и отзывает.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69504)

### 6. Пейволл показывает цены через раз, а покупки теряются. Что не так с этим кодом?

```kotlin
class PaywallViewModel(app: Application) : AndroidViewModel(app) {
  val prices = MutableStateFlow<List<ProductDetails>>(emptyList())
  private val billing = BillingClient.newBuilder(app)
    .setListener { _, _ -> }
    .enablePendingPurchases(PendingPurchasesParams.newBuilder().enableOneTimeProducts().build())
    .build()
  init {
    billing.startConnection(object : BillingClientStateListener {
      override fun onBillingSetupFinished(result: BillingResult) {}
      override fun onBillingServiceDisconnected() {}
    })
    billing.queryProductDetailsAsync(productQuery()) { _, result ->
      prices.value = result.productDetailsList
    }
  }
}
```

`startConnection` асинхронный, поэтому запрос уходит до подключения к сервису и падает с `SERVICE_DISCONNECTED`. Вдобавок клиент живёт внутри одного экрана с пустым слушателем, и результатам покупок некуда прийти.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69519)

### 7. Эта кнопка включает премиум, когда `launchBillingFlow` вернул `OK`. Что здесь неправильно и какие реальные покупки код пропускает?

```kotlin
fun onBuyClicked(activity: Activity, lifetime: ProductDetails) {
  val params = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(listOf(
      BillingFlowParams.ProductDetailsParams.newBuilder()
        .setProductDetails(lifetime)
        .build()))
    .build()

  val result = billingClient.launchBillingFlow(activity, params)
  if (result.responseCode == BillingResponseCode.OK) {
    prefs.edit { putBoolean("is_premium", true) }
  }
}
```

`OK` от `launchBillingFlow` значит лишь, что окно оплаты открылось, поэтому премиум получит любой, кто его открыл и закрыл. Кроме того, код пропускает все покупки, которые не возвращаются через эту кнопку: отложенные оплаты, процесс, убитый посреди покупки, и покупки, начатые вне приложения.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69503)

### 8. Приложение решает, что разблокировать, по флагу `is_premium` в `SharedPreferences`; пиратство оставим в стороне: что ломается у честных платящих пользователей?

Булев флаг не вмещает четыре вещи, из которых состоит право доступа (чьё оно, до какого момента, с какой платформы и в каком состоянии), поэтому он ломается у платящих задолго до попыток что-то подделать.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69505)

### 9. Клиент передаёт на бэкенд идентификатор покупки: что сервер с ним делает и почему проверить подпись на устройстве недостаточно?

Сервер меняет идентификатор на актуальный взгляд стора на эту покупку. Подпись доказывает лишь то, что данные пришли от стора в момент выдачи, но не то, что покупка ещё действует и что она принадлежит именно этому пользователю.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69506)

### 10. Продления, возвраты и отмены происходят, пока приложение закрыто: как бэкенд о них узнаёт и как обработчик переживает дубликаты?

Оба стора шлют события жизненного цикла на зарегистрированный вами эндпоинт: App Store Server Notifications V2 и Real-time Developer Notifications в Play через Pub/Sub. Уведомление стоит считать поводом перезапросить состояние, а не самим состоянием.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69507)

### 11. Пользователь переустановил приложение, нажал «Восстановить», а вечная разблокировка не вернулась, хотя Play считает, что она куплена. Где искать?

Проверьте, под каким Google-аккаунтом работает Play Store и что это был за продукт: восстановление читает то, чем владеет аккаунт стора, а не то, за что платил ваш аккаунт в приложении. На Android нет API восстановления, есть только `queryPurchasesAsync` и повторная синхронизация с бэкендом.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69508)

### 12. Пользователю вернули деньги через Google Play. Как об этом узнаёт ваш бэкенд и что вы забираете обратно?

Через `voidedPurchaseNotification` в RTDN и, для подстраховки, через Voided Purchases API (`purchases.voidedpurchases.list`). Play никогда не трогает вашу базу, поэтому бэкенд сам отзывает право доступа или забирает начисленную расходуемую валюту.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69520)

### 13. Пользователь заплатил через стор, затем входит в другой аккаунт вашего приложения и ждёт, что подписка приедет туда же. Кому достанется право доступа и как это обеспечить?

Право доступа достаётся первому вашему аккаунту, который заявил покупку стора: платёж принадлежит аккаунту стора, право доступа принадлежит вашему аккаунту, а связь держит уникальный индекс по токену покупки на вашем сервере.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69509)

### 14. На пейволле написано «7 дней бесплатно», но у части пользователей деньги списываются в первый же день. Что не так с этим кодом?

```kotlin
fun buyMonthly(activity: Activity, details: ProductDetails) {
  val offer = details.subscriptionOfferDetails!!.first()
  val params = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(listOf(
      BillingFlowParams.ProductDetailsParams.newBuilder()
        .setProductDetails(details)
        .setOfferToken(offer.offerToken)
        .build()))
    .build()
  billing.launchBillingFlow(activity, params)
}
```

`first()` берёт первую запись из списка: это может быть сам base plan или offer другого base plan, а у пользователя без права на пробный период записи с ним нет. Play списывает ровно по переданному `offerToken`, поэтому текст обещал то, чего в токене не было.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69510)

### 15. Как перевести подписчика Play с месячного плана на годовой и что происходит со старой покупкой?

Купите годовой base plan с режимом замены: внутри одной подписки разрешены только `CHARGE_FULL_PRICE` (списать годовую цену сейчас) и `WITHOUT_PRORATION` (переключить сейчас, новую цену заплатить при продлении). Play создаст новую покупку, у которой `linkedPurchaseToken` указывает на старую.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69521)

### 16. У подписчика посреди цикла истекает карта. Через какие состояния он пройдёт до потери доступа и что приложение показывает в каждом?

Между «продлилась» и «пропала» оба стора прогоняют окно восстановления (повторные списания, опциональный grace period и account hold у Play), и доступ сохраняется только на время grace.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69511)

### 17. Пользователь присылает чек: деньги списаны, приложение по-прежнему показывает пейволл, перезапуск ничего не изменил. Как он получит свой контент?

Начните с номера заказа из чека: оба стора позволяют серверу превратить его в настоящую покупку, поэтому решением будет поиск на сервере и выдача доступа, а не «купите, пожалуйста, ещё раз».

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69515)

### 18. Найдите баг: на экране оплаты $19.99, а с карты покупателя списывается $19.98.

```kotlin
data class CartItem(val sku: String, val price: Double, val qty: Int)

fun totalInCents(items: List<CartItem>): Long {
  val total = items.sumOf { it.price * it.qty }
  return (total * 100).toLong()
}

suspend fun checkout(items: List<CartItem>): PaymentIntent =
  paymentsApi.createPaymentIntent(
    amount = totalInCents(items),  // the gateway takes minor units
    currency = "usd",
  )
```

`price` имеет тип `Double`, и `19.99 * 100` даёт `1998.9999999999998`; `toLong()` отбрасывает дробную часть, а не округляет, поэтому шлюз списывает 1998 центов, то есть на цент меньше, чем показал экран.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69522)

### 19. Вы хотите поднять цену подписки на 30%. Что за вас сделает Google Play и когда текущий подписчик обязан согласиться?

Вы меняете цену base plan: новые покупатели платят сразу, текущие остаются в legacy-когорте, пока вы их не перенесёте. Повышение на 30% по умолчанию opt-in: подписчик должен согласиться до продления, иначе Play отменит подписку. Opt-out есть лишь там, где его разрешает Play.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69512)

### 20. Пользователь оформил подписку на iPhone, а потом открыл ваше Android-приложение и сайт. Где на самом деле живёт ответ «подписчик ли он»?

В вашей собственной базе, по вашему же user id. Транзакция стора служит только доказательством, а порождённая ею запись о праве доступа остаётся единственным, что читают все клиенты.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69513)

### 21. Найдите баг: при нестабильной мобильной сети с некоторых покупателей за один заказ списывают деньги дважды.

```kotlin
suspend fun pay(order: Order): ChargeResult {
  repeat(3) { attempt ->
    try {
      return api.charge(
        ChargeRequest(order.id, order.amountCents),
        idempotencyKey = UUID.randomUUID().toString(),
      )
    } catch (e: IOException) {  // timeout or dropped connection
      delay(1_000L shl attempt)
    }
  }
  throw PaymentUnknownException(order.id)
}
```

Каждый повтор отправляет новый `UUID` в качестве ключа идемпотентности, и шлюз считает каждую попытку новым платежом. Если первый вызов уже списал деньги и потерялся только ответ, повтор списывает их второй раз.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69523)

### 22. Как протестировать продления, возврат и отклонённую карту в Google Play, не потратив денег, и чего такое тестирование никогда не поймает?

С license testers в Play Console, сборкой из тестового трека и тестовыми способами оплаты Play; тестовые подписки продлеваются на ускоренных часах, месяц проходит за 5 минут. Они не воспроизведут реальные интервалы повторных списаний банком, налоги и денежные крайние случаи.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69514)

### 23. Продукт хочет A/B-тест трёх цен на пейволле и еженедельный отчёт по результатам. Что для этого должно появиться в приложении и на сервере?

Цену нельзя задать из ремоут-конфига (цены живут в сторах), поэтому ценовой тест представляет собой серверный выбор между уже существующими product id плюс запись о покупке, которая помнит, какая ветка её породила.

[Полный ответ →](https://irbisa.com/ru/topic/mobile-payments/#q-69516)
