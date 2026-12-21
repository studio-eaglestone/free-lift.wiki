# Troubleshooting

**Language:** English · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ko) · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-vi) · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ja) · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-hi) · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ta) · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-th)

## "App not installed as package conflicts with an existing package"

This error means the installed FreeLift app and the downloaded APK use different signing keys. It usually happens when an older debug build is installed on your phone. Release APKs use the same release signing key for every version, so updates between release versions install normally.

1. Open the installed FreeLift app and export a JSON backup (**Settings > Backup > Export JSON**).
2. Uninstall the old FreeLift app. Uninstalling deletes its local data, so export the backup first.
3. Download the latest `FreeLift-v<version>.apk` from [GitHub Releases](https://github.com/studio-eaglestone/free-lift/releases/latest) and install it.
4. Open FreeLift. On the welcome screen, tap **Skip and start now**. Open **Settings > Backup > Import history** and choose the backup file. Workout history, custom programs, language, weight unit, default rest time, warm-up display, workout feedback switches, recovery cycle and failure rules, per-workout increase, per-exercise increments, and workout reminder settings are restored. Downloaded language packs are not in the backup; if the saved language pack is not installed, the app follows the system language. Backups from older versions do not contain settings, so importing one keeps the current settings.

Debug builds use application ID `com.studioeaglestone.freelift.debug`, app name `FreeLift Debug`, and version name suffix `-debug`. They install as a separate app and do not block release updates.

## Other install problems

If Android blocks installation or you have another install problem, see [Install](https://github.com/studio-eaglestone/free-lift/wiki/Install) or the [FAQ](https://github.com/studio-eaglestone/free-lift/wiki/FAQ).

---

[Back to Home](https://github.com/studio-eaglestone/free-lift/wiki/Home)
