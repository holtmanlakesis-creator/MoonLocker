# MoonLocker

Non-root Android AppLock utility (`com.MoonLocker.privacy.modelock`) built with pattern verification, `FLAG_SECURE`, and layered firewall guards.

## Features
- **App Lock Gate:** `AppLockAccessibilityService` intercepts locked apps, checks your SHA-256 pattern in `LockviewcodeActivity`, and relaunches the target app on unlock.
- **Control Plane Guard:** `MainActivity` gates `listview1` behind a pattern flow, includes MoonLocker in the list, and uses `SessionUnlockGuard` instead of trusting `main_unlocked` intent extras.
- **Brute-Force Cooldown:** Persistent 5-attempt / 30-second lockout (`failed_attempts`, `lockout_until_ms`) stored in `applock_prefs`.
- **Uninstall Guard:** `MoonLockerAdminReceiver` (`DeviceAdminReceiver`) blocks casual uninstalls while Device Admin is active.

## Setup
1. Install the signed release APK from **Releases** (`MoonLocker-v1.0.apk`).
2. Open **MoonLocker** and set your pattern.
3. Enable **Accessibility** for MoonLocker in Android Settings.
4. Enable **Device Admin** when prompted.
5. Lock sensitive apps, browsers (Chrome, Google), stores (Play Store, F-Droid, Sketchub), file managers, and **Settings**.

## Notes & Limitations
- Disable **Device Admin** in Settings before major APK rebuilds or signature changes.
- Keep **Wireless/USB debugging** off when not testing; this does not block authorized ADB/Shizuku shell commands, Safe Mode, or OS resets.
