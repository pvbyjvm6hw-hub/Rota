# MJOW Duty Rota — phone app

A self-contained duty-rota app: rotating shift times, fair distribution, a minimum-rest
rule, a maximum consecutive-days cap, and colour Excel / PDF export. It starts **blank** —
each person adds their own staff and rules, and the data is **saved on their own device**.

Prepared by Ahmed Fetouh · Made for Dr. Christine — MJOW Pharmacy Manager.

---

## What's in this folder
- `index.html` — the app
- `exceljs.min.js` — lets the colour Excel export work **offline** (bundled, no internet needed)
- `manifest.webmanifest`, `service-worker.js`, `icon-*.png` — make it installable as an app with an icon, and work offline

Keep all the files together in the same folder.

---

## Put it on your phone (easiest — about 3 minutes, free, no accounts)

A web app has to be opened from a web address (https) before a phone will let you
"install" it. Hosting these files takes one step:

### 1) Host the folder (pick ONE)
- **Netlify Drop (no sign-up needed):** open https://app.netlify.com/drop on a computer and
  drag this whole `rota-app` folder onto the page. You'll get a link like
  `https://your-name.netlify.app`. Done.
- **GitHub Pages:** create a repo, upload these files, enable Pages (Settings → Pages →
  deploy from `main`). You'll get a `https://you.github.io/...` link.
- **Any web hosting** you already have: just upload the folder.

### 2) Install on each phone (open the link in the phone's browser)
- **iPhone / iPad (use Safari):** tap the **Share** button → **Add to Home Screen** → Add.
- **Android (use Chrome):** tap the **⋮** menu → **Install app** (or **Add to Home Screen**).

It now opens full-screen with its own icon, works offline, and each phone keeps its own data.

> Tip: each person installs it on their own phone and builds their own rota. To **share** a
> finished rota with the team, use **Download PDF** (or **Excel**) and send that file.

---

## Using the app
- Tap **Load example** to see a sample 9-person team, or just start adding your own staff.
- Set the shift windows, special-day shifts, night rules, min rest, and max consecutive days.
- Tap **Generate rota**, then **Shuffle** to see other valid options.
- **Download Excel (colour)** or **Download PDF** for the version you like.
- Your setup is saved automatically on the device ("✓ Saved on this device").
- **Clear all** wipes the data on that device and starts blank again.

---

## (Advanced / optional) Real App Store & Google Play apps

The steps above give a true installable app for everyday use. Publishing to the official
stores is a separate, more involved process that needs a computer and store accounts. The
same app can be wrapped natively with **Capacitor**:

Prerequisites:
- **Node.js** on a computer.
- **Android:** Android Studio (free). A **Google Play Console** account ($25 one-time) to publish.
- **iOS:** a **Mac** with **Xcode**, plus an **Apple Developer** account ($99/year). iOS apps
  can only be built on a Mac.

Commands:
```bash
npm init -y
npm install @capacitor/core @capacitor/cli
npx cap init "Duty Rota" "com.mjow.dutyrota" --web-dir=www
mkdir www && cp index.html exceljs.min.js manifest.webmanifest service-worker.js icon-*.png apple-touch-icon.png favicon-32.png www/
npm install @capacitor/android @capacitor/ios
npx cap add android
npx cap add ios
npx cap copy
npx cap open android   # Android Studio → Build → Build APK / Bundle, then upload to Play Console
npx cap open ios       # Xcode (Mac) → Product → Archive, then upload to App Store Connect
```

That produces the installable/native builds you submit to each store. (Generating the signed
store binaries and submitting them must be done on your own machine with those accounts —
they can't be produced from a chat.)
