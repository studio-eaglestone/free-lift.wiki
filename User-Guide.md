# User Guide

**Language:** English · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/User-Guide-ko) · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/User-Guide-vi) · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/User-Guide-ja) · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/User-Guide-hi) · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/User-Guide-ta) · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/User-Guide-th)

This guide covers the four tabs in FreeLift, from first launch to backups.

**Contents**

- [First launch](#first-launch)
- [Workout tab](#workout-tab)
- [Programs tab](#programs-tab)
- [History tab](#history-tab)
- [Settings tab](#settings-tab)
- [Backup and restore](#backup-and-restore)
- [Privacy and safety](#privacy-and-safety)
- [Credits and sources](#credits-and-sources)

## First launch

When you open FreeLift for the first time, the welcome screen lets you choose your language. Tap the language button to open the language picker. You can search locally by language name and choose **Follow system language** to use your phone language. Use **Search for more languages** to fetch the GitHub list and download a pack after you confirm. A pack includes the app text and all built-in program templates, so choosing it switches built-in programs to that language automatically. Custom programs stay unchanged. You can change the language later in **Settings > Language**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/studio-eaglestone/free-lift/screenshots/06-language-en.png" width="300" alt="FreeLift language picker with search, Follow system language, and the language list"><br>
  <sub>Language picker: search languages or follow your phone language.</sub>
</p>

Choose **Find my starting weights** to get weight suggestions for the main lifts. The setup asks about:

- your lifting experience,
- a recent weight you could lift for 10 reps (optional),
- your sex (you can choose **Prefer not to say**),
- your body weight, and
- your age.

You can edit any suggested weight before you continue. If you do not want suggestions, choose **Skip and start now** to use the default weights.

The setup also explains the 12-week starter block: three workouts a week, workout A and B alternating, at least one rest day between workouts, and a goal of 36 workouts. Weight goes up when you succeed.

FreeLift is not a medical device. Talk to a doctor before you start a program if you have pain or a health condition.

## Workout tab

The **Workout** tab shows your current program, your next workout day and date, and the exercises for that day with sets, reps, and target weights.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/studio-eaglestone/free-lift/screenshots/01-workout.png" width="300" alt="FreeLift Workout tab with a completed set and the rest timer running"><br>
  <sub>Workout tab: log a set and the rest timer starts.</sub>
</p>

### Log a workout

1. Tap **Start workout**.
2. Tap the round button next to an exercise to complete a set. Each set is saved right away.
3. If you miss a set, tap **Mark as failed**. Tap **Clear failure** if you marked it by mistake.
4. Tap **Finish workout** when you are done.

If you finish with some sets not complete, FreeLift asks you to confirm. Those sets are recorded as failed.

After you finish, the **Workout complete** summary shows which exercises went up, failed, or deloaded, the next workout, and any new badges. A short paper-confetti burst and a cheer sound also play when the celebration switch is on; confetti needs system animations enabled.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/studio-eaglestone/free-lift/screenshots/04-summary.png" width="300" alt="FreeLift Workout complete summary with next weights and the next workout"><br>
  <sub>Workout complete: see your next weights and the next workout.</sub>
</p>

To start over by mistake, tap **Cancel workout**. Your sets and warm-up progress from that workout are not saved.

### Rest timer

The rest timer starts automatically after each working set and each warm-up set. The remaining time appears at the bottom of the workout screen.

- Tap **+15s** or **−15s** to change the rest time.
- Tap **Skip rest** to end the rest early.
- A failed set gets extra rest.
- The phone plays a boxing-bell sound and vibrates briefly when the rest timer ends. You can turn the sound off in **Settings > Workout feedback**; vibration stays on.

### Warm-up and plate calculators

When **Show warm-up sets** is on in Settings, warm-up rows appear before the working sets for each exercise. Both calculators are available during a workout:

- **Warmup calculator** shows suggested warm-up sets for the exercise. The suggestion is a simplified mix of ExRx.net's 50%/75% warm-up and the rep-taper ramps from Starting Strength and StrongLifts; it is not an official standard.
- **Plate calculator** shows the plates to load on each side. If the weight cannot be loaded with the selected plates, it shows **Cannot load: <weight>**.

### How weights change

- When you complete all sets of an exercise and do not mark it as failed, the next weight goes up automatically by the exercise increment. You can change each weighted exercise's increment directly on the current program page. Custom programs can also set their own weight increase.
- If an exercise fails, the default rule repeats the same weight, and three failures in a row lower that exercise's next weight by 10% (a deload). You can choose a different failure rule in the **Training style** card on the Programs tab: repeat the same weight and deload after three failures (default), repeat the same weight with no automatic deload, or increase the failed exercise by the workout increase.
- **Increase each workout** in the **Training style** card sets the increase for all weighted exercises from 1 to 10 steps of 2.5 kg or 5 lb.
- Planned recovery weeks are separate. During a recovery week, weights and sets are reduced and progress is paused.
- For bodyweight exercises, each success adds 1 rep. For timed exercises, each success adds 5 seconds.

### 12-week starter block

The **12-week starter block** card tracks your first 36 workouts. It shows the current week, how many workouts are left, and the start date. Turn on **Show goal if all sets succeed** to see the maximum goal if every workout succeeds. When you finish the block, FreeLift shows a completion message. This card is hidden on the Workout tab while planned recovery weeks are on, because the recovery card tracks your cycle instead.

## Programs tab

The **Programs** tab shows your current program and the built-in programs.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/studio-eaglestone/free-lift/screenshots/03-programs.png" width="300" alt="FreeLift Programs tab with the active Base 5×5 program and the Wave 5×5 training style card"><br>
  <sub>Programs tab: active program and the Training style card.</sub>
</p>

### Built-in programs

| Program | Workouts | Days in program |
| --- | --- | --- |
| **Base 5×5** | 3 a week, alternating workout A and B (default) | 2 |
| **Base 5×5 Plus** | 3 a week, rotating workouts A, B, and C | 3 |
| **Beginner Linear 5×5** | 3 a week, alternating A and B with at least one rest day | 2 |
| **Push Pull Legs 3-Day** | 3 a week: push, pull, and legs | 3 |
| **Upper Lower 4-Day** | 4 a week: upper power, lower power, upper hypertrophy, and lower hypertrophy | 4 |

Tap **Find programs** to search by program or exercise. Open a program and tap **Start this program** to make it active.

You cannot switch programs after you record a set or a failed exercise in the current workout. Finish the workout first.

### Custom programs

Tap **Create a program** to write your own program as text. You can also open a built-in program and tap **Copy and edit** to use it as a template; the editor opens with a clean template and comments in your current language, with no mixed languages. Tap **Syntax help** in the editor for the format. Custom programs are never changed when you switch languages or update a language pack.

Example:

```text
name: My Program
description: My three-day-a-week workout

## Workout A
squat / 5x5 / 20kg / +2.5kg / 180s
bench / 5x5 / 20kg
Plank / 3x30s / 60s

## Workout B
squat / 5x5 / 20kg
ohp / 5x5 / 20kg
deadlift / 1x5 / 40kg
Pull-Up / 3x8 / bw / 90s
```

- Start each workout day with `##`.
- Write an exercise as `Exercise name / sets x reps / weight / increment / rest`. The increment and rest are optional.
- Weight can be written as `20kg` or `45lb`. Use `bw` for bodyweight exercises.
- For timed exercises, write the target in seconds, such as `3x30s`.
- Built-in exercise IDs are `squat`, `bench`, `row`, `ohp`, and `deadlift`. You can also write a built-in exercise by its name or alias in any installed language pack. Any other name becomes your own custom exercise.
- Lines that start with `#` are comments.
- Built-in templates use one language per pack, so they do not need language tags. To show text in more languages in a custom program, put a locale tag before each part, such as `[en] Base 5×5 | [vi] 5×5 cơ bản`. Text without tags still reads in the older `Korean | English | Vietnamese` order.
- Set workout frequency and warm-up display in **Settings**.

Tap **Save** or **Save and start** when the program is ready. If a line has a mistake, FreeLift lists the lines to fix.

Your own programs appear under **My programs**. You can edit or delete them. Deleting a program does not delete your workout history.

### Training style, failure rules, and recovery weeks

The **Training style** card under your current program lets you shape the progression rules. It has three one-tap presets:

- **Beginner 5×5:** planned recovery week off, repeat a failed weight, and deload 10% after three failures in a row.
- **5×5 + recovery week:** 8 training weeks and 1 recovery week; after recovery, continue from the pre-recovery weight.
- **Wave 5×5:** 8 + 1 weeks with a failure deload, and each new cycle returns to the cycle start weight plus the cycle increase (2.5 kg or 5 lb by default).

**Custom** appears when your rules differ from the presets. The **My program rules** box shows the current rules in plain language and updates as you change settings.

**Planned recovery week** is an independent switch. When it is on:

- After 4–8 training weeks (default 8), take 1–2 recovery weeks (default 1). You can also choose **Custom** and enter 1–24 training weeks or 1–8 recovery weeks.
- Recovery workouts use 90% of your normal working weight and 3 sets instead of 5. Progress is paused during recovery, and your normal weights return afterward. A recovery week never blocks you from training.
- The card shows the time until the recovery week, a progress bar, your last workout's target weights, and the current week's goal with days left. **Start recovery week early** ends the current block early after a confirmation.
- **Cycle start date** shows when the current cycle began. Tap **Change** to pick a date; FreeLift counts the finished training workouts since that day as the current cycle progress.
- **New cycle start weight** chooses how the next cycle starts: continue from the pre-recovery weight, or return to the cycle start weight. **Increase in next cycle** adds the **Cycle increase** amount to every weighted exercise when the next cycle starts. A **Next cycle example** line previews the result.
- While planned recovery weeks are on, the Workout tab shows a **Periodic recovery week** card with the current week's goal and a recovery banner during a recovery week. The 12-week starter block card is hidden so you see one cycle tracker.

Use **When a set fails** in the detail settings to choose the failure rule:

- **−10% after 3 failures** (default): repeat the same weight; three failures in a row deload that exercise by 10%.
- **Repeat the same weight:** repeat the same weight and never deload automatically.
- **Increase instead:** add the workout increase to the failed exercise on its next workout.

You can also change **Increase each workout** (1–10 steps of 2.5 kg or 5 lb) and change each weighted exercise's increment on the current program page. Per-exercise increments and recovery settings are saved in your data and JSON backups.

### Basis and sources

FreeLift's training styles are practical progression rules, not an official standard. The default beginner 5×5 rule follows the common reactive deload idea from StrongLifts 5×5: repeat a failed weight and lower that lift by 10% after three failed sessions in a row. The optional planned recovery week follows general deload guidance: shorter blocks of 4–8 training weeks, about a week of recovery, lighter load, and fewer sets. Research does not show that 8 training weeks + 1 recovery week is the best schedule for everyone, so use the custom lengths to fit your own training.

Sources for the training rules:

- StrongLifts Support, progression and reactive deload — https://support.stronglifts.com/article/71-progression
- Starting Strength, discussion of repeated attempts and resets — https://startingstrength.com/resources/forum/general-q-and-a/92760-advanced-novice-transition-failure-10-deload-happens.html
- NSCA, "A Practical Guide to Deloading" — https://www.nsca.com/globalassets/certification/rscc/2026-renewal/scj--practical-guide-to-deloading.pdf
- Sports Medicine – Open, Delphi consensus on deloading — https://link.springer.com/article/10.1186/s40798-023-00633-0
- Sports Medicine – Open, athlete deload survey — https://link.springer.com/article/10.1186/s40798-024-00691-y
- "The Science and Practice of Periodization" — https://instituteofmotion.com/wp-content/uploads/2021/01/The_Science_and_Practice_of_Periodization.pdf

The full research notes and all sources are in [docs/periodization.md](https://github.com/studio-eaglestone/free-lift/blob/main/docs/periodization.md).

## History tab

The **History** tab collects your progress in one place.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/studio-eaglestone/free-lift/screenshots/02-history.png" width="300" alt="FreeLift History tab with streak, total volume, Big 3 total, best Big 3 record, and weekly report"><br>
  <sub>History tab: streak, Big 3 total, best Big 3 record, weekly report, and more.</sub>
</p>

- **Progress summary:** your weekly streak, workouts this week, days together, total workouts, total volume, and goal hits in the last 4 weeks.
- **Weekly report:** sessions and volume for this week and last week, with the change from last week.
- **Goal weights:** tap **Manage goals**, choose an exercise, and set a target weight. FreeLift shows your progress toward the goal.
- **Attendance calendar:** shows workout days, rest days, scheduled days, today, and a workout in progress. Recovery-week workout days use a separate color and are grouped together by week, with a recovery count in the month summary. Use the arrows to change month. Tap a day to see its workouts.
- **Big 3 total:** the combined total for Squat, Bench Press, and Deadlift. The card also shows your **best Big 3 total** and the first date you reached it.
- **Growth graph:** choose an exercise, a metric (**Weight**, **e1RM** (estimated one-rep max), **Volume**, **Total reps**, or **Total time**), and a range (**4 weeks**, **6 months**, **1 year**, or **All**). Long ranges are grouped when needed. Tap a point to see its value, and use **View this exercise history** to see that exercise's sessions.
- **Badges:** earn badges for your first workout, 10, 25, 50, and 100 workouts, a 4-week or 12-week streak, 1,000 kg and 10,000 kg of total volume, and reaching a goal weight.
- **Recent workouts:** your latest sessions appear first. Scroll to load older sessions, or search by exercise or date. Tap a workout to see its total volume, duration, sets, and each exercise's result. In the detail view, tap **Edit** to change weights, target reps or seconds, completed sets, or the failed mark, or tap **Delete** to remove the workout after confirmation. Deleted workouts can be restored with **Undo**. Editing and deleting update graphs, records, streaks, the calendar, and badges, but do not change your current working weights or the next workout order.

## Settings tab

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/studio-eaglestone/free-lift/screenshots/05-settings.png" width="300" alt="FreeLift Settings tab with language, weight unit, rest time, and Workout feedback switches"><br>
  <sub>Settings tab: language, weight unit, rest time, and workout feedback.</sub>
</p>

- **Language:** English and 한국어 are built in; other languages, including Tiếng Việt, 日本語, हिन्दी, தமிழ், and ไทย, are downloaded from GitHub with their localized built-in program templates. Tap the language row to open the searchable picker. Choose **Follow system language** to use your phone language, or choose **Search for more languages** to get the GitHub list and download, update, or remove language packs. Built-in programs switch automatically with the language; custom programs stay unchanged. Updates appear when the app text or any template changes. Downloaded packs are stored on your phone and work offline. Removing the active pack returns to Follow system language. If the phone language has no language pack, the app uses English.
- **Weight unit:** kg or lb. This changes weights, weight increases, and the calculators.
- **Default rest time:** choose how long the rest timer runs after a set.
- **Workout feedback:** turn the **Rest timer sound** on or off, and turn the **Workout celebration animation** (confetti and cheer sound) on or off. Confetti also needs system animations enabled; the cheer sound still plays when system animations are off.
- **Loaded program settings:** turn **Show warm-up sets** on or off, and choose your **Workout schedule**.
  - With **Pick weekdays**, select the days you train.
  - With **Use an interval**, choose **Every day**, **Every other day (1 rest day)**, or the number of rest days between workouts.
  - The next workout date updates right away.
- **Exercise weights:** adjust your current weight for each exercise. The change applies to the calculators and future increases.
- **Workout reminder:** turn on **Get workout reminders** and choose a reminder time. FreeLift sends one local reminder on a workout day. It skips the reminder if you already trained or started a workout that day. On Android 13 and newer, allow notifications when asked.
- **Backup:** export a backup or import history. See below.
- **Reset app data:** delete all records, profile, weights, settings, language selection, downloaded language packs and templates, and the cached online language list, and start the welcome setup again. FreeLift asks for several confirmations and a countdown. This cannot be undone, so export a backup first.
- The app version appears at the bottom of Settings.

## Backup and restore

Open **Settings > Backup** to manage your data.

- **Export JSON** saves your records and weights as a JSON file. Pick a folder or file location when Android asks. After saving, FreeLift shows **Backup saved.**
- **Import history** opens a file picker. Pick a FreeLift backup or a workout history file in CSV or JSON format exported from another app. FreeLift detects the format automatically.
  - A FreeLift backup restores your saved data. It replaces the app data you have now.
  - A CSV or JSON history file adds workouts to your history and skips sessions that already exist.

Workout history, custom programs, and settings such as language, weight unit, default rest time, warm-up display, workout feedback switches, recovery cycle and failure rules, per-workout increase, per-exercise increments, and workout reminders are restored from a FreeLift backup. Downloaded language packs are cache and are not included; if the saved pack is not installed, the app follows the system language. Backups from older versions do not contain settings, so importing one keeps the current settings.

If a file cannot be read, FreeLift shows **Could not read the history file.**

## Privacy and safety

- FreeLift runs on your phone. It has no account, no server, no cloud sync, no ads, and no analytics.
- No network is used unless you ask to search for or download a language pack. FreeLift connects only to GitHub and sends no workout or profile data. Your data does not leave your phone unless you choose to export a file or ask for a language pack.
- FreeLift uses vibration and short sounds for the rest timer and a celebration effect on workout completion, uses local notifications for workout reminders, restores reminders after the phone restarts, and uses the internet and network state permissions only for language pack searches and downloads you confirm.
- FreeLift is not a medical device. Talk to a doctor before you start a program if you have pain or a health condition.

## Credits and sources

- **Training rules:** the basis and source list is under [Training style, failure rules, and recovery weeks](#training-style-failure-rules-and-recovery-weeks). The full research notes are in [docs/periodization.md](https://github.com/studio-eaglestone/free-lift/blob/main/docs/periodization.md).
- **Warm-up guidance:** a simplified mix of ExRx.net's 50%/75% warm-up and the rep-taper ramps from Starting Strength and StrongLifts. It is not an official standard.
- **Rest timer bell:** CC0 boxing-bell sound effect.
- **Workout cheer:** "Cheers" by Nocturnal_Vanguard (AuraVoice) on OpenGameArt — https://opengameart.org/content/cheers-0 — CC0 1.0.
- **Libraries and license notices:** see [THIRD_PARTY_NOTICES.md](https://github.com/studio-eaglestone/free-lift/blob/main/docs/THIRD_PARTY_NOTICES.md).

See the [Privacy details](https://github.com/studio-eaglestone/free-lift/blob/main/docs/privacy.md) in the main repository.

---

[Back to Home](https://github.com/studio-eaglestone/free-lift/wiki/Home)
