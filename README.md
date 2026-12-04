# Tally

**A big-button counter for Android. Tasbeeh, repetitions, class points, anything you count by hand.**
إنشاء أحمد سيد

![Counter](docs/screenshot-counter.png) ![Arabic](docs/screenshot-arabic.png) ![New counter](docs/screenshot-edit.png)

## What it does
- The whole round pad is the button. Tap anywhere on it to count.
- Several counters at once, each with its own name, target and step (+1, +2, +5, +10).
- Optional target with a progress ring. At the target it vibrates and can start a new round, keeping a round count (33 or 99 for tasbeeh, for example).
- Count with the **volume keys** so you can count with the phone in your pocket or without looking.
- Undo the last tap, minus button, and a two-tap Reset so you never wipe a count by accident.
- Today, all-time total and a 7-day bar chart for each counter.
- Optional: keep the screen on, vibrate on tap, share a text summary.
- English and Arabic (right-to-left). No internet, no account, no ads. Data stays on the phone.

## Install
Download `Tally.apk` from the [Releases](../../releases) page and open it on your Android phone (allow installs from your browser when asked).

## Build
Open in Android Studio, or run `gradle assembleDebug`. The GitHub Actions workflow builds the APK and attaches it to a release.

## What was tested
- The interface logic (counting, undo, target and rounds, step, new/rename/delete counter, saving, Arabic switch) was run in desktop Chrome at phone size with a scripted check, and the screenshots above come from it.
- The APK is built by GitHub Actions. It was **not run on a real Android phone** by the author, so the volume-key counting and vibration are untested on a device. If something breaks on yours, please open an issue.

---

## بالعربي
**عدّاد بزر كبير لأندرويد. للتسبيح والتكرارات ونقاط الفصل وأي شيء تعدّه بيدك.**
إنشاء أحمد سيد

- الدائرة كلها زر، اضغط عليها في أي مكان للعد.
- عدّادات متعددة، لكل واحد اسم وهدف وخطوة (+1 و+2 و+5 و+10).
- هدف اختياري مع حلقة تقدّم، وعند الوصول إليه يهتز الهاتف ويبدأ دورة جديدة مع عدّ الدورات (33 أو 99 للتسبيح مثلا).
- العد بأزرار الصوت، فتعدّ والهاتف في جيبك.
- تراجع عن آخر ضغطة، وتصفير يحتاج ضغطتين لتجنب المسح بالخطأ.
- عدد اليوم والمجموع ورسم لآخر 7 أيام لكل عدّاد.
- عربي وإنجليزي، بدون إنترنت وبدون حساب، والبيانات تبقى على الهاتف.

**التثبيت:** نزّل ملف `Tally.apk` من صفحة Releases وافتحه على هاتفك.

**الاختبار:** منطق الواجهة جُرّب في متصفح كروم بحجم الهاتف بفحص آلي. ملف APK بُني عبر GitHub Actions ولم يُجرَّب على هاتف حقيقي، فالعد بأزرار الصوت والاهتزاز لم يُختبرا على جهاز.

## License
MIT
