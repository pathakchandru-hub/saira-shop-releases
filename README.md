# Saira Shop: app releases

Install files for **Saira Shop**, the offline shop app for Saira Baby Shop & Ladies Collection, Dhangadhi.

This repository holds only the signed Android app (APK) and a small `update.json` file.
The installed app checks the latest release and offers new versions under **Home › New version available › Update now**.
There's no source code or shop data here: shop records stay on the owner's phone.

- Latest version info: `https://github.com/pathakchandru-hub/saira-shop-releases/releases/latest/download/update.json`
- Manual install: download the newest `Saira-Shop-<version>.apk` from **Releases**, open it on the phone, and choose **Update**.

Every release is signed with the same Saira key. Android refuses an update signed with any other key, and the app also checks each download's SHA-256 against `update.json`.
