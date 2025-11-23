<!-- Copilot / AI dev instructions for gestion_contact -->
# Brief

This file tells an AI coding agent how to be productive in the `gestion_contact` Flutter app. Focus on concrete, discoverable patterns, integration points, and small, safe changes.

## Big-picture architecture (short)
- Flutter app (lib/) using `go_router` for navigation. See `lib/main.dart` for routes and the router setup.
- Two persistence mechanisms are present and both are intentionally used in places:
  - `lib/services/accounts_db.dart` — sqlite (sqflite) DB for persisted account records.
  - `lib/models/accounts_manager.dart` — SharedPreferences-backed in-memory list used by some screens.
- UI screens live in `lib/screens/` (e.g. `login_screen.dart`, `signup_screen.dart`, `accounts_page.dart`, `add_edit_account_screen.dart`). Models are in `lib/models/`.

## Key files to reference
- Router and app entry: `lib/main.dart` (initializes DB with `await AccountsDb.database`; contains routes including `/database-view`).
- SQLite layer: `lib/services/accounts_db.dart` (creates `accounts.db` via `getApplicationDocumentsDirectory()`; table `accounts` with integer `id` primary key).
- Lightweight prefs: `lib/models/accounts_manager.dart` (stores accounts JSON in SharedPreferences under key `accounts`).
- Model: `lib/models/account.dart` (Account uses `id` as String — note conversion to/from JSON done with `.toString()`).
- Add/Edit example: `lib/screens/add_edit_account_screen.dart` (creates `id` with DateTime.now().millisecondsSinceEpoch.toString()).

## Important project-specific notes and gotchas
- IDs: Account.id is a String in the model but the SQLite table uses an INTEGER PRIMARY KEY AUTOINCREMENT. When wiring DB code to the model, convert types explicitly (int <-> String) and validate the behavior of `whereArgs` and `insert` return values. Example locations to check:
  - `lib/models/account.dart` (string id),
  - `lib/services/accounts_db.dart` (uses integer ids in SQL queries),
  - `lib/screens/add_edit_account_screen.dart` (generates string id).
- Initialization: `lib/main.dart` calls `WidgetsFlutterBinding.ensureInitialized();` and awaits `AccountsDb.database`. Keep that pattern — removing the await will break DB access on startup.
- Database file location: `AccountsDb` uses `getApplicationDocumentsDirectory()` and `_dbName = 'accounts.db'`. To view or copy the DB, read the path at runtime (the app's logs or `DatabaseViewPage` route which expects a `dbPath` via `state.extra`).
- Packages: `sqflite`, `path_provider`, `shared_preferences`, `go_router`. Tests are minimal (see `test/widget_test.dart`); any agent changes that touch platform plugins should be validated on a real device or the Windows/macOS target.

## How to build, run, and test (Windows, macOS, Linux)
Use Flutter tooling. Example commands (run from `gestion_contact`):

```cmd
flutter pub get
flutter run -d windows    # or -d chrome / -d emulatorId
flutter test
flutter analyze
```

Notes: iOS targets require macOS. The sqlite file is created in the app documents dir for the current platform — open it with a SQLite viewer after locating the path at runtime.

## Conventions for edits
- Small, isolated PRs are preferred. When touching persistence, include a migration or a short note in the PR explaining data impact.
- Prefer minimal, local tests. When adding or changing a data-layer method, add a small unit test or a quick widget test demonstrating the flow.
- Preserve French UI text currently used across screens; the repo mixes English/French comments — keep existing language where appropriate.

## Examples the agent can follow
- To add a new route: update `lib/main.dart`'s GoRouter routes list, create the screen under `lib/screens/`, and ensure navigation uses `context.go('/your-route')`.
- To add a DB field: update table create SQL in `lib/services/accounts_db.dart` (bump `_dbVersion`), add mapping in `getAllAccounts` and `insertAccount`/`updateAccount`, and add a short migration path if needed.

## When to ask the human
- If schema changes require migrating existing users' data or if you need to switch the canonical persistence (SharedPreferences → SQLite), ask for guidance.

---
If anything here is unclear or you'd like the agent to follow a stricter rule-set (naming, tests, or PR size), tell me which parts to expand or change.
