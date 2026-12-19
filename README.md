# AI Home app (ESP32 lights, fans, sound, voice assistant)

Everything is in the `www` folder. Two ways to get it on your phone.

## Option A: install as an app (PWA) - easiest, voice works
1. Upload the CONTENTS of `www` to any free HTTPS host:
   - Netlify Drop (app.netlify.com/drop): drag the `www` folder in, done.
   - or GitHub Pages / Cloudflare Pages / Vercel.
2. Open the link in Chrome on your Android phone (Safari on iPhone).
3. Android: tap "Install app" (or menu > Add to Home screen).
   iPhone: Share > Add to Home Screen.
You get an icon, full-screen app, and it opens offline (live control still needs internet for the MQTT broker).

Why HTTPS: the microphone / voice recognition and the install feature only work on https (or localhost), not from a plain file.

## Option B: real Android APK (Capacitor)
Needs Node.js and Android Studio on your PC.
    npm install
    npx cap add android
    npx cap sync
    npx cap open android      # then Build > Build APK(s) in Android Studio
Note: the browser voice recognition (webkitSpeechRecognition) does NOT work inside an Android WebView.
Typing commands and all buttons work. For voice in the APK, add the plugin:
    npm install @capacitor-community/speech-recognition
and ask me to wire it in, or just use Option A where voice already works.

## Settings
Broker, topics, LED watts and fan watts are at the top of the script in `www/index.html`.
After you change any file in `www`, bump `const C="aihome-v1"` in `www/sw.js` (e.g. v2) so phones pick up the update.
