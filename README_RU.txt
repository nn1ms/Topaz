СГУ «Топаз» — Элина (Android-проект)

Это проект Android-приложения, который открывает исходный HTML-симулятор внутри WebView.
HTML и встроенные в него изображения/звуковые данные лежат локально, поэтому приложению не нужен интернет.

Как собрать APK:
1. Откройте папку TopazElina в Android Studio (File → Open).
2. Дождитесь синхронизации Gradle и установки Android SDK Platform 35, если Android Studio попросит.
3. Выберите Build → Build Bundle(s) / APK(s) → Build APK(s).
4. APK появится в app/build/outputs/apk/debug/app-debug.apk.

Минимальная версия Android: 6.0 (API 23).
Для включения аудио нажмите на экранную кнопку разблокировки звука в самом симуляторе.
