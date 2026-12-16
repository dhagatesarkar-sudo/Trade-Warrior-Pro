# Trade Warrior Pro V3.2 — Android project

This repository packages the supplied `Trade_Warrior_Pro_V3_2.html` in an Android WebView app.

## Build an APK on GitHub (mobile-friendly)

1. Upload **all files and folders from this ZIP** into the root of your existing `Trade-Warrior-Pro` repository. Keep the folder structure.
2. Commit the upload to the `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build Trade Warrior Pro APK**.
5. If it has not started automatically, tap **Run workflow** and confirm.
6. Wait for the workflow to finish with a green check.
7. Open the successful workflow run, find **Artifacts**, and download `Trade-Warrior-Pro-V3.2-APK`.
8. Extract the downloaded artifact ZIP; install `app-debug.apk` on your Android phone.

## Notes

- This is a debug APK for personal testing/sideloading, not a Play Store release.
- This app is a money-management calculator only. It does not connect to Pocket Option, generate signals, or place trades.
- Session data is stored locally in the app's WebView storage on that device.
- Review and demo-test the calculations before relying on them. Recovery calculations do not guarantee a winning trade.
