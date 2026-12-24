# Gradle и модуляризация: вопросы на собеседовании

Gradle KTS, каталоги версий, convention-плагины, KSP, варианты сборки, configuration cache, модули. Senior · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/android-gradle-build/)** · [Все темы по Android](../README.ru.md#все-темы)

### 1. Из каких Gradle-файлов состоит Android-проект и за что отвечает каждый?

`settings.gradle.kts` объявляет, какие модули есть в проекте и откуда скачиваются плагины и библиотеки, `build.gradle.kts` каждого модуля настраивает этот модуль, а Gradle wrapper закрепляет одну версию Gradle для всех машин.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/which-gradle-files-make-up-an-android-project/)

### 2. Что такое Android Lint и как заставить его ронять сборку, а не генерировать отчёт, который никто не читает?

Android Lint представляет собой статический анализатор, встроенный в AGP: он проверяет код, ресурсы и манифест на реальные баги (вызов API выше `minSdk`, отсутствующее разрешение, неиспользуемый ресурс). Проверкой качества он становится, когда CI запускает его и ошибки роняют сборку.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/what-is-android-lint/)

### 3. Что такое multidex, зачем он был нужен и нужен ли он сейчас?

Один файл `classes.dex` может ссылаться максимум на 65 536 методов, поэтому большие приложения делятся на `classes2.dex`, `classes3.dex` и так далее. При `minSdk` 21 и выше ART загружает их все сам, так что multidex работает без какой-либо настройки.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/what-is-multidex-why-did-it-exist/)

### 4. Что выведет `./gradlew hello` для этого build-скрипта и что выведет `./gradlew help`?

```kotlin
// build.gradle.kts
println("1: script body")

tasks.register("hello") {
    println("2: configuring hello")
    doLast { println("3: running hello") }
}

tasks.register("cleanup") {
    println("4: configuring cleanup")
}

println("5: end of script")
```

`./gradlew hello` выведет 1, 5, 2, 3, а `./gradlew help` выведет только 1 и 5. Тело скрипта выполняется в фазе конфигурации при каждой сборке, блок `register` выполняется только тогда, когда задача нужна, а `doLast` срабатывает только тогда, когда задача выполняется.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68201)

### 5. В чём разница между `implementation`, `api`, `compileOnly` и `runtimeOnly`?

Они определяют, в какие classpath попадает зависимость. `implementation` видна только коду этого модуля, `api` видна ещё и на compile classpath каждого потребителя, `compileOnly` есть только во время компиляции, а `runtimeOnly` есть только в собранном приложении.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/what-is-the-difference-between-implementation-api-compileonly-and-runtimeonly/)

### 6. Что такое version catalog и зачем рядом с ним всё равно нужен BOM?

Version catalog (`gradle/libs.versions.toml`) хранит общий список библиотек, плагинов и версий с типобезопасными аксессорами вроде `libs.retrofit`. Он только объявляет версии; BOM, подключённый через `platform(...)`, действительно выравнивает версии в итоговом графе, включая транзитивные.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68203)

### 7. В чём разница между build types и product flavors и как собрать staging-приложение со своим API URL и иконкой рядом с продакшеном?

Build types описывают, как собирается приложение (debuggable, подпись, минификация), product flavors описывают, какое приложение собирается (free или paid, staging или prod), а build variant получается их комбинацией. Staging получает свой `applicationIdSuffix`, `buildConfigField` с URL и ресурсы в `src/staging/res`.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/what-is-the-difference-between-build-types-and-product-flavors/)

### 8. Сколько build variants даёт эта конфигурация и какие source sets компилирует `freePlayDebug`?

```kotlin
android {
    flavorDimensions += listOf("tier", "store")
    productFlavors {
        create("free") { dimension = "tier" }
        create("paid") { dimension = "tier" }
        create("play") { dimension = "store" }
        create("huawei") { dimension = "store" }
    }
    buildTypes {
        getByName("debug")
        getByName("release")
        create("qa") { initWith(getByName("release")) }
    }
}
```

Двенадцать: 2 tier × 2 store × 3 build types, у каждого свой набор задач. `freePlayDebug` использует `src/freePlayDebug`, `src/debug`, `src/freePlay`, `src/free`, `src/play` и `src/main`, от высшего приоритета к низшему.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68204)

### 9. Что происходит между `./gradlew assembleRelease` и подписанным APK?

Исходники компилируются в `.class`, D8 (или R8 при `isMinifyEnabled = true`) делает из них `classes.dex`, AAPT2 компилирует ресурсы и объединённый манифест, а результат пакуется в zip, выравнивается и подписывается.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/what-happens-between-gradlew-assemblerelease-and-a-signed-apk/)

### 10. В чём разница между kapt и KSP и что даёт миграция?

kapt запускает Java annotation processors, сначала генерируя Java-заглушки (stubs) для каждого Kotlin-файла и компилируя их javac; KSP работает как Kotlin-API, которое читает символы компилятора напрямую. Без заглушек обработка аннотаций выходит примерно до двух раз быстрее.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/what-is-the-difference-between-kapt-and-ksp/)

### 11. Как Gradle разрешает конфликты версий зависимостей и как разобраться с ошибкой «Duplicate class»?

Когда два пути в графе запрашивают разные версии одного модуля, Gradle выбирает самую высокую, в отличие от правила nearest-wins в Maven. «Duplicate class» означает другую проблему: один и тот же класс есть в двух разных модулях, поэтому конфликта версий, который Gradle мог бы разрешить, нет.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68212)

### 12. Что делает Java toolchain в Android-сборке и что означает «Inconsistent JVM-target compatibility»?

Toolchain закрепляет JDK, которым компилируется код, независимо от того, какой JDK запускает Gradle. Ошибка значит, что Java (`compileOptions`) и Kotlin (`jvmTarget`) в одном модуле нацелены на разные версии байткода; нужно задать им одно значение, лучше один раз в convention-плагине.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68216)

### 13. Почему любое изменение в `buildSrc` переконфигурирует весь проект и что меняется, когда convention-плагины живут в included build?

`buildSrc` лежит на classpath каждого build-скрипта, поэтому любое изменение в нём делает устаревшими все скомпилированные скрипты и вызывает полную переконфигурацию. Included build вроде `build-logic` публикует плагины по id, и затронуты только модули, применяющие изменённый плагин.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68207)

### 14. Эта задача кодогенерации перезапускается на каждой сборке и падает при включённом configuration cache: что с ней не так и как это исправить?

```kotlin
tasks.register("generateConfig") {
    doLast {
        val dir = project.layout.buildDirectory.dir("generated/config").get().asFile
        dir.mkdirs()
        val url = System.getenv("API_URL") ?: "https://api.example.com"
        File(dir, "Config.kt").writeText("package com.example\n\nconst val API_URL = \"$url\"\n")
    }
}

tasks.named("preBuild") { dependsOn("generateConfig") }
```

Задача не объявляет ни входов, ни выходов, поэтому Gradle никогда не может счесть её актуальной (up to date), а её действие обращается к `project` во время выполнения, что configuration cache запрещает. Типизированный класс задачи с объявленными входами и выходами решает обе проблемы.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68208)

### 15. В чём разница между build cache и configuration cache и что мешает каждому из них срабатывать?

Configuration cache хранит готовый граф задач и пропускает всю фазу конфигурации; build cache хранит выходы задач по ключу из их входов и пропускает сами задачи. Если сборка без изменений всё равно идёт 40 секунд, это время конфигурации, и убирает его только configuration cache.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68209)

### 16. Gradle-сборка медленная: как выяснить почему и какие изменения обычно дают самый большой выигрыш?

Сначала измерить, потом менять: build scan или Build Analyzer в Android Studio на реалистичной инкрементальной сборке покажут, куда уходит время (на конфигурацию, на несколько медленных задач или на длинную цепочку модулей, ждущих друг друга). Для каждого случая своё решение.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/a-gradle-build-is-slow/)

### 17. Когда разделение модуля на `:api` и `:impl` ускоряет сборку, а когда это лишний бойлерплейт?

Оно окупается, когда сервис используют многие модули, а его реализация часто меняется: потребители компилируются против маленького стабильного модуля `:api`, и правка реализации перекомпилирует только `:impl` и `:app`. Для маленьких или редко меняющихся модулей это лишь удваивает число модулей.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68211)

### 18. Как сделать разрешение зависимостей воспроизводимым, чтобы тот же коммит через месяц получил те же артефакты?

Запретить плавающие версии, зафиксировать итоговый граф и проверять контрольные суммы артефактов. Тогда изменение зависимости может прийти только через проверенный пул-реквест с диффом lock-файла, а не как побочный эффект сборки в другой день.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68213)

### 19. Что нужно сделать правильно при публикации Android-библиотеки в виде AAR в Maven-репозиторий?

Кроме подключения `maven-publish`: опубликовать явный вариант, чтобы потребители получили правильный артефакт и метаданные, положить в AAR правила R8 для потребителей и защитить публичный API, чтобы узнать о ломающем изменении раньше потребителей.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/#q-68214)

### 20. Как dynamic feature module меняет граф зависимостей и как базовое приложение открывает его экран?

Стрелка разворачивается: dynamic feature зависит от `:app`, а не наоборот, поэтому база не может импортировать ни один класс фичи. Она устанавливает модуль через `SplitInstallManager`, а затем открывает экран по имени класса или через интент.

[Полный ответ →](https://irbisa.com/ru/topic/android-gradle-build/how-does-a-dynamic-feature-module-change-the-dependency-graph/)
