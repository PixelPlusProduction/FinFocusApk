FinFocus Offline Android APK Loyihasi (100% Internetsiz)
=======================================================

Ushbu loyiha hech qanday server yoki internetga ulanmaydi (AndroidManifest.xml da INTERNET ruxsati yo'q).
Barcha ma'lumotlar telefonning ichki xotirasida saqlanadi.

APK faylni tayyor holatda olishning 2 ta eng oson usuli:

1-USUL: GitHub Actions orqali (Kompyuterda Android Studio o'rnatmasdan, 2 daqiqada):
  1. GitHub.com saytida yangi bo'sh repository yarating (masalan: finfocus-offline).
  2. Ushbu arxiv ichidagi barcha fayllarni (shu jumladan .github/workflows/build-apk.yml faylini) shu repositoryga yuklang.
  3. GitHub'da "Actions" bo'limiga kiring -> "Build Offline APK" tugmasini bosing (yoki avtomatik ishga tushadi).
  4. Tugagach, pastdagi "Artifacts" bo'limidan "FinFocus-Offline-APK" ni yuklab oling — ichida tayyor app-debug.apk bo'ladi!

2-USUL: Kompyuterda Android Studio orqali:
  1. Android Studio'da "Open" bosib "FinFocus_Offline_Android" papkasini tanlang.
  2. Yuqori menyudan: Build -> Build Bundle(s) / APK(s) -> Build APK(s) ni bosing.
  3. Tayyor APK fayl app/build/outputs/apk/debug/app-debug.apk manzilida hosil bo'ladi.
