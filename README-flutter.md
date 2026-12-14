# FitTrack – free, offline calorie & step tracker (Flutter)

No account, no subscription, no ads, no cloud. All data lives in a local SQLite
database on the device. The only optional network feature is the barcode lookup
(Open Food Facts); everything else works offline.

> **Status:** the code was written without a Flutter SDK available, so it has
> **not** been compiled, analysed or run yet. Follow *Getting started* and fix
> anything `flutter analyze` reports before shipping. Unit tests were written
> and their expected values checked by hand/script, but have not been executed.

## Getting started

```bash
# Flutter >= 3.27 (Dart >= 3.6) required
./tool/setup_platforms.sh      # flutter create + permissions, minSdk, desugaring
flutter analyze
flutter test
flutter run                    # use a physical phone: emulators have no step sensor
```

`setup_platforms.sh` generates `android/` and `ios/`, then
`tool/patch_platforms.py` adds: `ACTIVITY_RECOGNITION`, `CAMERA`,
`POST_NOTIFICATIONS`, `INTERNET`, optional step-counter/camera features,
`minSdk 23`, core-library desugaring (needed by `flutter_local_notifications`)
and the iOS usage strings. It is idempotent.

## 1. Architecture

Layered, with one-way dependencies: **screens → providers → repository → database**.

| Layer | Responsibility |
|---|---|
| `core/` | Pure Dart: theme, calculations (`Calc`, `Units`), statistics, formatting, motivation text. Unit-tested. |
| `data/` | `models.dart`, SQLite `AppDatabase` (schema + seeding), `Repository` (the only place with SQL), `food_seed.dart`. |
| `providers/` | `ChangeNotifier`s (provider package): settings, food, water, weight, steps, plus `DataRevision` (bumped after any write so chart screens reload) and `NavController`. |
| `services/` | Local notifications, Open Food Facts client. |
| `screens/`, `widgets/` | UI. Reusable: `AppCard`, `ProgressRing`, `BarSeriesChart`, `LineSeriesChart`, `MacroPie`, `RevisionBuilder`, … |

Key decisions
- Everything is stored **metric**; `Units` converts for display/input only.
- A food diary entry stores a **snapshot** of its nutrition, so editing a food later never rewrites history.
- Sensor steps and manually-added steps are stored in **separate columns** and labelled separately in the UI. No step data is ever generated.
- Calorie goal = Mifflin-St Jeor BMR × activity factor, −500 kcal to lose / +300 to gain, with a 1,500 (male) / 1,200 (female/other) kcal floor. All figures are labelled estimates.

## 2. Folder structure

```
lib/
  main.dart            app.dart
  core/      calc.dart  format.dart  motivation.dart  stats.dart  theme.dart
  data/      database.dart  models.dart  repository.dart  food_seed.dart
  providers/ app_state.dart  settings_provider.dart  food_provider.dart
             water_provider.dart  weight_provider.dart  step_provider.dart
  services/  notification_service.dart  open_food_facts.dart
  screens/
    home_shell.dart                 (bottom navigation, lifecycle)
    home/        home_screen.dart
    food/        food_screen  add_food_screen  food_detail_sheet
                 food_editor_sheet  edit_entry_sheet  barcode_scanner_screen
    activity/    activity_screen.dart
    analytics/   analytics_screen.dart
    profile/     profile_screen  profile_form_screen
    water/       water_screen.dart
  widgets/   common.dart  charts.dart  progress_ring.dart
test/        calc_test  repository_test  widgets_test
tool/        setup_platforms.sh  patch_platforms.py
```

## 3. Dependencies

`provider` (state), `sqflite` + `path` (SQLite), `shared_preferences` (profile JSON,
step bookkeeping), `fl_chart` (charts), `intl`, `pedometer` (hardware step counter),
`permission_handler`, `flutter_local_notifications`, `mobile_scanner` (barcode),
`http` (optional barcode lookup), `share_plus` + `path_provider` (data export).
Dev: `flutter_lints`, `sqflite_common_ffi` (host-side DB test).

## 4. Database schema (SQLite, `fittrack.db`, v1)

```
foods(id PK, name, category, serving_label, serving_grams, calories, protein, carbs,
      fat, fiber, is_custom, is_favorite, barcode, use_count)          idx: name
food_entries(id PK, date 'yyyy-MM-dd', meal, food_id, name, serving_label, quantity,
             calories, protein, carbs, fat, fiber, created_at)          idx: date
water_entries(id PK, date, amount_ml, created_at)                       idx: date
weight_entries(id PK, date UNIQUE, weight_kg, created_at)
step_days(date PK, sensor_steps, manual_steps, active_seconds)
```
Profile & goals are a JSON blob in `SharedPreferences` (`profile_v1`). The ~100 seeded
foods (eggs, chicken, rice, breads, milk, fruit, vegetables, meat, fish, nuts and
Pakistani dishes such as biryani, nihari, daal, roti, chapati, paratha) are inserted on first launch.
A further 241 foods from `tool/data/FitTrack_Food_Nutrition_Database.xlsx` are generated into
`lib/data/food_seed_extra.dart` by `python3 tool/import_foods.py` (the sheet has no fat column, so fat is
derived from calories − 4·protein − 4·carbs + 2·fibre). Existing installs receive them through the v1→v2
database migration without touching user data. Foods whose portion has no single weight (e.g. "1 plate")
store a serving weight of 0 and hide the grams option.

## 5. Roadmap

1. ✅ Core, theme, DB, models, repository, food database
2. ✅ Providers (settings, food, water, weight, steps)
3. ✅ Home dashboard, food diary, add/edit/delete, favorites, custom foods, barcode
4. ✅ Water tracker, weight log
5. ✅ Activity tab (live steps, permission flow, weekly/monthly stats), analytics with date filters
6. ✅ Profile & settings: units, theme, notification prefs, export, reset
7. ⏳ Run on real devices; verify on Xiaomi/Samsung battery-saver behaviour
8. Ideas: foreground-service step logging, home-screen widget, CSV export, reminders

## Step counting – limitations

- Uses the hardware step counter (`TYPE_STEP_COUNTER` / CoreMotion). It counts while the app is closed; FitTrack stores the difference between readings and credits it when the app next receives a reading.
- **Reboot:** the counter resets to 0. FitTrack detects the drop and restarts from the new value, so steps taken between the reboot and the first reading are lost.
- **Gaps:** if more than 18 h pass between readings, the steps in between are not credited (they can't be attributed to a day). Steps taken before midnight but delivered after it count toward the new day.
- **Manufacturer battery savers** (Xiaomi, Huawei, Oppo, Vivo, some Samsung) may kill the app; set FitTrack to "No restrictions".
- **No sensor / permission denied:** the Activity tab explains why and offers clearly-labelled manual entry; nothing is fabricated.
- Emulators have no step sensor – test on a physical device.


## Recent additions (unverified — not compiled in the authoring environment)
- **Recipes** (`lib/screens/recipes/`): build a dish from ingredients, get per-serving nutrition, reuse it as a food.
- **Type what you ate** (`lib/core/nl_food_parser.dart`, `nl_food_matcher.dart`, `screens/food/nl_log_sheet.dart`): offline English / Roman Urdu parser; every line is reviewed, and amounts the user did not state are marked *Amount assumed*.
- **Copy previous day** on empty meal cards.
- **Database v3**: `sugar`, `sat_fat`, `sodium_mg`, `source`, `recipe_id` on `foods`; `recipes` and `recipe_items` tables.
- See `docs/AUDIT_AND_ROADMAP.md` for status and what is not built.
- **Calorie pace** (0.25 / 0.5 / 1 kg per week), **body measurements** (DB v4) and a **weekly report**, all under Profile.
