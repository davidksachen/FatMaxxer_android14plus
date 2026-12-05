# Changes compared to the original FatMaxxer

Fork of [IanPeake/FatMaxxer](https://github.com/IanPeake/FatMaxxer), updated to run on Android 14 and newer.

## Build
- `compileSdkVersion` / `targetSdkVersion` 33 → 34 (`minSdkVersion` unchanged at 24)
- Gradle wrapper 8.2 → 9.7.1
- EJML pulled from Maven (`org.ejml:ejml-simple:0.40`) instead of a local `libs/` folder
- Removed unused ANT+ library (`android_antlib_4-14-0.jar`)

## AndroidManifest.xml
- Added `BLUETOOTH_ADVERTISE` permission (sensor emulator)
- Added `FOREGROUND_SERVICE_CONNECTED_DEVICE` permission (required on Android 14)
- `LocalService` and `BLEEmulator` declared with `exported="false"` and `foregroundServiceType="connectedDevice"`

## Code
- `BLEEmulator`: PendingIntent uses `FLAG_IMMUTABLE` (required on Android 12+)
- `MainActivity`:
  - Requests only missing permissions: `BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT` (+ `BLUETOOTH_ADVERTISE` when sensor emulation is enabled) on Android 12+, `ACCESS_FINE_LOCATION` on Android 6–11
  - Foreground service, Bluetooth and analysis start only after permissions are granted (`startBluetoothFeatures()`)
  - Uses `startForegroundService()` on Android 8+
  - Shows a message if Bluetooth permissions are denied
  - Notification channels created only on Android 8+; proper fallback notification on older versions

## Other
- README: Android compatibility section (SDK 34, Android 14+)
- `app-debug.apk` renamed to `fatmaxxer.apk`
