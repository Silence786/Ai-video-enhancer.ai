# Silence Browser (Android)

K-Pocket Browser (KaiOS) ka Android version: native WebView + iPhone (iOS 26 "Liquid Glass") style UI.

## APK kaise banayein

### Tareeqa 1: GitHub se (PC ke baghair)
1. github.com par naya repository banayein aur is folder ki saari files upload karein
   (`.github` folder samet).
2. Repository ke **Actions** tab mein **Build APK** workflow chalayein (Run workflow).
3. 5-8 minute baad run ke **Artifacts** se `SilenceBrowser-debug-apk` download karein,
   us ke andar `app-debug.apk` hai. Phone par install karein.

### Tareeqa 2: Android Studio
1. Android Studio (Ladybug ya naya) mein **Open** > is folder ko chunein.
2. Gradle sync hone dein (internet chahiye), phir **Build > Build APK(s)**.

## Features
- Tabs (grid switcher), Private tabs, tabs ka session restore
- iOS-style floating glass bar, Favorites start page, spring animations, haptics, dark mode
- Reader View (Mozilla Readability), offline articles, text size / theme / Listen (TTS)
- Bookmarks (edit, swipe delete), History, Library screen
- QR scan aur QR generate, voice search, find on page, desktop site
- Downloads (Android DownloadManager), share, print / save as PDF, screenshot share
- Add to Home Screen, default browser support, links/text share karna Silence mein
- Basic ad/tracker blocking, JavaScript toggle, search engine choice, clear data

## Notes
- GetPocket login/list hata diya gaya (Pocket service band ho chuki hai).
- KaiOS-only cheezein (D-pad softkeys, mozbrowser, kaiui) Android ke liye replace ho gayi hain.
- Font: Android par Apple ka SF Pro license ki wajah se bundle nahi; system font use hota hai.
- Yeh project is session mein compile/test nahi hua (Android SDK maujood nahi tha).
  Pehli build par agar koi error aaye to error text bhej dein, main fix kar dunga.

## License
Original code: K-Pocket Browser by arma7x (MIT) - `LICENSE-K-Pocket-Browser-MIT.txt`.
Readability.js: Mozilla (Apache 2.0). ZXing: Apache 2.0.
