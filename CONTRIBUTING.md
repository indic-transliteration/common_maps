# Contributing

Thank you for your interest in contributing to **common_maps**!

This repository holds the shared TOML transliteration scheme tables used by
[indic_transliteration_py](https://github.com/indic-transliteration/indic_transliteration_py),
[sanscript.js](https://github.com/indic-transliteration/sanscript.js), and the
Dart and Scala ports. Changes here affect all of them.

## Before making a change

- For a substantial change or a new scheme, open an issue first so the approach can be discussed.
- Keep each pull request focused on one change.
- When behaviour changes, add or update a test case. Shared end-to-end cases live in
  [common_tests](https://github.com/indic-transliteration/common_tests) (`transliterationTests.json`);
  the Python suite consumes them via its `tests/data` submodule.

## Development workflow

1. Fork this repository on GitHub.
2. Clone your fork and enter the project directory:

   ```bash
   git clone https://github.com/<your-github-username>/common_maps.git
   cd common_maps
   ```

3. Create a branch for your change:

   ```bash
   git checkout -b describe-your-change
   ```

4. Edit the TOML files under `brahmic/` or `roman/` as needed.
5. Regenerate the Dart scheme data so `lib/src/maps/schemes.dart` stays in sync with the TOMLs
   (the generator sorts scheme files, so output is deterministic):

   ```bash
   python tool/generate_maps.py
   ```

6. Check the diff to confirm only your intended scheme lines changed, then commit and
   push the branch to your fork:

   ```bash
   git add .
   git commit -m "Describe your change"
   git push -u origin describe-your-change
   ```

7. Open a pull request from your branch to the upstream `master` branch. In the pull
   request description, explain the problem addressed and summarise the change.

## Publishing

- **npm** (`@indic-transliteration/common_maps`): bump `version` in `package.json`.
  The `Check and Release` workflow publishes automatically via npm Trusted Publishing
  (OIDC) on push to `master` when the version has changed.
- **pub.dev** (`indic_transliteration_maps`, Dart): bump `version` in `pubspec.yaml`
  and publish with `dart pub publish`. See `PUBLISHING.md` for details.

## Questions and discussion

For questions or to discuss a proposed change, use the project's
[GitHub repository](https://github.com/indic-transliteration/common_maps).
