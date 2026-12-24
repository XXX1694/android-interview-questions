# Mobile CI/CD (Cross-platform) interview questions

Fastlane, GitHub Actions, signing, TestFlight, Play Internal, build flavors. Senior · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/mobile-cicd/)** · [All Android topics](../README.md#all-topics)

### 1. What is the difference between continuous integration, continuous delivery and continuous deployment, and why does mobile rarely do the last one?

CI builds and tests every merged change; continuous delivery keeps every green build releasable behind one manual step; continuous deployment ships every green build to users automatically. Mobile stops at delivery because store review and user-controlled updates sit in between.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65315)

### 2. What does a CI/CD pipeline for a mobile app look like, from lint to store upload?

A mobile pipeline is really two: a fast lane that must finish while the reviewer is still looking at the PR, and a slow lane that may take an hour.

[Full answer →](https://irbisa.com/topic/mobile-cicd/what-does-a-ci-cd-pipeline-for-a-mobile-app-look-like-from-lint-to-store-upload/)

### 3. What is Fastlane and what does it automate?

Fastlane is a Ruby toolkit that turns the release ritual (build, sign, upload symbols, ship to a test track) into named lanes you run identically on a laptop and in CI.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-5302)

### 4. The release build works on every laptop in the team and fails on a clean CI checkout. What do you check first?

The runner is almost always right: something the build needs is not in the repository, or has a different name once the filesystem stops ignoring case.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65308)

### 5. How do you sign an Android app, and what is Play App Signing?

You sign the AAB with your own upload key; with Play App Signing, Google keeps the app signing key and re-signs the APKs it delivers, so the key that devices verify never sits on a laptop or a CI runner.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-5304)

### 6. How does the pipeline authenticate to Google Play and App Store Connect without anyone's personal account?

Each store gets a machine credential owned by the team rather than a person: a Google Cloud service account invited into the Play Console, and an App Store Connect team API key. Both live in the CI secret store and nowhere else.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65316)

### 7. Google Sign-In works in the APK your CI built and fails for everyone who installed the app from Play. What changed between the two?

Play re-signs your upload with the app signing key, so the certificate fingerprint on a user's device is Google's and not your upload key's, and every integration keyed to that fingerprint has to know both.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65311)

### 8. How does a headless CI runner get and use iOS signing certificates?

The runner fetches the team's certificates and provisioning profiles read-only with `fastlane match` and imports them into a temporary unlocked keychain; signing then works only if the certificate, profile, entitlements and bundle id all agree.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-5303)

### 9. What does each extra build flavor cost your CI, and how do you keep it from multiplying the pipeline?

Android uses `productFlavors`, iOS uses `xcconfig`-backed build configurations selected by schemes, and Flutter's `--flavor` drives both; each added flavor multiplies what CI builds, signs and tests.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-5305)

### 10. Who should set `versionCode` and `CFBundleVersion` in a pipeline, and where does the next value come from?

The build number is pipeline state, not source a human edits: CI derives a value that only ever goes up.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65307)

### 11. Nobody touched the code and Monday's build fails. What drifts on its own in a mobile pipeline?

Almost every unexplained CI failure comes from something nobody pinned: a runner image, a toolchain, or a dependency that resolved to a version which did not exist last week.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65305)

### 12. The first crash report from the release build is a wall of hex addresses. What should the pipeline have done at build time?

Upload the dSYMs, the R8 mapping file and native debug symbols for that exact build from the job that produced the binary, before it ships; a rebuild does not recreate them.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65304)

### 13. How do you keep a UI test suite in CI trustworthy when it is flaky?

Make a red build reliably mean a broken app: remove the cause of each flake, retry a single test rather than the job, and quarantine repeat offenders with an owner.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65306)

### 14. QA signed off on build 812 and the release job then rebuilt from the same tag. Why is that not the same build?

A rebuild is a new binary (a different runner image, a dependency that resolved differently, a new build number), so what ships is not what anyone tested.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65309)

### 15. Your team ships every two weeks, review takes days, and a bad build cannot be recalled. How do you structure branches and releases around that?

Trunk-based development with unfinished work behind flags, a release branch cut on the train's schedule that receives only cherry-picked fixes, and store builds made from tags.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65303)

### 16. The PR pipeline takes forty minutes and the macOS runners cost more than the laptops. Where do you get the time and the money back?

Cancel superseded runs, skip jobs the change does not touch, build debug on PRs, cache by lockfile, shard the tests and move everything that does not need Xcode to Linux; a build scan or Xcode's build timing summary says which pays first.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65301)

### 17. A pull request arrives from a stranger's fork. What stops it from walking away with your signing key?

Secrets have to be unreachable from any code a stranger can change: fork pull requests run without them, and release jobs sit behind a human approval.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65302)

### 18. Someone left the company with a copy of the release keystore and the iOS distribution certificate on their laptop. What can you actually rotate?

On iOS you can revoke and reissue everything, because Apple re-signs what users install from the App Store. On Android, if Play App Signing holds the app signing key, only the upload key leaked and you reset it; if not, the key is the app's identity and cannot be fully replaced.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65313)

### 19. Marketing wants the feature live on both platforms Tuesday morning; Android is approved and iOS is still in review. How do you ship?

Separate shipping from launching: get both binaries to users ahead of the date with the feature dark, then turn it on from the server once both are actually out.

[Full answer →](https://irbisa.com/topic/mobile-cicd/#q-65314)
