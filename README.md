# Лаб 15 — Git workflow, PR review, CI

**О. Оюунжаргал · B232270019** · F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Review хувилбар: ганцаарчилсан (self-review + AI review, [review-ai.md](review-ai.md)).

```text
openjdk version "21.0.11" 2026-04-21
OpenJDK Runtime Environment Homebrew (build 21.0.11)
OpenJDK 64-Bit Server VM Homebrew (build 21.0.11, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: /opt/homebrew/Cellar/maven/3.9.16/libexec
Java version: 21.0.11, vendor: Homebrew, runtime: /usr/local/Cellar/openjdk@21/21.0.11/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "26.6", arch: "x86_64", family: "mac"
```

Бүтэн гаралт: [results/versions.txt](results/versions.txt). GitHub Actions нь `ubuntu-latest` дээр Temurin 17 ашигласан.

> **Тэмдэглэл:** `results/versions.txt` болон `results/mvn-verify-start.txt` нь хамгаалалт идэвхжихээс өмнөх анхны starter commit-д (`chore: starter project with CI gates`) `main` руу шууд орсон бөгөөд PR-аар ороогүй. Force push хориглосон тул түүхийг өөрчлөөгүй. Хамгаалалт идэвхжсний дараах бүх `results/` файл (`direct-push-rejected.txt`, `mvn-verify-pr1.txt`, `pr2-1..3`) болон кодын өөрчлөлт бүр PR-аар орсон.

## Хэсэг 1 — Хамгаалагдсан main

`main`-д `protect-main` ruleset идэвхтэй (Enforcement: Active, Bypass list хоосон):

- Require a pull request before merging (Required approvals: 0 — ганцаарчилсан хувилбар)
- Require status checks to pass → `build`
- Require branches to be up to date before merging
- Block force pushes
- Restrict deletions

`main` руу шууд push хийхэд GitHub татгалзсан ([results/direct-push-rejected.txt](results/direct-push-rejected.txt)):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
```

## Хэсэг 2-3 — PR #1: multiply, divide ба review

[PR #1](https://github.com/jargala091/f.csa313-lab15/pull/1): `multiply`, `divide` (0-д хуваахад `IllegalArgumentException`) ба тестүүд. Локал build: [results/mvn-verify-pr1.txt](results/mvn-verify-pr1.txt) (0 Checkstyle зөрчил, 11 тест, хамралтын хаалга давсан). Review-ийн засварын дараа тест 12 болж CI ногоон гарсан. Squash and merge хийсэн.

PR #1-ийн diff-ийг AI туслахад review хийлгэж ([review-ai.md](review-ai.md)), хүлээн зөвшөөрсөн олдворуудыг PR дээр мөрөн дээрх inline сэтгэгдэл болгон бичиж хариулсан:

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| `multiply(Integer.MAX_VALUE, 2)` int хэтэрч `-2` буцаана, тест алга (`Calculator.java`, `return a * b;`) | 1. Зөв байдал | Зассан: `Math.multiplyExact` ашиглаж `ArithmeticException` болгосон, `multiplyOverflowThrows` тест нэмсэн |
| Таслагдах хуваалтыг зөвхөн эерэг хуваагчаар шалгасан, `divide(7, -2)` алга (`CalculatorTest.java`) | 2. Тестүүд | Зассан: `divide(7, -2) == -3` шалгалт нэмсэн |
| `divide(Integer.MIN_VALUE, -1)` хэтэрнэ (`Calculator.java`, `return a / b;`) | 1. Зөв байдал | Няцаасан: лабын хүрээнд оролт жижиг тоо, Java-гийн int хуваалтын стандарт зан төлөв |
| `divideByZeroThrows`-ийн мөр урт (зөвхөн review-ai.md-д) | 3. Уншигдах байдал | Няцаасан: 120 тэмдэгтийн хязгаар дотор, Checkstyle 0 зөрчил — худал дохио |

## Хэсэг 4 — PR #2: улаан CI-ийг зориуд үзэх

[PR #2](https://github.com/jargala091/f.csa313-lab15/pull/2)-ын Checks-ийн түүх: `feat: percent (deliberately bad)` ❌ → `style: fix percentOf naming, braces and spacing` ❌ → `test: cover percentOf including zero divisor` ✅. Merge commit-оор merge хийсэн тул commit бүр `main`-ийн түүхэнд үлдсэн.

`results/pr2-*` файлууд нь тухайн commit бүрийн GitHub Actions дээрх `mvn -B verify` алхмын гаралтыг хуулж хадгалсан текст бөгөөд PR-ын Checks-тэй шууд таарна.

**1-р commit — Checkstyle** ([results/pr2-1-checkstyle.txt](results/pr2-1-checkstyle.txt)):

```text
[ERROR] .../Calculator.java:[33,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] .../Calculator.java:[34,5] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] .../Calculator.java:[35,13] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] .../Calculator.java:[35,13] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] .../Calculator.java:[35,19] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] .../Calculator.java:[35,19] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[INFO] There are 6 errors reported by Checkstyle 9.3 with checkstyle.xml ruleset.
```

**2-р commit — JaCoCo** ([results/pr2-2-coverage.txt](results/pr2-2-coverage.txt)):

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

**3-р commit — ногоон** ([results/pr2-3-green.txt](results/pr2-3-green.txt)):

```text
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Яагаад эхний логт JaCoCo гараагүй вэ.** Maven-ий lifecycle үе шатуудыг дарааллаар нь ажиллуулдаг: Checkstyle нь `validate` үе шатанд холбогдсон тул хамгийн эхэнд ажилладаг. Зөрчил олдмогц build зогсож, `test` (Surefire) болон `verify` (JaCoCo check) үе шатууд огт ажиллаагүй. Тиймээс хаалгуудыг нэг нэгээр нь л харах боломжтой: хэв маягийг засах хүртэл хамралтын асуудал далд үлддэг.

## Дүгнэлт

Review нь CI-ийн олж чадахгүй зүйлийг олсон: `multiply`-ийн int хэтрэлт болон сөрөг хуваагчийн тест дутуу байсан нь бүх хаалгыг давсан ногоон кодонд нуугдаж байсан. CI харин хүн амархан алгасдаг механик зүйлийг (нэршил, `{}` хаалт, операторын зай, 70%-ийн хамралт) шууд, алдаагүй барьсан. AI review-ийн 4 олдворын 1 нь худал дохио байсан нь Лекц 15-д дурдсан ~25%-тай таарсан тул олдвор бүрийг шүүж шийдвэр гаргах шаардлагатай. PR-ууд жижиг (хамгийн том нь ~190 мөр) байсан тул review хурдан, CI-ийн эргэлт commit бүрд 15 секунд орчим болсон нь "жижиг PR, түргэн эргэлт" зарчмыг баталсан. Улаан CI-тай PR-ын merge товч түгжигдсэн нь хамгаалалт бодитоор ажиллаж байгааг харуулсан. Энэ процессыг курсын багийн төсөлдөө feature branch, PR review, ногоон CI-ийн шаардлагатайгаар хэрэглэнэ.
