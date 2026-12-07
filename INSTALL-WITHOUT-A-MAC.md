# Get Ledger.ipa without a Mac (free GitHub account)

## 1. Put the project on GitHub
1. Go to github.com → New repository → name it `ledger-ios` → **Private** → Create.
2. Click **uploading an existing file**, unzip `ledger-ios.zip` on your computer and drag in
   everything inside the `ledger-ios` folder (including the hidden `.github` folder), then Commit.
   Tip: if your computer hides folders starting with a dot, use GitHub Desktop or `git push` instead.

## 2. Build
1. Open the repository → **Actions** tab → **Build Ledger .ipa** → **Run workflow**.
2. Wait about 10 minutes until it shows a green tick.
3. Open that run → **Artifacts** → download **Ledger-ipa** (a zip that contains `Ledger.ipa`).

## 3. Install on your iPhone (the .ipa is unsigned)
Use **Sideloadly** (sideloadly.io, Windows or Mac) or **AltStore**:
connect the iPhone, drag `Ledger.ipa` in, sign in with your Apple ID, press Start.
Then on the iPhone: Settings → General → VPN & Device Management → trust your Apple ID.
With a free Apple ID the app stops opening after 7 days — re-run Sideloadly to refresh it.
(Your data stays on the phone when you reinstall over the top, but take a backup first.)

## Updating the app
Replace `www/index.html` in the repository with the new one and run the workflow again.
