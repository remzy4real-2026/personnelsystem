# OAUTHC PRMS - offline Android app (+ website)

The PHP/MySQL system was rewritten as an offline-first app. No server needed.
- Data is stored on the phone (IndexedDB), seeded from `oauth_prms.sql` (15 staff, 5 leave records, admin).
- Same code runs as an Android APK (WebView) and as a website/PWA on any static host.
- Optional internet sync (`sync-server/sync.php`) lets many phones share records.

## Build the APK
- GitHub: push this folder, open Actions > Build APK, download `OAUTHC-PRMS-offline-apk` (app-debug.apk, installable on Android 5.0+).
- Android Studio: open this folder > Build > Build APK(s).
- CLI (JDK 17 + Android SDK): `gradle assembleDebug`

## Website version
Upload the contents of `app/src/main/assets/www/` to any web host (HTTPS). Users can "Add to Home screen".

## First login
- Admin: username `admin`, password `admin` - change it under Admin > Account.
- Existing staff: original passwords were MD5 hashes that cannot be recovered; reset each via Admin > Reset Pwd (or staff re-register / CSV upload).
- Staff log in with file number + password.

## Notes
- Without sync each phone holds its own data; use Admin > Backup & Sync to back up/restore, or enable sync.
- The `audit/` equipment module is included under Admin > Equipment Audit.
