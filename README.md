# Ledger – iPhone app

The whole app lives in one file: `www/index.html` (HTML, CSS and JavaScript, no build step).
This folder wraps it in a native iPhone app with Capacitor.

> No Mac? See **INSTALL-WITHOUT-A-MAC.md** to build the .ipa with a free GitHub account.

## What you need
- A Mac with **Xcode** (free, from the Mac App Store)
- **Node.js** 18 or newer (https://nodejs.org)
- An Apple ID. To run on your own iPhone a free Apple ID works (the app expires after 7 days and you re-install).
  To keep it permanently or publish it, join the **Apple Developer Program** (USD 99 a year).

## Build and run
```bash
cd ledger-ios
npm install
npm run ios:add        # creates the ios/ Xcode project (first time only)
npm run icons          # makes the app icons from resources/icon.png
npm run ios:sync       # copies www/ into the iPhone project
npm run ios:open       # opens Xcode
```
In Xcode:
1. Select the **App** target → **Signing & Capabilities** → choose your Team (your Apple ID).
2. Change **Bundle Identifier** to something unique, e.g. `com.mujeeb.ledger` (also update `appId` in `capacitor.config.json`).
3. Plug in your iPhone, pick it at the top, press **Run ▶**.
4. On the iPhone: Settings → General → VPN & Device Management → trust your developer profile (first time only).

After changing `www/index.html`, run `npm run ios:sync` and press Run again.

## Your data
- Inside the iPhone app, data is stored **on the phone** (browser storage inside the app). The Claude account sync only works when the page runs on claude.ai.
- To move your current data into the app: in the claude.ai version open **Settings → Backup → Download**, send the file to your iPhone, then in the app use **Settings → Backup → Restore**.
- Download a backup regularly; deleting the app deletes its data.

## Notes
- Fonts load from Google Fonts when online; without internet the app uses the system font.
- Exchange rates are the ones saved in Settings; update them there.
- The password lock works the same way as on the web.

## Bill reminders (notifications)
Settings → **Bill reminders** turns reminders on or off and sets how early (2 days to a week).
In this iPhone app the reminders are real local notifications (9:00 am on the reminder day) using the
`@capacitor/local-notifications` plugin, which is already listed in `package.json`.
After pulling this update run:
```bash
npm install
npm run ios:sync
```
then press Run in Xcode. The first time you turn reminders on, iPhone asks to allow notifications.
