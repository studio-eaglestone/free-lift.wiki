# FAQ

**Language:** English · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-ko) · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-vi) · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-ja) · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-hi) · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-ta) · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-th)

## Is FreeLift free?

Yes. FreeLift is completely free. There are no accounts, ads, or paid tiers.

## Does FreeLift need an internet connection?

Not for workouts. FreeLift works offline and has no background network traffic. It uses the internet only when you confirm **Search for more languages** or a language pack download in the language picker, and it connects only to GitHub. It also reads or writes a file only when you choose to export a backup or import history.

## Where is my data stored?

Your records, profile, weights, programs, and settings are stored on your phone in FreeLift's private app storage. Downloaded language packs are cached in app-private storage too. Nothing is sent to a server. If you uninstall FreeLift or reset app data, export a backup first. **Reset app data** also deletes the selected language, downloaded language packs and templates, and the cached online language list.

## How do I move my data to a new phone?

1. On the old phone, open **Settings > Backup** and tap **Export JSON**.
2. Save the backup file somewhere you can open on the new phone.
3. On the new phone, install FreeLift, open **Settings > Backup**, tap **Import history**, and pick the backup file.

A FreeLift backup replaces your current saved data with the backup. Workout history, custom programs, and settings such as language, weight unit, default rest time, warm-up display, workout feedback switches, recovery cycle and failure rules, per-workout increase, per-exercise increments, and workout reminders are restored when they are in the backup. Downloaded language packs are not in the backup; if the saved pack is not installed, the app follows the system language. Backups from older versions do not contain settings, so importing one keeps the current settings.

## Can I sync FreeLift between phones?

There is no account or cloud sync. Use **Export JSON** and **Import history** to move your data.

## Can I import history from another app?

Yes. **Settings > Backup > Import history** accepts workout history in CSV or JSON format exported from another app. FreeLift detects the format automatically and skips sessions that already exist.

## Why did my weight not go up?

The next weight goes up when you complete all sets of an exercise and do not mark it as failed. If a set fails, the default rule repeats the same weight, and three failures in a row lower that exercise's next weight by 10% (a deload). In **Programs > Training style**, you can change the failure rule to repeat the same weight with no automatic deload, or to increase even after a failure, and you can change the per-workout increase. During a planned recovery week, weights stay at 90% with fewer sets and progress is paused. Bodyweight exercises add 1 rep after a success, and timed exercises add 5 seconds.

## Why can't I switch programs?

You cannot switch to another program after you record a set or a failed exercise in the current workout. Finish the workout first. If you started a workout by mistake, cancel it.

## How do I create my own program?

Open the **Programs** tab and tap **Create a program**. You can also open a built-in program and tap **Copy and edit**. The editor includes **Syntax help**. See [Custom programs](https://github.com/studio-eaglestone/free-lift/wiki/User-Guide#custom-programs) in the User Guide.

## Why didn't I get a workout reminder?

Check these points:

- **Get workout reminders** is on in **Settings > Workout reminder**, and a reminder time is selected.
- Your workout schedule includes today.
- You have not already finished or started a workout today. FreeLift skips the reminder on those days.
- On Android 13 or newer, notifications are allowed for FreeLift in device settings.

## Which languages and units does FreeLift support?

FreeLift comes with English and Korean. Other languages, including Hindi, Japanese, Tamil, Thai, and Vietnamese, are downloaded from GitHub with their localized built-in program templates through the language picker in **Settings > Language**. Open the picker to search locally, or confirm **Search for more languages** to fetch the GitHub list and download a language pack. Built-in programs switch automatically with the language; custom programs stay unchanged. Downloaded packs work offline and can be removed in the picker; removing the active pack returns to Follow system language. You can also choose **Follow system language** to use your phone language. If your phone language has no language pack, FreeLift uses English. Weights can be shown in kg or lb in **Settings > Weight unit**.

## How do I update FreeLift?

FreeLift is not in an app store. New versions are published on the [Releases page](https://github.com/studio-eaglestone/free-lift/releases). Open the latest release and install the newest APK. Early `v0.x` releases are marked **Pre-release**.

## Is FreeLift a medical device?

No. FreeLift is a workout log, not a medical device, and it does not give medical advice. Talk to a doctor before you start a program if you have pain or a health condition.

## How do I report a bug or request a feature?

Use [GitHub Issues](https://github.com/studio-eaglestone/free-lift/issues). FreeLift is owned and maintained only by its author. The repository is public and Issues are enabled, so anyone with a GitHub account can open an issue. Bug reports and feature requests are welcome.

For a bug, include the app version, Android version, and steps to reproduce it. Do not include personal data. GitHub allows forks and pull requests, but the author does not merge outside changes; issue reports and ideas are the supported way to contribute. A Discord community is planned for later.

For security problems, report them privately as described in [SECURITY.md](https://github.com/studio-eaglestone/free-lift/blob/main/docs/SECURITY.md), not in a public issue.

---

[Back to Home](https://github.com/studio-eaglestone/free-lift/wiki/Home)
