# Sadiq engineering playbook

A personal guide for working on Sadiq. It covers:

1. Where things live (architecture map).
2. One feature traced from screen to database.
3. The Riverpod and logging patterns you will see every day.
4. The bug types that keep coming back in review.
5. A checklist to run before you open a merge request (MR).
6. What to read next.

Rules live in `AGENTS.md` and `test/TESTING.md`. This file does not replace them. When this file and
those disagree, those win.

Last checked against the code: 2026-12-06, branch `feature/Migrate-the-codebase-and-enforce-the-logger`.

---

## 1. Architecture map

### 1.1 Folder layout

The code is **feature-first**: each feature has its own folder in `lib/`. Inside a feature, files are
split by job:

| Subfolder  | What goes there                                                     | Example                                          |
|------------|---------------------------------------------------------------------|--------------------------------------------------|
| `data/`    | Talks to storage or the network: drift databases, repositories, local services, remote services | `lib/goals/data/my_goals_database.dart`          |
| `domain/`  | Riverpod providers and notifiers. Business rules live here.         | `lib/goals/domain/my_goals_provider.dart`        |
| `model/`   | Plain data classes.                                                 | `lib/goals/model/my_goal.dart`                   |
| `ui/`      | Full pages (screens).                                               | `lib/goals/ui/my_goals_page.dart`                |
| `widget/`  | Smaller reusable pieces of a page.                                  | `lib/goals/widget/goals/goal_tile.dart`          |
| `service/` | Helpers that do one job, e.g. image generation.                     | `lib/dua/service/dua_image_generator.dart`       |
| `util/`    | Small functions and constants.                                      | `lib/goals/util/goal_text.dart`                  |

Shared code:

| Folder                | What it holds                                                                 |
|-----------------------|-------------------------------------------------------------------------------|
| `lib/core/logging/`   | `AppLogger`, the one logging API. Read `logging.md` there.                    |
| `lib/core/network/`   | `network_client.dart`, the HTTP client.                                       |
| `lib/common/`         | App config, base widgets, `Dimens`, colors, `reportNonFatal`, the drift connection helper. |
| `lib/theme/`          | Theme and color tokens.                                                       |
| `lib/localization/`   | `LocaleKey` (`lib/localization/model/locale_key.dart:34`). Translations are `assets/translations/*.arb`. |
| `lib/navigation/`     | Routes and deep links (`lib/navigation/ui/routes.dart`).                      |
| `lib/content/`        | Downloads and updates the content databases (Quran, Dua, translations).       |
| `lib/sync/`           | Sends goals and the library to the server (`phased_sync_repository.dart`).   |

Biggest features by file count: `quran` (98), `goals` (74), `home` (40), `account` (31).

### 1.2 Feature docs

Most features have three doc files. Read them before you change the feature (rule in `AGENTS.md`):

- `lib/<feature>/<feature>.md`: for humans. What the feature does.
- `lib/<feature>/<feature>.agent.md`: code map, edge cases, decisions, gotchas.
- `lib/<feature>/CLAUDE.md`: points the AI tool at the agent doc.

The **gotchas** section of the `.agent.md` file is the most useful part. It lists the traps other
people already fell into.

### 1.3 The drift databases

drift = a library that turns Dart classes into SQLite tables and type-checked queries.

| Database                       | File                                                   |
|--------------------------------|--------------------------------------------------------|
| Bookmarks                      | `lib/bookmark/data/bookmark_database.dart`             |
| Dua content                    | `lib/dua/data/dua_database.dart`                       |
| Missions                       | `lib/goals/data/missions_database.dart`                |
| My goals                       | `lib/goals/data/my_goals_database.dart`                |
| Notification events            | `lib/notification/data/notification_events_database.dart` |
| Quran topics                   | `lib/quran/data/topic_database.dart`                   |
| Quran words                    | `lib/quran/data/word_database.dart`                    |
| Social proof                   | `lib/social_proof/data/social_proof_database.dart`     |

Each one has a `schemaVersion` and a `MigrationStrategy`. A migration = code that upgrades an old
database file on a user's phone to the new table layout. Example: `bookmark_database.dart:107`
(version 5) and `:110` (the migration). **Changing a schema needs approval first** (`AGENTS.md`,
"Ask first").

New local data goes into an existing database with a migration, not a new database.

---

## 2. One feature, screen to database: "My goals"

Follow this path once with the code open. Every other feature uses the same shape.

```
MyGoalsPage (ui)
  │  ref.watch(goalsNotifierProvider)          my_goals_page.dart:148
  ▼
GoalsNotifier (domain)                         my_goals_provider.dart:207
  │  ref.watch(myGoalsRepositoryProvider)      my_goals_provider.dart:210
  ▼
MyGoalsRepository (data)                       my_goals_repository.dart:9
  │  _db.getCurrentGoals(...)                  my_goals_repository.dart:30
  ▼
MyGoalsDatabase (data, drift)                  my_goals_database.dart:180
     getCurrentGoals → SQL                     my_goals_database.dart:418
```

Words used above:

- **provider** = an object Riverpod uses to create and cache a value. Widgets ask for it; Riverpod
  builds it once and shares it.
- **notifier** = a provider that also has methods to change its value (`addGoals`, and so on).
- **repository** = a class that hides where data comes from. The notifier does not know it is SQLite.

Where the pieces are created: `my_goals_provider.dart:82-94`.

- `goalsLocalServiceProvider` wraps `SharedPreferences` (small key-value settings).
- `myGoalsRepositoryProvider` builds the repository and closes it on dispose (`ref.onDispose`).

Both are `keepAlive: true`, so they live for the whole app session.

When the user changes goals, the screen calls a method on the notifier:
`ref.read(goalsNotifierProvider.notifier).addGoals(...)` (`my_goals_page.dart:77`).

---

## 3. Patterns you see every day

### 3.1 Riverpod: read the real examples in `my_goals_provider.dart`

| Pattern | Where | Why |
|---------|-------|-----|
| `ref.watch` inside `build()` | `:210` | `build` reruns when the watched value changes. Use it to depend on something. |
| `ref.read` inside methods | `:227` | A method runs once per tap. It must not subscribe. |
| `ref.watch(x.select(...))` | `:215-217` | Rebuilds only when the user id changes, not on a theme or language change. |
| Read before `await` | `:230` | The provider can be disposed while it waits. Read everything you need first. |
| `if (!ref.mounted) return` after `await` | `:252` | Do not write `state` on a disposed provider. |
| `try` / `on Object catch` + `reportNonFatal` | `:242-244` | A failed save is reported and returns `false`. The screen can tell the user. |

Rules from `AGENTS.md`: use `@riverpod` code generation only. Run
`fvm dart run build_runner build -d` after changing a provider. Never edit `*.g.dart`.

### 3.2 Logging and errors

`AppLogger` (`lib/core/logging/app_logger.dart:18`) is the only logging API. Its methods are
`v`, `d`, `i`, `w`, `e`, `f`. Each takes a message, a `tag`, an optional `error`, `stackTrace` and
`targets`.

| Method | Use it for | Goes to Firebase? |
|--------|-----------|-------------------|
| `AppLogger.d` | Values that help a developer | No |
| `AppLogger.i` | Important app events | Yes (breadcrumb) |
| `AppLogger.w` | A problem the app recovers from | Yes |
| `AppLogger.e` | A handled failure (use `reportNonFatal` in a `catch`) | Yes |
| `AppLogger.f` | The app cannot continue | Yes |

Rules:

1. The tag is always a `LogTags` constant (`lib/core/logging/log_tags.dart`). Never a string.
2. In a `catch` that recovers, call `reportNonFatal(error, stack, reason: ...)`
   (`lib/common/util/error_reporter.dart:14`). It logs at error level with the `nonfatal` tag.
3. Never leave a `catch` empty.
4. `targets` can only remove destinations. It cannot add Firebase to a debug log.

Full detail: `lib/core/logging/logging.md`. Gotchas: `logging.agent.md`.

### 3.3 Other daily rules (from `AGENTS.md`)

- User-facing text: `LocaleKey.<key>.tr()`. Never a hardcoded string.
- Colors: tokens from `lib/common/data/color.dart` / `lib/theme/`. No `Color(0x...)`.
- Sizes: `Dimens.sizeN` / `Dimens.textSizeN`. No raw numbers.
- Prefs: only the feature's `*_local_service.dart` reads or writes `SharedPreferences`.
  Pattern: `GoalsLocalService` (`lib/goals/data/goals_local_service.dart:3`).
- Never `// ignore:` a lint. Fix the code.

---

## 4. Bug types that keep coming back

Source: about 535 fix commits on `development`, read 2026-12-06. Counts are rough (keyword search),
so use them only to rank. Commit hashes are real; run `git show <hash>` to see the fix.

Each type has: what goes wrong, real examples, why it happens here, where the guard lives now, and
how to catch it yourself before review.

### 4.1 Layout breaks: overflow, wrong token, right-to-left (~60–85)

- **What goes wrong:** a screen overflows, gets cut off, uses the wrong color or text style, or breaks
  in right-to-left (RTL) languages such as Arabic.
- **Examples:** `26b11452` "Fix calendar cell overflow and always showing jump to Today";
  `423aafde` "Fixed color token for goal progress bar"; `e853392c` "Fixed issue of countdown timer
  for RTL languages".
- **Why:** the screen was checked only in English at normal text size, and values were typed by hand.
- **Guard:** numbers in the countdown are forced left-to-right at
  `lib/home/widget/banner/countdown_timer.dart:163`.
- **Catch it:** run the screen in Arabic, with large font size, in light and dark mode. Search your
  diff for `Color(0x` and raw numbers.

### 4.2 Two languages mixed up (~55)

- **What goes wrong:** the app language and the content language get swapped, or a value formatted
  for one language is used as a key.
- **Examples:** `0b879393` "Using ui locale for content db, and fixed mismatch on db checking for
  content update"; `3f78f740` "Fix selected qari getting changed upon app language change";
  `14678d1b` "Fix Dua and verse not loading issue while language changed".
- **Why:** Sadiq has **two** language settings: the app (UI) locale and the content locale. Also,
  Indonesian is `id` in Flutter but `in` on the server.
- **Guard:** `contentLanguageCode` at `lib/common/data/extensions.dart:143` maps `id` → `in`.
  `toPlainNumericFormatDate` at `lib/common/data/date.dart:1` makes a date key that ignores language.
- **Catch it:** change the app language and the content language separately. Check that no prefs
  key, database file name or date key depends on `Locale`.

### 4.3 Work lost or broken in a merge (~54)

- **What goes wrong:** a merge silently drops someone's change, or brings in code that breaks the
  target branch's lint rules.
- **Examples:** `2b0cf602` "Restore Goals widget docs and lint fixes lost in merge"; `379065b4` "Fix
  lint violations in code merged from development"; `396d4973` "Fixed merge issues".
- **Why:** long-lived branches drift apart, and conflicts are fixed by hand.
- **Guard:** the pre-commit hook runs analyze on staged files (`lefthook.yml:13`).
- **Catch it:** after every merge, run `git diff <your-branch-before-merge>..HEAD -- <your files>`.
  Then run format and analyze. The `sync-branch` skill helps.

### 4.4 Downloaded content missing: endless loading (~50)

- **What goes wrong:** a content database is missing, broken or still downloading. The screen spins
  forever or crashes.
- **Examples:** `f6a81d1b` "Fix Quran reading views stuck loading when word-by-word is unavailable";
  `8c000d1f` "Fix language change kept loading"; `b9cc9f0d` "Update word db version to fix loading
  issue".
- **Why:** the loading path had no way out when a file was absent. `on Exception` did not catch the
  `FlutterError` thrown for a missing database, because `FlutterError` is not an `Exception`.
- **Guard:** `on Object` at `lib/quran/data/word_repository.dart:25`, and `isWordByWordUnavailable`
  at `lib/quran/domain/quran_provider.dart:262`.
- **Catch it:** try the screen with airplane mode on, with the database file deleted, and in a
  language that has no word-by-word data. The loader must finish every time.

### 4.5 Prayer time edge cases: day change, weekday, time zone (~46)

- **What goes wrong:** a value is worked out for "now" instead of for the moment it is shown or
  fires. Some calculation settings are not checked.
- **Examples:** `2a842771` "Fixed issue for showing Jumuah notification on Saturday"; `1e5790aa` "Fix
  iOS widgets showing Jumu'ah on Saturday"; `868918d0` "Fixed crash in prayer time calculation due to
  missing ishaAngle".
- **Why:** the Friday check used today's Dhuhr instead of the next scheduled Dhuhr.
- **Guard:** `nextInstanceOfTime` at `lib/notification/domain/notification_helper.dart:775-779`;
  the Isha angle check at `lib/salat_times/data/prayer_local_service.dart:69-74`.
- **Catch it:** set the phone clock to Friday 23:59 and to Saturday 00:01. Try a far-north city and a
  non-English language.

### 4.6 Home screen widgets out of date, or iOS and Android disagree (~41)

- **What goes wrong:** a widget shows old data after midnight or after a setting change, or on only
  one platform.
- **Examples:** `211aee7c` "fixes app widget not updating at midnight issue"; `55a14513` "Fixed issue
  for calendar date widget not being updated upon hijri date adjustment"; `5f0a0398` "Fixed widget
  update schedule time when scheduling for next day".
- **Why:** widgets read their own copy of the data. Every new input (for example the Hijri date
  adjustment) must also reach the code that writes that copy. The iOS widget repeats some Dart rules
  in Swift by hand.
- **Guard:** `lib/app_widget/data/app_widget_helper.dart:136` (passes the Hijri adjustment). Rule:
  "`updateWidgets()` must redraw every provider", `lib/app_widget/widgets.agent.md:170`.
- **Catch it:** if your data shows in a widget, search for every writer of it. Check the widget on
  both platforms, across midnight.

### 4.7 Crash because outside data was incomplete (~36)

- **What goes wrong:** `firstWhere`, `!` or a nullable field crashes when the server, the phone's
  operating system or a notification leaves something out.
- **Examples:** `4eb269a9` "Fixed crash due to missing component in boot-data"; `038da5ae` "Fixed
  crash in iOS due to notification payload being null"; `cd0e9ef5` "Fixed crash for missing plugin of
  isRequestPinAppWidgetSupported for below android P".
- **Why:** the code trusted that outside data is always complete.
- **Guard:** `firstWhereOrNull` at `lib/content/domain/content_provider.dart:40`; null-safe `toJson`
  at `lib/notification/data/notification_payload.dart:51`.
- **Catch it:** for each lookup, `!` or platform call, ask: "What if this is missing, null, or the
  phone is older?"

### 4.8 Screen does not refresh after a save or delete (~28)

- **What goes wrong:** a list or setting stays old after an add, delete or switch.
- **Examples:** `372ccee2` "Fix dua bookmark reload after delete issue."; `3483d8b2` "Fixed issue of
  suggested missions reloading on save"; `f2743e85` "Fixed issue for calendar dates view not being
  updated immediately after switching".
- **Why:** the widget copied provider data into its own local variable, then had to keep that copy in
  sync by hand with `ref.listenManual`.
- **Guard / example:** `lib/bookmark/widget/dua_bookmark_list_widget.dart:86`.
- **Catch it:** do each write (add, delete, toggle), then check every screen that shows that data.
  Prefer `ref.watch` over copying provider data into local state.

### 4.9 Smaller groups worth knowing

- **Release-only build failures** (R8, ProGuard, code shrinking) (~31): `5795b324` "Fixed crash on
  release build due to firebase native SO being obfuscated". Test a release build when you touch
  native code or plugins.
- **Existing users on upgrade** (~16): a new "first run" flag needs an upgrade step for people who
  already have the app. `4788cb4b` "Fixed issue of showing onboarding for updating users" was an
  off-by-one build number. Steps live in `lib/main.dart` (search `fromBuildNumber`).
- **Notifications:** permission, sound and payload (~24).
- **Audio:** keeps playing, or the reciter changes (~27).
- **Tests failing because of time zone:** `fd9ef8fa` "Fixed issue for widget tests being failed due
  to UTC time offset mismatch".
- **Docs that don't match the code:** `1e133fb4` "Fix doc statements that don't match the code".

---

## 5. Before you open an MR

Run this top to bottom. Most review comments come from steps 4–6.

**Before you code**

1. [ ] Read `lib/<feature>/<feature>.md` and the gotchas in `<feature>.agent.md`.
2. [ ] If you will change a drift schema or add a package, ask first (`AGENTS.md`, "Ask first").

**Scope**

3. [ ] `git diff --stat`: only files for this task. Other problems you saw go in the MR notes, not
   the diff.

**Code rules** (search your diff)

4. [ ] Text uses `LocaleKey.<key>.tr()`. Colors use tokens. Sizes use `Dimens`. No `Color(0x`.
5. [ ] Every `catch` that recovers calls `reportNonFatal`. No empty `catch`. Logs use `AppLogger`
   with a `LogTags` constant. No `// ignore:`.
6. [ ] Async code: needed values are read **before** `await`. There is a `ref.mounted` (notifier) or
   `mounted` (widget) check **after** `await`, before you touch `state` or `context`.

**Checks for the bug types in section 4** (only the ones your change touches)

7. [ ] UI change → Arabic, large font, dark mode (4.1).
8. [ ] Language-related → change app language and content language separately (4.2).
9. [ ] Merged a branch → diff your own files against your pre-merge commit (4.3).
10. [ ] Uses downloaded content → airplane mode and missing file; the loader must finish (4.4).
11. [ ] Time or prayer logic → Friday 23:59, Saturday 00:01, a far-north city (4.5).
12. [ ] Data shown in a home screen widget → both platforms, across midnight (4.6).
13. [ ] Server, OS or payload data → what if it is missing or null? (4.7).
14. [ ] A write → every screen showing that data updates without a restart (4.8).
15. [ ] New first-run flag → upgrade step for existing users in `lib/main.dart` (4.9).

**Done when** (from `AGENTS.md`)

16. [ ] `fvm dart run build_runner build -d` if you changed a provider or table.
17. [ ] `fvm dart format <files>` is clean.
18. [ ] `fvm flutter analyze` exits 0.
19. [ ] Mapped tests pass (see "Test map" in `test/TESTING.md`).
20. [ ] The feature doc is updated in the same MR, if behaviour changed (`feature-docs` skill).
21. [ ] Read your own diff top to bottom as if you were the reviewer.

---

## 6. What to read next

No Riverpod 3 book exists yet (checked 2026-12). The official docs are the book.

### Step 1: your daily stack (free)

| Resource | Why |
|----------|-----|
| [Riverpod 3.0: what's new](https://riverpod.dev/docs/whats_new), [3.0 migration](https://riverpod.dev/docs/3.0_migration), "Testing your providers" | Every provider in the app. Teaches `ProviderContainer.test`. |
| [drift migrations](https://drift.simonbinder.eu/migrations/), [migration tests](https://drift.simonbinder.eu/migrations/tests/) | Read before your next schema change. `SchemaVerifier` is how to test migrations. |
| [Flutter app architecture](https://docs.flutter.dev/app-architecture), [offline-first](https://docs.flutter.dev/app-architecture/design-patterns/offline-first) | The UI → provider → repository → data layers. Offline-first matches `lib/sync/`. |
| [Flutter testing docs](https://docs.flutter.dev/cookbook/testing), Patrol docs | Read next to `test/TESTING.md`. The repo's file wins. |

Optional paid book: *Flutter Design Patterns and Best Practices* (Packt, 2024). Good on architecture
and testing. Written before Riverpod 3, so skip its Riverpod code.

Code With Andrea courses: good architecture ideas, but may use Riverpod 2.x. Check the API against
the 3.0 docs.

### Step 2: fewer bugs in review

| Book | Why |
|------|-----|
| *Unit Testing Principles, Practices, and Patterns*, Khorikov (2020) | Which tests are worth writing. When to use the real thing instead of a mock. |
| *Looks Good to Me*, Braganza (Manning, 2024) | Code review from both sides. Use it to grow section 5 of this file. |
| *Tidy First?*, Kent Beck (2023, 122 pages) | Keep cleanup apart from behaviour changes. Same idea as "make only the requested change". |
| *Refactoring*, 2nd ed., Fowler (2018) | Small safe steps. The logger migration (one feature per commit) works this way. |
| *Working Effectively with Legacy Code*, Feathers (2004) | Old code without tests, e.g. the old prefs calls in Dua and Quran. Java examples; the ideas carry over. |

### Step 3: design and the bigger picture

| Resource | Why |
|----------|-----|
| *A Philosophy of Software Design*, 2nd ed., Ousterhout (2021) | "Deep module" = a small interface with a lot of work hidden behind it. `AppLogger` is one. The `codebase-design` skill uses this vocabulary. |
| [Software Engineering at Google](https://abseil.io/resources/swe-book/html/toc.html) (free) | Read the code review and testing chapters. |
| *Observability Engineering*, 2nd ed. (O'Reilly, 2026) | How to think about logs and crash reports. |
| *Designing Data-Intensive Applications*, 2nd ed. (2026) | Sync and consistency. Heavy. Read after drift feels easy. |
| [Use The Index, Luke](https://use-the-index-luke.com/) (free) | SQL indexes. drift runs on SQLite. |

### Reading order

1. Riverpod 3 docs, while you code.
2. drift migration docs, before your next schema change.
3. Khorikov.
4. *Looks Good to Me*. Add what you learn to section 5.
5. Ousterhout.
6. The rest, when you need them.

When a reviewer flags a bug, find the chapter that covers that kind of bug and read it that week.
