ELARA - install steps
======================

A) Put it online (needed for the microphone, camera and PIN)
   1. Open app.netlify.com/drop in Chrome.
   2. Drag this WHOLE folder (elara-app) onto the page.
   3. Open the https link Netlify gives you.
   4. Chrome menu > "Install app" (or "Add to Home screen").
   Create a free Netlify account to keep the link permanently.
   Note: a new link is a new address, so enter your OpenRouter key again there.

B) Turn it into a real Android app (APK) - optional, later
   On a computer with Node.js and Android Studio:
     npm init -y
     npm i @capacitor/core @capacitor/cli @capacitor/android
     mkdir www  (copy index.html, manifest.webmanifest, sw.js and the icons into www)
     npx cap init Elara com.yourname.elara --web-dir=www
     npx cap add android
     npx cap sync
     npx cap open android      (then Build > Build APK in Android Studio)
   Inside the app, Chrome's voice recognition does not work. It needs a native
   speech plugin, and phone controls (volume, brightness, flashlight, alarms,
   opening apps) need native plugins. Ask the builder to write those next.
