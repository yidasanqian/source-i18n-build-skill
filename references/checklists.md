# Source I18n Build Checklists

## Project Assessment

- License permits modified binary distribution.
- Trademark, product name, icon, and updater branding are handled explicitly.
- Upstream source can be pinned by repository, tag, and commit SHA.
- Clean upstream build works on required platforms.
- Existing i18n mechanism has been checked before choosing source rewriting.
- Dynamic text sources are identified: plugins, backend responses, embedded webviews, templates, database content, and remote config.

## Do Not Translate By Default

- Protocol fields, JSON keys, command IDs, action IDs, setting keys, CSS classes, environment variables, file names, paths, URLs, telemetry events, logs, test fixtures, snapshots, license text, and machine-readable CLI output.

## Placeholder And Token Checks

- Rust: `{}`, `{name}`, `{:?}`, precision/format modifiers, escaped `{{` and `}}`.
- JavaScript/TypeScript: `${name}`, ICU syntax, React nodes, HTML tags, markdown links.
- Python: `%s`, `{name}`, f-string-like examples, gettext placeholders.
- Go: `%s`, `%d`, `%v`, numbered placeholders.
- Java/Kotlin/Android: `%1$s`, `%d`, XML escaping.
- General: keyboard shortcuts, product names, code identifiers, markdown fences, XML/HTML entities, newline-sensitive text.

## Upstream Upgrade Review

- Catalog source count changed unexpectedly.
- Occurrence count changed unexpectedly.
- Many `accepted` strings disappeared or moved.
- New UI framework/helper calls appeared.
- Bundle, installer, updater, About dialog, or release channel code changed.
- Build scripts changed platform output paths.
- Signing or notarization behavior changed.
- Smoke-test screenshots show clipped or untranslated critical UI.

## Minimum Smoke Test Surfaces

- App launch and welcome/onboarding.
- Main menu and context menus.
- Command palette or equivalent command picker.
- Settings/preferences.
- Dialogs, confirmations, and error prompts.
- Notifications/toasts/status bar.
- File/project panels or primary navigation.
- Updater/about window if distribution patches are used.

## Release Evidence

- Upstream repository, tag, and commit SHA.
- Localization pipeline revision.
- Target locales and translation status.
- Build platform and architecture list.
- Checksums for artifacts.
- Known untranslated areas.
- Telemetry and updater behavior.
- Code signing/notarization status.
