# AI Features in Mobile Apps interview questions

On-device vs server inference, token streaming UI, structured output, latency, cost, privacy. Senior · 17 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/mobile-ai-features/)** · [All Android topics](../README.md#all-topics)

### 1. How do you choose between an on-device model (Gemini Nano, LiteRT) and a server model for a feature like "Summarise this thread"?

Default to the server path, because it works on every device, and use the on-device model only for bounded, short or private tasks, and only when the availability check passes. Local is free, private and offline, but the model is small and only recent hardware has one.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69701)

### 2. This chat sends the whole history on every turn. What happens to cost and latency by turn 50, and how do you fix it?

```kotlin
class ChatViewModel(private val api: ChatApi) : ViewModel() {
  private val history = mutableListOf<Message>()

  fun send(text: String) = viewModelScope.launch {
    history += Message("user", text)
    val reply = api.complete(history)   // the whole conversation, every turn
    history += Message("assistant", reply)
  }
}
```

Every turn re-sends and re-bills all earlier turns, so input tokens grow each turn, total spend grows roughly quadratically, time to first token creeps up, and at some point the request overflows the context window and fails. Budget the window in tokens, not messages.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69709)

### 3. This adapter turns an SSE token stream into a `Flow`. What is wrong with it?

```kotlin
fun streamAnswer(client: OkHttpClient, request: Request): Flow<String> = callbackFlow {
  val listener = object : EventSourceListener() {
    override fun onEvent(eventSource: EventSource, id: String?, type: String?, data: String) {
      trySend(data)
    }
    override fun onFailure(eventSource: EventSource, t: Throwable?, response: Response?) {
      close(t)
    }
  }
  EventSources.createFactory(client).newEventSource(request, listener)
}
```

It never calls `awaitClose`, so `callbackFlow` fails at runtime with `IllegalStateException` and nothing cancels the `EventSource`; it also never completes the flow on a normal end of stream and can silently drop tokens when the buffer fills.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69710)

### 4. Find the bug: English answers stream fine, but Russian ones sometimes show `�` in the middle of a word.

```kotlin
// The endpoint streams the answer as plain text over chunked HTTP.
fun streamAnswer(body: ResponseBody): Flow<String> = flow {
  val buf = ByteArray(1024)
  body.byteStream().use { input ->
    while (true) {
      val n = input.read(buf)
      if (n == -1) break
      emit(String(buf, 0, n, Charsets.UTF_8))
    }
  }
}.flowOn(Dispatchers.IO)
```

Each network chunk is decoded on its own, so a Cyrillic letter or an emoji whose UTF-8 bytes straddle two chunks is cut in half, and both halves turn into `�`. ASCII is one byte per character, which is why English never breaks.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69716)

### 5. Your streaming answer stutters as tokens land, and the list keeps jumping while the text grows. What do you change?

One token is not one UI update. Buffer the deltas, flush them on a frame cadence, append into a single text node, and auto-scroll only while the user is already at the bottom.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69703)

### 6. The user hits back halfway through a generation. What actually has to happen on the client, and what does the server still need from you?

The cancellation must reach the socket: closing the response body is what stops the meter. And the partial text already on screen is state, so save it before the scope dies.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69704)

### 7. What time to first token should a streaming AI screen aim for, and which ways of hiding the wait are honest?

Time to first token is the number that matters: about 100 ms feels instant, a second is fine if the tap was acknowledged, and after a few seconds people leave. Once tokens are moving, total duration barely matters, because reading is slower than generation.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69707)

### 8. How do you run your own LiteRT (TensorFlow Lite) model on Android, and what does a GPU delegate change?

Load the `.tflite` file memory-mapped into one `Interpreter`, reuse it, and run it off the main thread. A delegate moves supported ops from the CPU to the GPU or NPU: faster and lighter on battery for large models, at the cost of init time and silent per-op fallback.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69713)

### 9. What do Google Play and the App Store require from an app with a generative AI feature?

Both treat generated output as your content: you must prevent and moderate harmful output and let users report it inside the app, and you must disclose and get consent before personal data goes to a third-party AI provider.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69715)

### 10. How does function calling (tool use) work in a mobile assistant, and which tools should run on the device?

The model never executes anything: it returns a tool name with JSON arguments, your code validates and runs it, and you send the result back so the model can continue. The app decides what is callable and what needs the user's confirmation.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69711)

### 11. Why must LLM calls go through your backend instead of the app holding the vendor key, and what must that proxy own beyond hiding the key?

A vendor key inside the APK is public: anyone can extract it. But a proxy that only hides the key and forwards whatever body the client sends is still an open inference endpoint billed to you, so the server must own the prompt, the model and each user's budget.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/why-must-llm-calls-go-through-your-backend-instead-of-the-app-holding/)

### 12. Your assistant summarises emails and can call tools. How do you defend it against prompt injection?

Treat everything the model reads as untrusted input that may carry instructions, and assume some injections will succeed: limit what a hijacked model can do instead of trusting the prompt to resist.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69712)

### 13. You ask the model for JSON and want fields to appear as they arrive. What do you do with a half-written object, and what does an unfinished field look like on screen?

Parse only a complete object as final, and treat every earlier prefix as layout hints. Ask the vendor for schema-constrained output and stream the prefix into a mirror type with all-nullable fields.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69705)

### 14. Find the bug: a user switches apps mid-summary, comes back, and the summary starts over on a blank screen; the bill shows two generations.

```kotlin
class SummaryViewModel(api: AssistantApi, threadId: String) : ViewModel() {
  val summary: StateFlow<String> = api.stream(SummarizeRequest(threadId))
    .runningFold("") { text, delta -> text + delta }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), "")
}

@Composable
fun SummaryScreen(vm: SummaryViewModel) {
  val summary by vm.summary.collectAsStateWithLifecycle()
  MarkdownText(summary)
}
```

`WhileSubscribed(5_000)` cancels the upstream 5 s after the screen stops collecting and runs it again for the next subscriber, so every return from the background starts a new paid generation from `""`, even when the summary had already finished.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69717)

### 15. The app is killed mid-answer and the user comes back an hour later. What do you restore, what do you re-send, and what must never go twice?

Store the conversation as durable turns with ids and treat the ViewModel as a projection of them. On return, ask the server about the generation you already started instead of starting it again.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69706)

### 16. The on-device model weighs 1.2 GB and your app download cannot. How do those bytes get onto the phone, and when do you delete them?

Weights are content, not code: they arrive through the platform's asset-delivery channel, they version with the code that reads them, and they are a cache the system may reclaim, so the feature must keep working while they are missing.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/the-on-device-model-weighs-1-2-gb-and-your-app-download-cannot/)

### 17. The model answers differently on every run. How do you test an AI feature before release and know it still works after?

Split it: everything around the model is ordinary deterministic code tested against a fake model, and the model's quality is measured statistically with an eval set and graders, re-run on every prompt or model change.

[Full answer →](https://irbisa.com/topic/mobile-ai-features/#q-69714)
