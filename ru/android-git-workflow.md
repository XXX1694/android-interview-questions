# Git и командная работа: вопросы на собеседовании

Слияние libs.versions.toml, Gradle wrapper, cherry-pick в поэтапный релиз Google Play, ошибка в versionCode, утечка keystore, хуки ktlint. Junior · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-git-workflow/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. В Android Studio ветка создаётся мгновенно даже в репозитории на 2 ГБ. Что на самом деле хранит ветка и как с ней связаны коммиты и `HEAD`?

**Ветка** хранит только хеш одного коммита, поэтому при её создании никакой код не копируется; каждый коммит представляет собой полный снимок со ссылкой на родителя, а `HEAD` называет ветку, на которой вы находитесь.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76001)

### 2. Что такое `origin/main` и как `git fetch` и `git pull` (или Update Project в Android Studio) сдвигают его и ваш локальный `main`?

`origin/main` представляет собой **remote-tracking ветку**: запись вашего клона о том, где был `main` на сервере при последнем fetch. `git fetch` двигает только эту запись, а `git pull` и Update Project после скачивания ещё и мержат или ребейзят новые коммиты в вашу локальную ветку.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/what-is-origin-main-and-how-do-git-fetch-and-git-pull-or-android-studios-update/)

### 3. Чем отличаются `git merge` и `git rebase`, когда вы забираете `main` в свою ветку `feature/compose-cart`, и когда rebase вредит?

**Merge** соединяет две истории одним merge-коммитом и не меняет ни одного вашего коммита, а rebase переигрывает ваши коммиты поверх нового `main` как свежие коммиты с новыми хешами: история прямая, но переписанная.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/what-is-the-difference-between-git-merge-and-git-rebase-when-you-bring-main/)

### 4. Две ветки добавили записи в `res/values/strings.xml` и `AndroidManifest.xml`, и оба файла конфликтуют. Как разрешить это в Android Studio?

Откройте **merge tool** из диалога Merge Conflicts, перенесите в среднюю панель новые `<string>` и элементы манифеста с обеих сторон и соберите проект: мерджеры ресурсов и манифеста ловят дубликаты и сломанный XML, которые текстовое слияние пропускает.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76004)

### 5. Фикс крэша, влитый в `main`, должен попасть в `release/5.2`, которая сейчас в поэтапном раскатывании в Google Play. Как перенести его через `git cherry-pick` и почему не смержить `main`?

**`git cherry-pick -x <sha>`** копирует в `release/5.2` только этот коммит как новый, а merge `main` выкатил бы ещё и все недоделанные фичи, которые попали туда после отрезания ветки.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76005)

### 6. Какие файлы Android-проекта коммитят, а какие игнорируют, и почему `gradle-wrapper.jar` коммитится, хотя это бинарник?

Коммитьте исходники, скрипты Gradle, `gradle/libs.versions.toml` и **Gradle wrapper**, а `local.properties`, `.gradle/`, `build/` и файлы подписи игнорируйте; `gradle-wrapper.jar` коммитят потому, что `./gradlew` нужен именно он, чтобы скачать закреплённую версию Gradle в свежем клоне или на CI.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76006)

### 7. И ваша ветка, и `main` изменили `gradle/libs.versions.toml`, и в `[versions]` конфликт. Как его разрешить и что запустить перед коммитом?

Разрешайте **version catalog** по смыслу, строка за строкой: оставьте новые записи обеих сторон, а там, где обе изменили одну версию, берите более новую, если другая сторона не откатила её намеренно; затем соберите проект и перегенерируйте lock-файлы или файлы верификации, а не сливайте их.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76007)

### 8. Последний запушенный коммит в `main` по ошибке выставил `versionCode = 412`, и коллеги уже его стянули. Что делает каждый вариант ниже и какой вы выберете?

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

A и B переписывают `main`: заменяют или удаляют `c9` и делают форс-пуш, поэтому у каждого коллеги, который его стянул, остаётся коммит, которого на сервере больше нет. **`git revert`** (C) добавляет новый коммит, отменяющий `c9`, и это единственный безопасный вариант для общей ветки.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76008)

### 9. Вы сделали rebase ветки, в которую пушит и коллега. Почему `git push --force` может потерять его коммит и как помогают `--force-with-lease` и `--force-if-includes`?

`--force` заменяет удалённую ветку вашей, что бы в ней ни было, поэтому коммит, который коллега запушил после вашего последнего fetch, просто исчезает; **`--force-with-lease`** пушит, только если удалённая ветка всё ещё там, где её видит ваша remote-tracking ссылка.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76009)

### 10. Вы удалили `feature/offline-sync` командой `git branch -D`, а запушить её так и не успели. Как вернуть ветку?

Удаление ветки стирает только имя, а коммиты остаются до сборки мусора: **`git reflog`** покажет хеш, на котором стоял `HEAD`, когда вы последний раз там работали, и `git branch feature/offline-sync <sha>` восстановит ветку.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76010)

### 11. `PriceFormatterTest` падает на `main`, и виновником может быть любой из последних 80 коммитов. Как найти его через `git bisect run` и Gradle?

Запустите **`git bisect run`** со скриптом, который гоняет через Gradle только этот тест: Git извлекает середину диапазона, считывает код выхода как «хороший» или «плохой» и делит диапазон пополам, так что 80 коммитов обойдутся примерно в семь сборок.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76011)

### 12. Чем Conventional Commits помогают Android-релизу и почему `versionCode` никогда не выводят из сообщений коммитов?

**Conventional Commits** дают каждой теме тип (`feat`, `fix`, `perf`, `feat!`), и инструмент может предложить следующий `versionName` и черновик changelog; `versionCode` же отдельное целое число, которое Play требует увеличивать при каждой загрузке, поэтому CI берёт его из счётчика.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76012)

### 13. Что делает Android pull request удобным для ревью и как скриншотные тесты меняют то, на что смотрят ревьюеры?

Держите pull request маленьким и об одном, объясните, зачем он и как проверен, и пусть **скриншотные тесты** вроде Paparazzi или Roborazzi показывают каждое изменение UI как дифф картинок: ревьюер оценивает пиксели с одного взгляда и тратит внимание на логику.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76013)

### 14. Ветка с миграцией на Compose живёт три недели и конфликтует с половиной `main`. Как её влить и как проводить такую миграцию в следующий раз?

Один раз смержите `main` в ветку, разрешите конфликты вместе с теми, кто менял другую сторону, прогоните все тесты и влейте результат; в следующий раз мигрируйте **экран за экраном прямо в `main`**, каждый за флагом, чтобы ни одна ветка не жила дольше нескольких дней.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76014)

### 15. Как запускать ktlint перед каждым коммитом в Android-проекте и почему CI всё равно гоняет `spotlessCheck` и detekt?

Закоммитьте **pre-commit хук**, который форматирует только проиндексированные Kotlin-файлы отдельным бинарником `ktlint`, в папку `.githooks/`, подключённую через `core.hooksPath`; CI всё равно запускает проверки, потому что хуки остаются локальными, а `git commit --no-verify` их пропускает.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76015)

### 16. Релизный keystore и `keystore.properties` запушили в репозиторий компании. Что делать и как Play App Signing ограничивает ущерб?

Считайте ключ скомпрометированным: с **Play App Signing** запушенный keystore содержит лишь upload-ключ, поэтому вы запрашиваете сброс upload-ключа в Play Console, подписываете будущие загрузки новым ключом и затем вычищаете оба файла из истории.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76016)

### 17. PR #57 перевёл приложение на нижнюю панель на Compose, и в `main` его откатили из-за бага с back stack. Исправленная ветка смержилась чисто, но старая панель всё ещё на месте. Почему?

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

**Revert merge-коммита** убирает его изменения, но оставляет пять коммитов в истории `main`, поэтому Git считает их уже слитыми; второй merge применяет только новый коммит с `restoreState` к `main`, где по-прежнему старая панель.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76017)

### 18. Приложение для телефона, приложение для Wear OS и внутренний SDK делят Gradle-модули. Когда держать их в одном репозитории, а когда вынести SDK и публиковать его в Maven-репозиторий?

Держите их в **одной Gradle-сборке**, пока SDK и оба приложения меняет одна команда: с модульной зависимостью вроде `project(":core:network")` один pull request обновляет API и все вызовы, и ничего не нужно публиковать. Выносите SDK, когда его начинают потреблять другие команды по своему графику.

[Полный ответ →](https://irbisa.com/ru/topic/android-git-workflow/#q-76018)
