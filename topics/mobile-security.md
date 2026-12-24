# Mobile Security (Cross-platform) interview questions

Keychain/Keystore, secure storage, certificate pinning, jailbreak/root, App Transport Security. Senior · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/mobile-security/)** · [All Android topics](../README.md#all-topics)

### 1. Which OWASP Mobile Top 10 risks do you actually check for in an Android app?

I use the OWASP Mobile Top 10 (2024) as a checklist of controls: no embedded secrets or plain-text storage, authorization on the server, TLS without trust-all, validated deep links and non-exported components, vetted SDKs, and R8 as a cost-raiser only.

[Full answer →](https://irbisa.com/topic/mobile-security/which-owasp-mobile-top-10-risks-do-you-actually-check-for-in-an-android-app/)

### 2. What is the difference between hashing, encryption and encoding, and where does the encryption key live on Android?

Encoding changes the format and anyone can reverse it, encryption hides data from anyone without the key, and hashing is a one-way fingerprint that cannot be reversed at all. On Android the encryption key lives in the `AndroidKeyStore`, never in the code.

[Full answer →](https://irbisa.com/topic/mobile-security/what-is-the-difference-between-hashing-encryption-and-encoding/)

### 3. How do you keep an API key out of git and out of the APK, and when is hiding it not enough?

Keep it out of git by reading it from `local.properties` or a CI secret at build time. Anything compiled into the APK is still public, so a key that grants real power stays on your server and the app calls your backend instead.

[Full answer →](https://irbisa.com/topic/mobile-security/how-do-you-keep-an-api-key-out-of-git-and-out-of-the-apk/)

### 4. A release build turns out to be talking to the staging server over plain http. What is supposed to stop that on each platform, and who switched it off?

Both platforms block cleartext HTTP by default, so a release build that sends it carries an opt-out somebody committed: an Android network security config, or an ATS exception in `Info.plist`.

[Full answer →](https://irbisa.com/topic/mobile-security/a-release-build-turns-out-to-be-talking-to-the-staging-server-over-plain-http/)

### 5. How does the app decide a server certificate is genuine, and how do you pin it on Android?

The TLS stack checks that the certificate chain is signed up to a root CA the device trusts, is within its validity dates and names the host you dialled. Pinning narrows that further: only a certificate carrying a public key you shipped is accepted.

[Full answer →](https://irbisa.com/topic/mobile-security/how-does-the-app-decide-a-server-certificate-is-genuine/)

### 6. A teammate added this so the app works against a staging server with a self-signed certificate. What does it do to the release build?

```kotlin
val trustAll = object : X509TrustManager {
    override fun checkClientTrusted(chain: Array<X509Certificate>, authType: String) {}
    override fun checkServerTrusted(chain: Array<X509Certificate>, authType: String) {}
    override fun getAcceptedIssuers(): Array<X509Certificate> = arrayOf()
}

val sslContext = SSLContext.getInstance("TLS").apply {
    init(null, arrayOf(trustAll), SecureRandom())
}

val client = OkHttpClient.Builder()
    .sslSocketFactory(sslContext.socketFactory, trustAll)
    .hostnameVerifier { _, _ -> true }
    .build()
```

It switches off TLS authentication completely: any certificate from anyone is accepted for any hostname, so whoever sits on the network path can read and change every request. If the code lives in `src/main`, it ships to production.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65217)

### 7. Find the bug: with this pinning in place, a proxy whose CA sits in the test phone's system store still decrypts every API call.

```kotlin
private const val BASE_URL = "https://api.example.com/v1/"

private val pinner = CertificatePinner.Builder()
    .add("example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")  // current key
    .add("example.com", "sha256/BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=")  // backup key
    .build()

val client = OkHttpClient.Builder()
    .certificatePinner(pinner)
    .build()
val api: ShopApi = Retrofit.Builder()
    .baseUrl(BASE_URL)
    .client(client)
    .addConverterFactory(MoshiConverterFactory.create())
    .build()
    .create(ShopApi::class.java)
```

The pins are registered for `example.com`, but the client calls `api.example.com`. OkHttp matches pins by exact hostname, finds none for that host and silently skips the check, so any certificate the device trusts is accepted.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65219)

### 8. This helper encrypts the user's token before it is saved. What is wrong with it?

```kotlin
object TokenCrypto {
    private val key = SecretKeySpec("k3y-f0r-t0k3ns!!".toByteArray(), "AES")
    private val iv = IvParameterSpec(ByteArray(16))

    fun encrypt(token: String): String {
        val cipher = Cipher.getInstance("AES/CBC/PKCS5Padding")
        cipher.init(Cipher.ENCRYPT_MODE, key, iv)
        val bytes = cipher.doFinal(token.toByteArray())
        return Base64.encodeToString(bytes, Base64.NO_WRAP)
    }
}
```

The key is compiled into the APK, so anyone who unpacks the app can decrypt every user's token; the fixed all-zero IV and the missing integrity check make it weaker still.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65216)

### 9. Your HTTP logger already redacts `Authorization`, yet a refresh token turns up in a crash report. Where else do tokens leak into logs?

Anywhere an object holding the token is turned into a string: a data class's generated `toString()`, an exception message, a crash breadcrumb or an SDK's own debug log. All of those leave the device with the report.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65208)

### 10. How do you keep sensitive content out of screenshots, screen recordings and the clipboard?

Set `FLAG_SECURE` on the window to block screenshots, blank recordings and the Recents thumbnail, and mark copied secrets with `EXTRA_IS_SENSITIVE` and clear them after a timeout. You cannot stop someone photographing the screen.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-5205)

### 11. A user says a fake dialog appeared on top of your payment screen and they tapped Confirm through it. What could the app have done about that?

This is tapjacking: another app draws over yours and the user's tap lands on your button. Set `filterTouchesWhenObscured` on security-relevant views so touches are dropped while another window covers them; it is off by default.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65210)

### 12. Any app on the device can register your `myapp://` scheme. What breaks because of that, and what has to be true before you act on an inbound link?

A custom scheme like `myapp://` is not owned by anyone, so another app can receive links meant for you. Treat every inbound link as attacker-controlled input to an endpoint anyone on the device can call.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65202)

### 13. Find the bug in this deep link handler that opens a partner page in a `WebView` with the user's token.

```kotlin
class PartnerWebActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // myapp://web?url=https://shop.example.com/offer/42
        val url = intent.data?.getQueryParameter("url") ?: return finish()
        val host = Uri.parse(url).host.orEmpty()
        if (!host.endsWith("example.com")) return finish()

        val webView = WebView(this).also { setContentView(it) }
        webView.loadUrl(url, mapOf("Authorization" to "Bearer ${session.accessToken}"))
    }
}
```

`endsWith("example.com")` also accepts `evilexample.com`, a domain anyone can register. Any web page or app can fire `myapp://web?url=https://evilexample.com/` and the activity opens the attacker's page with the user's access token in the `Authorization` header.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65218)

### 14. Testers delete the app, install it again, and are still signed in as the previous user. Why does that happen on iOS and not on Android?

Deleting an iOS app does not delete its Keychain items. The app container goes, the entries stay, so the next install finds the old refresh token and silently restores the previous session.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65209)

### 15. What is the Play Integrity API, what does it attest, and why trust it over a client-side root check?

Play Integrity gives your server a Google-signed verdict on a request: is this the binary Play distributed, does the device pass integrity checks, is the user licensed. A root check runs inside the attacker's process and returns whatever they hook it to return.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-5203)

### 16. Product wants to drop passwords and ship passkeys. What has to exist on your domain, on the server and in the app before that works?

A passkey is a key pair bound to your domain and held by the platform, so the app never handles a shared secret and a phishing site has nothing to collect. Your domain must vouch for the app, your server must run the WebAuthn ceremony, and the app calls the platform API.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65204)

### 17. Where does a private key actually live on Android and iOS, and how do you guarantee it cannot be extracted?

Generate the key inside secure hardware and never hold it yourself: the Android Keystore and the iOS Secure Enclave only let your app ask the key to sign or decrypt, and key attestation lets your server verify that this is really the case.

[Full answer →](https://irbisa.com/topic/mobile-security/where-does-a-private-key-actually-live-on-android-and-ios/)

### 18. Your app unlocks itself when the biometric API returns true. What is wrong with that, and what does a correct flow look like?

A biometric API that returns `true` proves nothing: whoever can patch the app can patch the boolean. In a correct flow the biometric unlocks a key, so a successful decryption is the proof and there is no branch to flip.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65201)

### 19. An attacker decompiles your APK with jadx, patches out a check and re-signs it. What does R8 actually hide, and how do you detect repackaging or Frida hooks?

R8 renames your classes and members and strips unused code, but strings, framework calls, resources and the logic itself stay readable, so patching out a check is an afternoon's work. Any detection runs in a process the attacker controls, so it is a signal for the server, which makes the decisions.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65220)

### 20. The device storage is already encrypted by the OS. When does encrypting your own files actually add anything?

Device encryption (file-based on Android, Data Protection on iOS) protects a phone that is off or not yet unlocked after boot. After that your files are readable by anything running as your app, so app-level encryption helps only when its key has a property the OS key lacks.

[Full answer →](https://irbisa.com/topic/mobile-security/the-device-storage-is-already-encrypted-by-the-os/)

### 21. Your WebView exposes a `@JavascriptInterface` object so the page can fetch the auth token. What is wrong with that, and what replaced it?

A JavaScript interface is attached to the WebView, not to an origin. Every frame of every page it ever loads (a redirect, an ad iframe, an injected script) can call it, so the bridge is an unauthenticated public API of your app.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65211)

### 22. A user logs out from the web after losing their phone, but the API accepts the phone's access token for another hour. What is the design mistake?

The access token is self-contained, like a JWT: the API trusts it until it expires and never asks the server whether the session still exists, so logout has to be a server-side revocation, not a local wipe.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65213)

### 23. Fraud asks you to stop one phone from claiming the free trial ten times. What can you actually use as a device identity in 2026?

There is no stable hardware identifier available to apps any more, so reshape the requirement: ask whether this device has already claimed the trial, not who this device is, and keep that fact on the server.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65212)

### 24. A dependency three levels down starts sending data to a host you have never heard of. What in your build and release process is supposed to catch that?

Nothing at runtime will catch it: a library runs in your process with your permissions, your files and your Keystore keys. The controls that work live in the dependency graph, the build and the release review.

[Full answer →](https://irbisa.com/topic/mobile-security/#q-65214)
