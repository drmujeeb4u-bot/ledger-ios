# Upload steps (browser)
1. Unzip this file. Drag ALL the files and folders inside (not the zip itself) into your GitHub repo -> Commit.
2. The browser skips the hidden ".github" folder. In GitHub: Add file -> Create new file,
   name it  .github/workflows/build-ios-v4.yml  and paste the contents of build-ios-v4.yml (included here). Commit.
   (Delete any older file in .github/workflows so only this one runs.)
3. Actions -> Build Ledger iOS v4 -> Run workflow. Download "Ledger-ipa" from Artifacts when it finishes.
