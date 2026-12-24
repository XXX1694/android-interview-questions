# Git & Team Workflow interview questions

libs.versions.toml conflicts, the Gradle wrapper, cherry-picks into a Play staged rollout, versionCode mistakes, keystore leaks, ktlint hooks. Junior · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/android-git-workflow/)** · [All Android topics](../README.md#all-topics)

### 1. Creating a branch in Android Studio is instant even in a 2 GB repository. What does a branch actually store, and how do commits and `HEAD` relate to it?

A **branch** stores nothing but the hash of one commit, so creating it copies no code; each commit is a full snapshot that points to its parent, and `HEAD` names the branch you are on.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76001)

### 2. What is `origin/main`, and how do `git fetch` and `git pull` (or Android Studio's Update Project) each move it and your local `main`?

`origin/main` is a **remote-tracking branch**: your clone's record of where `main` was on the server at the last fetch. `git fetch` moves only that record, while `git pull` and Update Project fetch and then merge or rebase the new commits into your local branch.

[Full answer →](https://irbisa.com/topic/android-git-workflow/what-is-origin-main-and-how-do-git-fetch-and-git-pull-or-android-studios-update/)

### 3. What is the difference between `git merge` and `git rebase` when you bring `main` into your `feature/compose-cart` branch, and when does a rebase do harm?

**Merge** joins the two histories with one merge commit and changes none of your commits, while rebase replays your commits on top of the new `main` as fresh commits with new hashes: a straight history, but a rewritten one.

[Full answer →](https://irbisa.com/topic/android-git-workflow/what-is-the-difference-between-git-merge-and-git-rebase-when-you-bring-main/)

### 4. Two branches added entries to `res/values/strings.xml` and `AndroidManifest.xml`, and both files conflict. How do you resolve them in Android Studio?

Open the **merge tool** from the Merge Conflicts dialog, accept both sides' new `<string>` entries and manifest elements, then build: the resource and manifest mergers catch the duplicates and broken XML a text merge lets through.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76004)

### 5. A crash fix merged into `main` must ship in `release/5.2`, now in a staged rollout on Google Play. How do you move it with `git cherry-pick`, and why not merge `main`?

**`git cherry-pick -x <sha>`** copies just that commit onto `release/5.2` as a new commit, while merging `main` would also ship every unfinished feature that landed after the branch was cut.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76005)

### 6. Which files of an Android project are committed and which are ignored, and why is `gradle-wrapper.jar` committed even though it is a binary?

Commit the sources, Gradle scripts, `gradle/libs.versions.toml` and the **Gradle wrapper**, and ignore `local.properties`, `.gradle/`, `build/` and signing files; `gradle-wrapper.jar` is committed because `./gradlew` needs it to download the pinned Gradle version on a fresh clone or CI runner.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76006)

### 7. Your branch and `main` both changed `gradle/libs.versions.toml`, with a conflict in `[versions]`. How do you resolve it, and what do you run before committing?

Resolve the **version catalog** by intent, line by line: keep both sides' new entries, and where both changed one version keep the newer unless the other side pinned it back on purpose; then build, and regenerate lock or verification files instead of merging them.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76007)

### 8. The last pushed commit on `main` set `versionCode = 412` by mistake, and teammates have pulled it. What does each option below do, and which would you use?

```shell
# main is pushed and teammates have pulled it:
#   c9 Bump versionCode to 412   <- HEAD (app/build.gradle.kts)
#   b8 Add order history screen

# A: fix the number, then
git commit --amend -a && git push --force
# B
git reset --hard HEAD~1 && git push --force
# C
git revert HEAD && git push
```

A and B rewrite `main`: they replace or remove `c9` and force-push, so every teammate who pulled it now holds a commit the server no longer has. **`git revert`** (C) adds a new commit that undoes `c9` and is the only safe choice on a shared branch.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76008)

### 9. After rebasing a branch your teammate also pushes to, why can `git push --force` lose their commit, and how do `--force-with-lease` and `--force-if-includes` help?

`--force` replaces the remote branch with yours whatever it holds, so a commit your teammate pushed after your last fetch simply disappears; **`--force-with-lease`** pushes only if the remote branch is still where your remote-tracking ref says it was.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76009)

### 10. You deleted `feature/offline-sync` with `git branch -D` before it was ever pushed. How do you get the branch back?

Deleting a branch removes only its name, while the commits stay until garbage collection: **`git reflog`** shows the hash `HEAD` was on when you last worked there, and `git branch feature/offline-sync <sha>` restores the branch.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76010)

### 11. `PriceFormatterTest` fails on `main`, and any of the last 80 commits could be the cause. How do you find it with `git bisect run` and Gradle?

Start **`git bisect run`** with a script that runs only that test through Gradle: Git checks out the midpoint, reads the exit code as good or bad and halves the range, so 80 commits cost about seven builds.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76011)

### 12. How do Conventional Commits help an Android release, and why should `versionCode` never be derived from commit messages?

**Conventional Commits** give each subject a type (`feat`, `fix`, `perf`, `feat!`), so a tool can propose the next `versionName` and draft the changelog; `versionCode` is a separate integer that Play requires to grow with every upload, so CI takes it from a counter.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76012)

### 13. What makes an Android pull request easy to review, and how do screenshot tests change what reviewers look at?

Keep the pull request small and single-purpose, say why it exists and how you tested it, and let **screenshot tests** such as Paparazzi or Roborazzi show every UI change as an image diff, so reviewers judge pixels at a glance and spend their reading on logic.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76013)

### 14. A Compose migration branch has lived for three weeks and now conflicts with half of `main`. How do you land it, and how should a migration like this run next time?

Merge `main` in once, resolve with the people who changed the other side, run the full test suite and land the result; next time migrate **screen by screen on `main`**, each screen behind a flag, so no branch outlives a few days.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76014)

### 15. How do you run ktlint before each commit in an Android project, and why does CI still run `spotlessCheck` and detekt?

Commit a **pre-commit hook** that formats only the staged Kotlin files with the standalone `ktlint` binary, in a `.githooks/` folder enabled through `core.hooksPath`; CI still runs the checks because hooks stay local and `git commit --no-verify` skips them.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76015)

### 16. The release keystore and `keystore.properties` were pushed to the company repository. What do you do, and how does Play App Signing limit the damage?

Treat the key as compromised: with **Play App Signing** the pushed keystore is only the upload key, so you request an upload key reset in Play Console, sign future uploads with a new key and then purge both files from history.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76016)

### 17. PR #57 moved the app to a Compose bottom bar and was reverted on `main` over a back-stack bug. The fixed branch merged cleanly, yet the old bar is still there. Why?

```shell
git switch main
git merge --no-ff feature/compose-bottom-bar   # PR #57: five commits
git revert -m 1 HEAD                           # back-stack bug: undo the merge
git push

git switch feature/compose-bottom-bar
git commit -am "fix: restoreState for the Home tab"
git switch main
git merge feature/compose-bottom-bar           # 1 file changed, 2 insertions
```

**Reverting a merge** removes its changes but keeps its five commits in `main`'s history, so Git considers them merged already; the second merge applies only the new `restoreState` commit to a `main` that still shows the old bar.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76017)

### 18. A phone app, a Wear OS app and an internal SDK share Gradle modules. When do you keep them in one repository, and when do you publish the SDK to a Maven repository?

Keep them in **one Gradle build** while the same team changes the SDK and both apps together: with a module dependency such as `project(":core:network")`, one pull request updates the API and every caller, and nothing is published. Split the SDK out once other teams consume it on their own schedule.

[Full answer →](https://irbisa.com/topic/android-git-workflow/#q-76018)
