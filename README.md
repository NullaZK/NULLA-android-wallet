# Installing Nulla Wallet on Android

## Download

Get the latest `nulla-wallet.apk` from the release on the side of the page.

---

## Step 1 — Allow installation from unknown sources

Android blocks apps that are not downloaded from the Play Store by default.  
You only need to do this once.

1. Open **Settings** on your phone
2. Go to **Apps** (or **Application Management**)
3. Tap the three-dot menu → **Special app access** → **Install unknown apps**
4. Find your **file manager** or **browser** (whichever you use to open the APK) and toggle **Allow from this source** ON

> On some devices this setting is under **Settings → Security → Unknown sources**.

---

## Step 2 — Transfer the APK to your phone

Copy `nulla-wallet.apk` to your phone using any method:

- USB cable (drag and drop to Downloads folder)
- Google Drive / Telegram / WhatsApp (send to yourself)
- Direct download from the releases page using Chrome on the phone

---

## Step 3 — Install

1. Open your **file manager** and navigate to the APK file
2. Tap it
3. Tap **Install** when prompted
4. If Android warns *"This app was built for an older version of Android"* or similar — tap **Install anyway**
5. Tap **Open** once installation completes

---

## Why is the APK unsigned?

This is an early release. The APK is signed with the standard Android **debug keystore** — which is automatically generated and is the same for all developers who use Android Studio. It is **not signed with a production certificate**.

This means:
- You will see the "Install unknown apps" warning (covered above)
- The app is **fully functional** — the debug signature has no impact on features
- A future release will use a production-signed APK that installs more smoothly

---

## First launch

On the first launch:

1. Tap **Create Wallet** or **Import Wallet**
2. Set a password — this encrypts your keys on-device and is required to sign transactions
3. Your wallet is ready to use

> **Note:** Your keys never leave your device. The password is stored encrypted in the local SQLite database on your phone.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| "App not installed — package invalid" | Make sure you extracted the APK correctly; try re-downloading |
| "Unsafe app" warning | Tap **More details → Install anyway** |
| App crashes on launch | Uninstall previous version first, then reinstall |
| Keystore / password error after reinstall | Reinstalling clears the local DB — import your wallet again using your recovery phrase |
