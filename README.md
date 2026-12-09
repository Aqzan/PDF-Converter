# PDF Converter (Android)

Aplikasi Android ringkas untuk menukar PDF ke Word (DOCX) dan Word (DOCX) ke PDF.

## Cara bina APK

GitHub Actions akan bina APK debug secara automatik setiap kali kod dimasukkan ke branch `main`.

1. Buka tab **Actions** dalam repository ini.
2. Pilih workflow **Build Android APK**.
3. Tunggu sehingga workflow selesai dengan status hijau.
4. Buka run terkini, turun ke bahagian **Artifacts**, dan muat turun `PDF-Converter-debug-apk`.
5. Ekstrak ZIP dan pasang fail `app-debug.apk` pada telefon Android.

## Nota fungsi dan had
- Fail yang dipilih melalui Android file picker.
- Fail hasil ditulis ke folder Downloads.
- Internet diperlukan untuk memuatkan pustaka penukaran dari CDN.
- PDF ke Word mengekstrak teks yang boleh dipilih; PDF imbasan memerlukan OCR dan tidak disokong dalam binaan asas ini.
- Susun atur kompleks, jadual dan imej mungkin tidak kekal tepat seperti dokumen asal.
