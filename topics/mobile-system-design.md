# Mobile System Design interview questions

Offline-first, sync, pagination, caching, modularization, feature toggles. Senior · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/mobile-system-design/)** · [All Android topics](../README.md#all-topics)

### 1. In a mobile system design round, how do you structure the 45 minutes so you cover what the interviewer is grading?

Clarify scope first, then define the API and data model, sketch the client architecture, go deep on the two or three hardest parts of this product, and close with cross-cutting concerns and trade-offs. Interviewers grade structure and judgement, not a complete diagram.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65118)

### 2. You like a post on the detail screen, go back, and the feed still shows it unliked. What is wrong with the architecture?

Two screens hold two copies of the same post, so the like updates one copy and the other never hears about it. The fix is not to notify the feed but to give the post one home: a store that both screens observe.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65107)

### 3. How do you design search-as-you-type so it stays responsive without hammering the backend?

Debounce the input, cancel the previous request when a new query arrives, and show local results while the network catches up. That keeps the screen responsive and sends the backend one request per pause, not one per keystroke.

[Full answer →](https://irbisa.com/topic/mobile-system-design/how-do-you-design-search-as-you-type-so-it-stays-responsive-without-hammering/)

### 4. Product wants every screen fresh, and the app still fires forty requests on cold start. How do you decide what to cache and for how long?

Freshness is decided per resource, not with one app-wide number: sort each endpoint by how bad it is to show it stale, and give each class its own cache policy.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65108)

### 5. Opening the profile screen fires seven requests and it stays blank until the slowest one returns. What do you change, on both sides?

First paint must not wait for the slowest of seven calls: collapse the round trips into one screen-shaped endpoint, and render each section as soon as its own data arrives.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65109)

### 6. iOS shows one order total, Android shows another, and the emailed receipt shows a third. What went wrong in the design?

Three clients are each computing a number that only one system may own: the total must be calculated once, on the server, and only displayed everywhere else.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65110)

### 7. A limited offer must end at midnight, but some users see it for another day. Which clock can the app trust?

Not the device clock: the wall clock can be changed by the user, drifts and jumps, so anything with a deadline or an ordering must be anchored to server time. The app uses three clocks for three different jobs.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65113)

### 8. Six months after a release, people are still opening that old build. What does that force you to design differently?

You cannot retire a shipped mobile build, so every API change must stay compatible with clients you no longer control, and the important levers must live on the server rather than in the binary.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65104)

### 9. How would you design the feed screen of an Instagram-like app so scrolling feels continuous and survives rotation and process death?

Read the feed only from the local database, request the next page a few rows before the end with one request in flight, de-duplicate by id, and persist the pages and the cursor, so scrolling never stops and rotation or process death costs nothing.

[Full answer →](https://irbisa.com/topic/mobile-system-design/how-would-you-design-the-feed-screen-of-an-instagram-like-app-so-scrolling/)

### 10. How do you run feature flags and remote config in a large app without ending up with hundreds of stale branches?

A feature flag is a switch that turns code on or off without a release, and the danger is that flags pile up: every flag needs an owner, an expiry date and a planned deletion.

[Full answer →](https://irbisa.com/topic/mobile-system-design/how-do-you-run-feature-flags-and-remote-config-in-a-large-app-without-ending-up/)

### 11. Design an in-app cache with memory and disk layers: how do you implement LRU eviction, size limits and thread safety?

Two tiers behind one interface: a small in-memory LRU bounded by bytes, not by entry count, and a larger disk LRU; reads go memory → disk → network and promote on a hit. LRU itself is a hash map plus a doubly linked list, which `LinkedHashMap` with `accessOrder = true` already is.

[Full answer →](https://irbisa.com/topic/mobile-system-design/design-an-in-app-cache-with-memory-and-disk-layers/)

### 12. How would you design an offline-first app: local source of truth, sync on an unreliable network, and conflict handling?

The UI reads only the local database and the network only refreshes it. Writes land locally first and go into an outbox that a background worker drains, and the server, not the client, detects conflicts by comparing versions.

[Full answer →](https://irbisa.com/topic/mobile-system-design/how-would-you-design-an-offline-first-app/)

### 13. How would you design a chat app like WhatsApp: transport, delivery states, the offline queue and message history?

The local database is the source of truth for the screen, a WebSocket delivers live events, REST pages the history, and every outgoing message gets a client id so it shows at once and is matched with the server copy when the ack arrives.

[Full answer →](https://irbisa.com/topic/mobile-system-design/how-would-you-design-a-chat-app-like-whatsapp/)

### 14. How would you design an image-loading library like Coil or Glide?

A request pipeline: key → memory cache → disk cache → network, then decode at the target size off the main thread, all tied to the view's lifecycle so a recycled row cancels its old request. Most of the design is about memory and cancellation, not the download.

[Full answer →](https://irbisa.com/topic/mobile-system-design/how-would-you-design-an-image-loading-library-like-coil-or-glide/)

### 15. Design a vertical short-video feed like TikTok or Reels: prefetching, a pool of players, caching segments, and starting playback instantly on swipe.

A `VerticalPager` over a paged list of clips, a pool of three `ExoPlayer`s bound to the current clip and its neighbours, and a preload manager that keeps the first seconds of nearby clips in memory and on disk, so a swipe lands on a clip whose data and first frame are already there.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65119)

### 16. Design a download and upload manager for large files: queueing, retries, resume and progress that survive the app being killed.

Persist every transfer as a row in a queue, run it as durable background work the OS resumes after process death, move bytes in resumable chunks, and expose progress from that row. The UI observes the queue; it never owns the transfer.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65112)

### 17. How would you design a networking library for an Android app, along the lines of OkHttp and Retrofit?

Split it into a typed API layer that builds immutable requests, a chain of interceptors holding the cross-cutting rules (auth, retries, logging, caching), and a transport that owns connections and threads. Every call is cancellable and fails with a few typed errors.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65120)

### 18. Design an analytics and logging SDK for the app: batching, an offline buffer, sampling and swapping vendors.

A typed `track()` that only appends to a local queue; a separate uploader batches by count or time, survives process death and fans out to vendor adapters behind your own interface. Callers never touch a vendor SDK, so swapping one or scrubbing PII is a change in one place.

[Full answer →](https://irbisa.com/topic/mobile-system-design/design-an-analytics-and-logging-sdk-for-the-app/)

### 19. When is server-driven UI worth it, and what goes wrong when a team takes it too far?

Server-driven UI means the backend sends a description of a screen and the client renders it from a fixed set of components it already ships. It pays off when layout and content must change faster than store releases allow: home screens, promo carousels, onboarding.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65105)

### 20. How would you design the client of a ride-hailing or nearby-friends app that shows live locations without draining the battery?

Split it into publishing your own location and watching other people's: publish through the fused provider with accuracy that follows the trip state, send only meaningful moves over one connection, and animate others' markers between sparse updates instead of asking for more.

[Full answer →](https://irbisa.com/topic/mobile-system-design/#q-65117)

### 21. How would you structure a super-app where a dozen teams ship features into one Android app?

Make each feature a pair of modules that talks to others only through small `api` modules and a few shared core modules, with the `:app` shell wiring everything through DI and navigation. The goal is team ownership and a small blast radius; build speed follows from a wide, shallow graph.

[Full answer →](https://irbisa.com/topic/mobile-system-design/how-would-you-structure-a-super-app-where-a-dozen-teams-ship-features-into-one/)
