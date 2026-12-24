# Analytics & Experiments interview questions

Event taxonomy, funnels, crash-free rate, ANR, tracing, remote config, A/B tests, sampling. Middle · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/mobile-analytics/)** · [All Android topics](../README.md#all-topics)

### 1. What do DAU, MAU and D1/D7 retention mean, and which events does the app need to send to compute them?

DAU and MAU count distinct users active in a day or a 30-day window; D7 retention is the share of users who installed on a given day and came back on day seven. All of them need a stable user id, an install event and one "active" event per session.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68621)

### 2. What is the difference between a feature flag, remote config and an A/B test?

A feature flag is an on/off gate around code you already shipped, remote config is the server-side store that delivers flag values and other parameters, and an A/B test randomly assigns users to variants and measures the difference.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68617)

### 3. Your events are `checkout_button_clicked`, `cart_button_clicked` and eighteen more like them. What is wrong with that taxonomy?

Those twenty names are one event, `button_tapped`, with a `button_id` property. A noun inside an event name is usually a property in disguise, and it turns "which buttons get tapped on this screen" into a twenty-name query.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68601)

### 4. New screens keep shipping without a screen-view event because someone forgot the call. Where should screen tracking live?

In the navigation layer, registered once: the router already sees every destination change, so a new screen is tracked without anyone remembering a line.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68602)

### 5. How do you keep personal data out of analytics events in code, instead of relying on every developer to remember?

Make the event schema the only way to send data: typed events with an allowlist of properties, values limited to enums, ids and numbers, and one scrubbing layer in front of every vendor SDK.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68618)

### 6. Product asks at which checkout step people drop off, and your events cannot answer it. What must every step event carry?

A funnel joins events into one person's single attempt, so every step needs the same user identity, a reliable order and an id for that attempt. Step names alone give you five unrelated counts.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68603)

### 7. How do you test that the app sends the right analytics events?

Hide the vendor SDK behind your own `Analytics` interface, assert on a fake in unit and UI tests, and check the real pipeline by hand in Firebase DebugView before release. Events are a contract with the analysts, so they deserve tests like an API.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68619)

### 8. Users ride a tunnel for forty minutes and force-quit the app at the end. What must the analytics client do so those events still arrive?

Each event must be persisted to disk right after `track()` (on a background writer, never the main thread), and the queue must survive process death, retry with backoff and delete rows only after the server accepts them. An in-memory list loses the whole session on force-quit.

[Full answer →](https://irbisa.com/topic/mobile-analytics/users-ride-a-tunnel-for-forty-minutes-and-force-quit-the-app-at-the-end/)

### 9. A batch upload times out, the client retries it, and purchases jump six percent overnight. How do you make retries safe?

Give every event its own id when `track()` is called, store it with the event, and let the server drop duplicates by that id. Then the client can retry as often as it likes.

[Full answer →](https://irbisa.com/topic/mobile-analytics/a-batch-upload-times-out-the-client-retries-it-and-purchases-jump-six-percent/)

### 10. A user's device clock is two days fast and their events land in the future. Which timestamp does analysis use?

Send both: client time to order events within a session, server time to correct it. The server measures each device's clock skew at upload and shifts every event by it, so a clock two days fast is cancelled out.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68605)

### 11. The dashboard shows 99.9% crash-free sessions and 99.5% crash-free users for the same release. Why do they differ, and which one do you alert on?

They divide by different things: a user counts as crashed for the whole window if any one of their sessions crashed, so crash-free users is almost always the lower number. Alert on crash-free sessions per release; report crash-free users to product.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68607)

### 12. Crashlytics says 99.9% crash-free, yet the store reviews say the app freezes. Where do those freezes show up?

A freeze is the OS deciding the app is unresponsive, so the record comes from the platform, not your crash handler: Play vitals and `ApplicationExitInfo` on Android. The crash-free figure never includes them.

[Full answer →](https://irbisa.com/topic/mobile-analytics/crashlytics-says-99-9-crash-free-yet-the-store-reviews-say-the-app-freezes/)

### 13. A support ticket says an upload silently failed on one phone, and the crash dashboard shows nothing. What do you record so the next one is reproducible?

Report the caught error as a non-fatal with a distinct exception type, and attach breadcrumbs and custom keys around it. A stack trace without the state that produced it cannot be reproduced.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68609)

### 14. You flipped a kill switch an hour ago, yet fresh installs still run the broken feature at first. Why?

Until a fetched config is activated, every read returns the defaults compiled into the app. A fresh install has nothing cached, so it runs on those defaults until its first activation, and a kill switch that defaults to "on" keeps the feature on.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68611)

### 15. A 50/50 experiment reads 60/40 on the dashboard and the lift looks like noise. Where did assignment and exposure go wrong?

A split that differs from the configured one is a sample ratio mismatch (SRM), and on mobile the most common cause is the exposure event, not the bucketing. Until the ratio is fixed, no metric from the test can be trusted.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68612)

### 16. A tap feels slow and ends in a backend span, but the app trace and the server trace are two unrelated traces. How do you join them?

Propagate trace context over the network: the app opens a root span at the tap and sends its ids in a W3C `traceparent` header, so the server's span becomes a child in the same trace instead of starting a new one.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68610)

### 17. Product wants to read the 5% staged rollout as an A/B test against last week's build. What do you tell them?

A staged rollout has no control group: it compares different people in different weeks, so every difference mixes the change with who updates early and with whatever else happened that week. Use it to catch crashes, not to measure lift.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68613)

### 18. The variant lifted checkout conversion 3% but cold start regressed 80 ms. Do you ship it?

Not yet: check the result by device tier first. A net +3% can hide a loss on low-end phones, where 80 ms may become 300; ship if the lift holds there and cold start stays inside the guardrail agreed before launch.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68614)

### 19. Your analytics bill tripled the month you added an impression event. Which sampling cuts it without quietly breaking the funnel?

Aggregate on the device first, and if you still must sample, sample users, not events. A coin flip per event keeps step one for one person and step three for another, so every conversion rate built from it is wrong.

[Full answer →](https://irbisa.com/topic/mobile-analytics/your-analytics-bill-tripled-the-month-you-added-an-impression-event/)

### 20. A fifth of users decline analytics consent and the DAU chart drops that day. What can you still measure, and what happens to events already queued?

Measure from the consented cohort and compare rates, not counts, plus modelled totals from Consent Mode; hold queued events until the user answers, send only the granted categories, and delete them on refusal.

[Full answer →](https://irbisa.com/topic/mobile-analytics/#q-68616)
