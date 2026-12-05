# Architecture Overview

[architecture.md](https://architecture.md/) template for rapid codebase comprehension. Update as the codebase evolves.

## 1. Project Structure

```
pandoo/
├── lib/                    # Main application source code
│   ├── main.dart           # App entry point, service init, splash screen
│   ├── core/               # Cross-cutting infrastructure
│   │   └── theme/          # Theme engine
│   │       ├── app_theme.dart     # Light/dark ThemeData (Material 3, bamboo green)
│   │       └── app_spacing.dart   # Spacing/gap/radius token constants
│   ├── dialog/             # Modal dialogs
│   │   ├── clean_dialog.dart        # "Clean completed items" confirmation
│   │   ├── delete_list_dialog.dart  # "Delete list" confirmation
│   │   ├── list_name_dialog.dart    # New list / rename list with validation
│   │   └── settings.dart            # Settings AlertDialog (theme, language, FAB anim)
│   ├── l10n/               # Localization (75 ARB files, generated AppLocalizations)
│   ├── models/             # Data models
│   │   ├── list_model.dart           # ListModel + TodoItem Hive objects
│   │   ├── list_model.g.dart         # Committed Hive TypeAdapters for ListModel/TodoItem
│   │   ├── settings_model.dart       # Settings Hive object
│   │   ├── settings_model.g.dart     # Committed Hive TypeAdapter for Settings
│   │   ├── locale_adapter.dart       # Hive TypeAdapter<Locale>
│   │   └── theme_mode_adapter.dart   # Hive TypeAdapter<ThemeMode>
│   ├── screens/            # Full-screen pages
│   │   ├── home_screen.dart  # Main list view, settings trigger, FAB animation
│   │   └── detail.dart       # Todo item list, search, AddInputBar
│   ├── services/            # Singleton service layer
│   │   ├── storage_service.dart   # CRUD for Hive lists box (async-locked mutations)
│   │   └── settings_service.dart  # Settings box CRUD (queued mutations)
│   └── widgets/             # Reusable UI components
│       ├── lists/
│       │   ├── show_lists.dart     # ReorderableListView of ListCards
│       │   └── list_card.dart      # Single list card with pin/delete/popup menu
│       └── shared/
│           ├── add_input_bar.dart  # Generic text input + submit button row
│           └── app_snackbar.dart   # Floating error snackbar helper
├── test/                   # Unit, widget, and golden tests (17 *_test.dart files + 4 helpers)
│   ├── helpers/
│   │   ├── test_helpers.dart     # Hive init for testing
│   │   └── widget_wrapper.dart   # MaterialApp wrapper for l10n in widget tests
│   ├── dialog/             # Per-dialog tests (cleanup, delete_list, new_list, settings)
│   ├── models/             # Model + adapter tests (4 test files)
│   ├── screens/            # Screen-level widget tests (detail_screen_test.dart)
│   ├── services/           # Service CRUD tests (settings, storage)
│   ├── widgets/            # Per-widget tests (4 test files) + helpers/mock_box.dart
│   ├── golden/             # Store screenshot golden baselines (5 device folders)
│   ├── main_test.dart      # Root app & startup tests
│   ├── pandoo_golden_test.dart # Store screenshot goldens (5 devices x light/dark)
│   └── store_frame.dart    # Store listing screenshot frame widget
├── assets/                 # Static assets
│   ├── fonts/              # Inter font family (4 weights: Regular, Medium, SemiBold, Bold)
│   └── images/             # Icons, launch screen branding, GitHub banner
├── android/                # Android platform files (AGP 8.11.1, Kotlin 2.2.20)
├── ios/                    # iOS platform files (iOS 13.0+)
├── pubspec.yaml            # Project manifest (web/ is gitignored for local dev only)
├── analysis_options.yaml   # Linting rules (very_good_analysis)
├── l10n.yaml               # Localization config
├── README.md               # Project overview
├── CONTRIBUTING.md         # Contribution guidelines
├── ASSETS-LICENSE.md       # Asset copyright notice
└── ARCHITECTURE.md         # This document
```

## 2. High-Level System Diagram

```
[User] <--> [Flutter App (Hive)]
                  |
                  No backend. No sync. No accounts.
                  All data stays on device.
```

Hive (key-value NoSQL) is the sole authoritative store. The app is fully offline-first with no sync, no accounts, and no cloud dependency.

## 3. Core Components

### 3.1. Flutter App

**Name:** Pandoo

**Description:** A local-first, offline todo list app. Features list management with pinning, reordering, search, dark mode, FAB animation, and 75 ARB locales (61 selectable languages in settings). Minimal, fast, and privacy-respecting.

**Technologies:** Flutter, Dart 3.9+, Hive, Material 3, Bundled Inter Font

**Deployment:** Google Play, Apple App Store

### 3.2. Data Layer

**Name:** Hive Storage + Singleton Services

**Description:** Two Hive boxes managed through singleton service classes:
- `StorageService` — `lists` box storing `ListModel` objects (keyed by list name). Mutations are serialized via an internal `_AsyncLock`.
- `SettingsService` — `settings_db` box storing a single `Settings` object under key `app_settings`. Mutations are serialized via a chained `_mutationQueue`.

Both services expose `ValueListenable`/`ValueNotifier` for reactive UI updates via `ValueListenableBuilder`.

**Technologies:** Hive ^2.0.0, Hive Flutter, custom TypeAdapters

**Custom adapters:** `LocaleAdapter` (typeId: 101), `ThemeModeAdapter` (typeId: 100)

**Data schemas:**
- `ListModel` (HiveTypeId: 0) — `name`, `items` (List\<TodoItem\>), `order`, `pinned`
- `TodoItem` (HiveTypeId: 1) — `text`, `isCompleted`, `id` (auto-generated from timestamp)
- `Settings` (HiveTypeId: 2) — `locale`, `theme`, `fabAnimation`

### 3.3. Theme Engine

**Name:** AppTheme

**Description:** Material 3 theme system with bamboo-green primary color palette. Fully customized light and dark themes covering Material components (AppBar, Card, FAB, InputDecoration, Checkbox, Switch, SnackBar, BottomSheet, DropdownMenu, Dialog, PopupMenu, Buttons, Tooltip, Divider). Uses the bundled `Inter` font family (4 weights declared in `pubspec.yaml`) applied via `TextTheme().apply(fontFamily: 'Inter')` with zero network font fetching.

**Technologies:** Material 3, `ThemeData`, bundled `Inter` `TextTheme`

### 3.4. UI / Navigation

**Name:** Navigator.push + Modal Dialogs

**Description:** No named routing library. Entry point [`lib/main.dart`](lib/main.dart) boots into [`HomeScreen`](lib/screens/home_screen.dart), which navigates via `Navigator.push` (`MaterialPageRoute`) to [`DetailScreen`](lib/screens/detail.dart). Settings ([`SettingsDialog`](lib/dialog/settings.dart)) and confirmations open as `AlertDialog` modals via `showDialog`. Simple and sufficient for the app's two-screen structure.

**Technologies:** Flutter Navigator, `showDialog` (`AlertDialog`)

### 3.5. State Management

**Name:** ValueListenableBuilder (no state management library)

**Description:** Widgets subscribe directly to Hive box changes via `StorageService().getBoxNotifier()` and `SettingsService().notifier` using `ValueListenableBuilder`. No Riverpod, no Bloc, no Provider needed for the app's simple data flows.

**Technologies:** Flutter `ValueListenableBuilder`, `ValueNotifier`

## 4. Module Boundary Convention

- **`screens/`** — Full-screen pages ([`home_screen.dart`](lib/screens/home_screen.dart), [`detail.dart`](lib/screens/detail.dart)) composing widgets and managing screen-level state. May access services directly.
- **`widgets/`** — Reusable UI components organized by context (`lists/`, `shared/`). No direct service access — receive data via constructor parameters.
- **`dialog/`** — Modal `AlertDialog` widgets (`clean_dialog.dart`, `delete_list_dialog.dart`, `list_name_dialog.dart`, [`settings.dart`](lib/dialog/settings.dart)). May access services for settings reads/writes.
- **`services/`** — Singleton service layer encapsulating Hive operations. Expose `ValueListenable` for reactive UI.
- **`models/`** — Pure data models with Hive annotations and custom TypeAdapters.
- **`core/`** — Cross-cutting infrastructure (theme, spacing tokens).

**Dependency rule:** `widgets/` never imports from `screens/`. `screens/` may import from `widgets/` and `services/`. `services/` may import from `models/`. `models/` has no app-layer dependencies.

## 5. Data Stores

### 5.1. Primary Database

**Name:** Hive

**Type:** Key-value NoSQL (embedded)

**Purpose:** Authoritative data store for all app data. Offline-first — never bypassed.

**Boxes:**
- `lists` — `ListModel` objects keyed by list name string
- `settings_db` — Single `Settings` object under key `app_settings`

## 6. External Integrations / APIs

None. This is a fully offline, local-first application with no network dependencies. Fonts are bundled as assets (no network font loading). No HTTP client dependencies exist in the project.

## 7. Deployment & Infrastructure

- **CI/CD:** GitHub Actions (`ci.yml`) — gen-l10n, format check, analyze, test with coverage
- **Platforms:** Android, iOS (`web/` is gitignored for local dev only)
- **Code Generation:** Hive `.g.dart` adapters (`list_model.g.dart`, `settings_model.g.dart`) are committed in the repository (no `build_runner` dependency); localization files are generated via `flutter gen-l10n`
- **Distribution:** Google Play, Apple App Store
- **Dependabot:** Weekly pub and GitHub Actions updates

## 8. Security Considerations

- **Data at rest:** Stored locally in Hive boxes via path_provider. No encryption.
- **Network:** No network requests. No telemetry. No analytics.
- **Accessibility:** Semantics widgets throughout, localized screen reader labels.

## 9. Development & Testing

- **Testing:** `flutter_test` for unit and widget tests (17 `*_test.dart` files + 4 test helpers/frames). Golden screenshot tests across 5 device configurations for store listings.
- **Linting:** `very_good_analysis`
- **Localization:** ARB-based (`l10n.yaml`, 75 ARB files, 61 selectable languages in settings)
- **Test injection:** `StorageService.setTestInstance()` and `SettingsService.setTestInstance()` for swapping Hive boxes during tests
- **Mock box:** `test/widgets/helpers/mock_box.dart` — Full `Box<ListModel>` mock supporting error injection

## 10. Future Considerations

- **State management library:** Consider Provider or Riverpod if the widget tree grows beyond simple ValueListenableBuilder patterns
- **Named routing:** Consider `go_router` or declarative routing as pages grow
- **Data export/backup:** Add JSON export or cloud backup
- **List sharing:** Allow sharing lists via text or link
- **Recurring/repeating items:** Template-based recurring todo items

## 11. Project Identification

**Project Name:** Pandoo

**Repository URL:** https://github.com/teamsuperpanda/pandoo

**License:** PolyForm Noncommercial 1.0.0

**Date of Last Update:** 2026-12-05

## 12. Glossary

**Hive:** Lightweight, fast key-value database for Flutter/Dart

**ValueListenableBuilder:** Flutter widget that rebuilds automatically when a `ValueListenable` changes

**Singleton service:** A class with a single instance throughout the app lifecycle, accessed via a factory constructor

**TypeAdapter:** Hive's serialization mechanism for custom types

**Material 3:** The latest Material Design specification with dynamic color and updated components

**Async lock:** Sequential async execution pattern ensuring only one mutation runs at a time
