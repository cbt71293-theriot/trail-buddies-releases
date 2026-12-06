# Trail Buddies — releases

Public update feed for the Trail Buddies Android game. This repo holds ONLY
the update manifest (`version.json`) and, in Releases, the APK files — no
source code and no secrets. The app reads `version.json` from:

https://raw.githubusercontent.com/cbt71293-theriot/trail-buddies-releases/main/version.json

Publishing an update: bump versionCode/versionName in the app, build the
release APK, create a GitHub release here with the APK attached, then update
`version.json` (versionCode, versionName, changelog for THAT update only,
apkUrl pointing at the new release asset). Every installed copy is then
offered the update on its next launch.
