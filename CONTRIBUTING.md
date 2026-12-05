# Contributing

Contributions are welcome! Please follow these guidelines.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/teamsuperpanda/pandoo.git`
3. Install dependencies: `flutter pub get`
4. Generate localization files (also runs automatically during `flutter pub get` / `flutter run`): `flutter gen-l10n`
   > Hive adapter files (`lib/models/*.g.dart`) are committed directly in the repository; `build_runner` is not used.
5. Verify setup: `dart format --set-exit-if-changed lib/ test/ && flutter analyze && flutter test`

## Code Quality

- Run `flutter analyze` before committing — zero issues required
- Run `flutter test` — all tests must pass
- Follow the existing code style (see `analysis_options.yaml`)

## Pull Request Process

1. Create a feature branch from `main`
2. Make your changes
3. Ensure `flutter analyze` and `flutter test` pass
4. Update tests if adding functionality
5. Submit a PR with a clear description of changes
