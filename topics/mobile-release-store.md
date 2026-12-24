# Release & Store Review interview questions

App Store Connect, Play Console, review rejections, phased release, forced update, policy. Middle · 16 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/mobile-release-store/)** · [All Android topics](../README.md#all-topics)

### 1. What is the difference between `versionCode` and `versionName`, and what rules does Google Play enforce on each?

`versionCode` is an integer Play uses to order builds and decide what is an update: it must grow with every upload and can never be reused. `versionName` is the free-form string users see, and Play does not check it.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68502)

### 2. Which testing tracks does Google Play offer, and how do they compare to TestFlight?

Play has internal, closed and open testing tracks plus production: internal testing reaches up to 100 testers within minutes, while closed and open releases are reviewed like production. TestFlight splits the same way into internal and external testers.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68503)

### 3. Your new personal Play developer account cannot publish to production yet. What does Google require first?

Personal developer accounts created after 13 November 2023 must first run a closed test with at least 12 testers who stay opted in for 14 consecutive days, and then apply for production access in Play Console.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68519)

### 4. What happens between uploading a build and users being able to download it on Google Play and the App Store?

An upload only hands the binary to the store: it is then processed, reviewed and released, and it can stall or be rejected at each step. Approved does not mean available.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68501)

### 5. What is the difference between an APK and an Android App Bundle, and what does Play do with the AAB you upload?

An APK is an installable package; an AAB is a publishing format that cannot be installed. Play turns it into a base APK plus split APKs per ABI, screen density and language, signs them with the app signing key and serves each device only what it needs.

[Full answer →](https://irbisa.com/topic/mobile-release-store/what-is-the-difference-between-an-apk-and-an-android-app-bundle/)

### 6. Marketing wants a new description and screenshots today, but there is no new build. What can you change on each store without one?

On Play the store listing is published separately from releases, so new text and screenshots go live after a short listing review. On the App Store most metadata belongs to an app version, so you submit a new version even if the code has not changed.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68513)

### 7. What are Google Play's target API level requirements, and how do you prepare for a new Android version?

Every year Play requires new apps and updates to target a recent API level: from 31 August 2026 that is API 36 (Android 16). Miss it and Play refuses the upload, and an app that falls further behind stops being offered to new users on newer devices.

[Full answer →](https://irbisa.com/topic/mobile-release-store/what-are-google-plays-target-api-level-requirements/)

### 8. How do Play's staged rollout and Apple's phased release work, and what does halting do to users who already updated?

Play's staged rollout ships to a percentage of users that you raise by hand; Apple's phased release spreads an update over seven days on a fixed schedule. Halting or pausing stops new users from getting it, but never removes it from phones that already updated.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68506)

### 9. How do you ask for a rating with the Play In-App Review API, and why can you not control whether the dialog appears?

You request a `ReviewInfo` from `ReviewManager` ahead of time and call `launchReviewFlow` at a natural pause; Play decides whether to show the dialog under a hidden quota and never tells you whether the user rated.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68517)

### 10. What are the most common reasons a build is rejected by Google Play or App Store review, and how do you catch them before submitting?

Most rejections are not about code: the reviewer cannot sign in, the metadata does not match the app, a permission or data practice is undeclared, or digital goods bypass store billing. A checklist run against the release build catches nearly all of them.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68505)

### 11. The store rejects your update under a rule you are sure does not apply. How do you handle it?

First reproduce what the reviewer saw on the exact submitted build with a fresh account: most rejections that look wrong come from a reviewer who could not reach the feature. Then reply in the review thread with evidence, and appeal formally only if that fails.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68504)

### 12. Your release build shows an empty product list from `queryProductDetailsAsync` although the products exist in Play Console. What is missing?

Play returns details only for Active products that belong to the same `applicationId` the build runs under, in an app whose build carrying the Billing Library is uploaded to a track; a payments profile is also needed.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68512)

### 13. How do you force users onto a minimum app version on Android, and what changes on iOS?

Keep the minimum supported version on your server and check it at startup; on Android the Play In-App Updates API can then install the update through the immediate flow. iOS has no such API, so the app shows a blocking screen with a link to the App Store.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68510)

### 14. A release at 100% crashes on launch for a third of users. What can you do in the first hour, and what should have existed before?

Neither store can uninstall or downgrade a build already on phones, so the first hour is about stopping new damage (a server-side switch, halting the rollout) while a hotfix with a higher version number goes through review.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68507)

### 15. Play removed your app for a policy violation and installs dropped to zero. What is the recovery path, and what should have existed before?

Rejection, removal, suspension and termination are different states with different exits: a removed app returns after a compliant update, a suspension needs an appeal and counts as a strike, and termination ends every app on the account.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68515)

### 16. How do you make sure store policy deadlines reach your roadmap months ahead instead of blocking a release?

Treat each policy as a dependency with a fixed date: route announcements to a shared inbox, turn each one into a tracked item with an owner the day it appears, and land the change at least two releases before the deadline.

[Full answer →](https://irbisa.com/topic/mobile-release-store/#q-68516)
