# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Оюутан: О.Сайнзаяа, Оюутны код B252270209. Ганцаараа гүйцэтгэсэн (review-г self-review + AI review хэлбэрээр).

## Орчин

`results/versions.txt`:

~~~text
openjdk version "25.0.2" 2026-01-20 LTS
OpenJDK Runtime Environment Temurin-25.0.2+10 (build 25.0.2+10-LTS)
OpenJDK 64-Bit Server VM Temurin-25.0.2+10 (build 25.0.2+10-LTS, mixed mode, sharing)
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.fusesource.jansi.internal.JansiLoader in an unnamed module (file:/Users/tselmuunzaya/tools/apache-maven-3.9.9/lib/jansi-2.4.1.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /Users/tselmuunzaya/tools/apache-maven-3.9.9
Java version: 25.0.2, vendor: Eclipse Adoptium, runtime: /Library/Java/JavaVirtualMachines/temurin-25.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "26.5.2", arch: "aarch64", family: "mac"
~~~

Эхлэлийн төлөв (`results/mvn-verify-start.txt`): `You have 0 Checkstyle violations`, `Tests run: 4`, `All coverage checks have been met`, `BUILD SUCCESS`.

## CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** (validate үе шат): кодын хэв маяг, тестийн кодыг ч шалгана
2. **Surefire** (test үе шат): нэгжийн тестүүд
3. **JaCoCo** (verify үе шат): шугамын хамралт >= 80%

## Хэсэг 1: Хамгаалагдсан main

Ruleset `protect-main` (`results/ruleset.json`), Target: default branch (main), Enforcement: **Active**:

- Require a pull request before merging, Required approvals: **0** (ганцаараа, GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй)
- Require status checks to pass: **build**, Require branches to be up to date (strict)
- Block force pushes (`non_fast_forward`), branch устгахыг хаасан (`deletion`)
- Bypass list **хоосон** (`current_user_can_bypass: never`)

main руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

~~~text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
~~~

## Хэсэг 2-3: PR #1 — multiply, divide ба review

PR #1: https://github.com/sainzayaa/lab15-sqat/pull/1 (squash merge, CI ногоон).

- `multiply`, `divide` нэмж, `divide`-д `b == 0` үед `IllegalArgumentException`. Тест: эерэг, 0, сөрөг, таслагдах хуваалт (`divide(-7, 2) == -3`), `assertThrows` (`results/mvn-verify-pr1.txt`: `Tests run: 10`).
- PR нээснээс 1+ цагийн дараа review-checklist.md-ийн 6 чиглэлээр self-review хийж 5 inline сэтгэгдэл бичсэн, мөн AI review хийлгэсэн (`review-ai.md`). Засварын дараа `Tests run: 15` (`results/mvn-verify-pr1-review.txt`).

| Олдвор | Checklist-ийн чиглэл | Эх | Авторын хариу |
|---|---|---|---|
| `multiply(Integer.MAX_VALUE, 2)` overflow чимээгүй `-2` буцаана | 1. Зөв байдал | AI | Зассан: `Math.multiplyExact`, `multiplyOverflowThrows` тест |
| `divide(Integer.MIN_VALUE, -1)` overflow | 1. Зөв байдал | AI | Зассан: тодорхой шалгалт + `ArithmeticException`. AI-ийн `Math.divideExact` саналыг няцаасан: Java 18+, төсөл `release 17` |
| overflow-д `ArithmeticException`, 0-д хуваахад `IllegalArgumentException`: хоёр өөр exception | 5. Дизайн | Өөрийн | Зассан: Javadoc-д `@throws` хэсгээр аль тохиолдолд аль exception гарахыг бичсэн |
| `multiplyNegative` нэг тестэд 2 assert | 2. Тестүүд | Өөрийн | Зассан: `multiplyNegativeByPositive`, `multiplyNegativeByNegative` гэж хуваасан |
| `divide(0, 5)`, сөрөг хуваагч, overflow тест алга | 2. Тестүүд | AI | Зассан: `divideZeroDividend`, `divideNegativeDivisor`, `divideMinValueByMinusOneThrows` |
| `divide(0, 0)` тест нэмэх | 2. Тестүүд | AI | Няцаасан: `b == 0` салаа хуваагдагчаас хамаарахгүй, `divide(5, 0)` аль хэдийн шалгадаг (худал дохио) |

**AI ба хүний review-ийн харьцуулалт:** AI 5 бодит санал (overflow ×2, тест ×2, `divide(0, 0)`) өгсний 1 нь (20%) худал дохио байв, Лекц 15-ын ~25%-тай ойролцоо. Мөн `divideExact`-ийн санал төслийн Java хувилбарт тохирохгүй байсан нь AI контекстгүй үед гарах алдаа. AI тоон хязгаарын (overflow) асуудлыг сайн олсон бол self-review нь дизайн (exception-ий нийцэл) ба тестийн бүтэц (нэг тестэд хоёр assert) гэх мэт уншигдах байдлын асуудлыг олсон. Хоёулаа нэгнээ нөхөж байна: AI нь эхний шүүлтүүр, хүн нь шийдвэр гаргагч.

## Хэсэг 4: PR #2 — улаан CI

PR #2: https://github.com/sainzayaa/lab15-sqat/pull/2 (merge commit, 3 commit-ын түүх хадгалагдсан).

| Commit | CI | Унасан хаалга | Файл |
|---|---|---|---|
| `5145691` feat: percent (deliberately bad) | улаан | Checkstyle | `results/pr2-1-checkstyle.txt` |
| `0e70480` style: fix naming, braces and operator spacing | улаан | JaCoCo | `results/pr2-2-coverage.txt` |
| `ecf2af8` test: percentOf tests incl. b == 0 branch | ногоон | - | `results/pr2-3-green.txt` |

**1-р commit, Checkstyle** (`results/pr2-1-checkstyle.txt`):

~~~text
Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
You have 6 Checkstyle violations.
~~~

**2-р commit, JaCoCo** (`results/pr2-2-coverage.txt`): Checkstyle 0, `Tests run: 15` ногоон, гэвч

~~~text
Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
~~~

Манай Calculator PR #1-ийн засвараар (divide-ийн overflow шалгалт) өргөссөн тул ratio нь удирдамжийн 0.70 биш 0.75 гарсан, хамрагдаагүй мөрүүд нь percentOf-ийн тестгүй 3 мөр.

**3-р commit** (`results/pr2-3-green.txt`): percentOf-д 3 тест (12.5%, `b == 0` → 0, сөрөг) нэмсний дараа `Tests run: 18`, `All coverage checks have been met`, `BUILD SUCCESS`.

**Яагаад эхний логт JaCoCo гараагүй вэ:** Maven lifecycle үе шатууд дарааллаар явдаг (validate → compile → test → package → verify). Checkstyle нь `validate` үе шатад холбогдсон тул хамгийн түрүүнд ажиллаж, зөрчил олмогц build-ийг зогсоосон. JaCoCo-гийн `check` нь хамгийн сүүлийн `verify` үе шатад байдаг тул тэр үе шат хүртэл огт хүрээгүй. Иймд хаалгууд дараалсан бөгөөд эхний хаалга унахад дараагийнх нь харагдахгүй.

## Дүгнэлт

Review нь CI барьж чадахгүй зүйлийг олсон: overflow, exception-ий төрлийн нийцэл, нэг тестэд хоёр assert гэх мэт утга ба дизайны асуудлыг Checkstyle, тест, хамралтын аль нь ч илрүүлээгүй, учир нь бүх хаалга ногоон байсан. Харин CI хүн байнга алдаг зүйлийг механикаар барьсан: нэршил, `{}` хаалт, операторын зай, тестгүй мөр гэх мэтийг commit бүрд секундэд шалгаж, merge-ийг түгжсэн. PR #2-ын туршлагаар хаалгууд lifecycle-ийн дарааллаар нэг нэгээр нь гарч ирдгийг харсан. "Жижиг PR, түргэн эргэлт" зарчим батлагдсан: PR #1 ердөө хоёр метод тул review хийхэд хялбар байсан, засвар нь нэг commit-д багтсан. Ганцаараа хийхэд 1 цаг завсарлаж байж review хийх нь бичсэн даруйдаа харахаас илүү олдвор өгсөн. AI review хурдан эхний шүүлтүүр болсон ч 1 санал нь худал дохио, 1 нь төслийн Java хувилбарт тохиромжгүй байсан тул шийдвэрийг хүн гаргах ёстой. Энэ процессыг (хамгаалагдсан main, PR, CI-ийн хаалга, checklist review) курсын төслүүддээ, ялангуяа багийн төсөлд хэрэглэнэ, учир нь main-ийг эвдэхээс урьдчилан сэргийлдэг.
