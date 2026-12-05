# moataz-apps

Update feed for my Android apps: MTube, Ibreez, Ghaim and Adhkar.

Each app has one small file in `apps/<package>.json` with its latest version. An app reads its own file, compares `versionCode` with the installed one, and if the feed is newer it downloads the APK from `apkUrl`, checks `sha256`, and asks Android to install it.

Feed URL pattern:
`https://raw.githubusercontent.com/Moataz111195/moataz-apps/main/apps/<package>.json`

APKs are attached to GitHub Releases in this repo (one release per app version, tag like `mtube-v1.0.10`). Every APK is signed with the same key, so Android installs it as an update over the old one.

To publish a new version: create the release with the APK, then edit the app's JSON (versionName, versionCode, apkUrl, sha256, changelog).

No keys or secrets are stored here.
