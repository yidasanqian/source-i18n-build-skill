---
name: source-i18n-build
description: Source-level localization workflow for open-source applications. Use when Codex needs to analyze, create, maintain, or upgrade an i18n build pipeline that extracts UI strings from upstream source code, manages catalog/manifest files, validates translations, applies translations back to source or resource files, rebuilds localized binaries, or evaluates whether a project should use source replacement versus its native i18n framework.
---

# Source I18n Build

## Core Principle

Treat source-level i18n as a reproducible build pipeline, not a one-off search-and-replace. Prefer the project's native i18n framework when it already exists and is practical; use source rewriting only when the upstream project has no usable localization surface or the goal is a localized fork/build.

## Workflow

1. Identify the upstream project type, license, build system, and existing localization support.
2. Lock the upstream baseline with tag, commit SHA, repository URL, platform targets, and build prerequisites.
3. Verify the unmodified upstream source builds before adding localization changes.
4. Design extraction rules around real UI construction patterns, not all string literals.
5. Generate a catalog and manifest containing source text, status, file path, AST/call context, location, and nearby context or hashes.
6. Review extracted strings into `accepted`, `ignored`, and `needs_review`; never auto-translate protocol keys, telemetry names, CSS classes, paths, logs, or test fixtures.
7. Generate or update translations and validate missing/extra keys, placeholders, protected tokens, markup, shortcuts, and format strings.
8. Apply translations using the safest project-specific target: native resource files first, source rewriting second.
9. Rebuild localized artifacts and run smoke tests against high-signal UI areas.
10. Record release metadata, checksums, source commit, translation status, known limitations, and update behavior.

## Decision Rules

- If the project has native i18n resources, extend those resources unless the user explicitly wants a source-rewrite fork.
- If strings are dynamic, runtime-provided, plugin-provided, or server-provided, document the boundary instead of pretending extraction covers them.
- If locating strings by line number, also store source text and context. Line number alone is stale after upstream changes.
- If modifying app identity, updater, telemetry text, signing, or bundle metadata, add patch contract checks that fail when upstream target snippets move.
- If distributing binaries, check license, trademark, icon/name usage, update endpoints, telemetry disclosure, and code-signing expectations before release.

## Extraction Design

Start from the UI framework and rendering idioms:

- Rust/Tauri/native apps: parse source with AST tools where possible, then add narrow regex line patterns only for known constructs.
- Web apps: inspect component libraries and translation hooks before scanning literals.
- Qt/Android/Flutter/Electron apps: prefer existing `.ts`, `strings.xml`, ARB, JSON, PO, or similar resource formats.
- CLI/TUI apps: separate user-facing text from logs, errors intended for machines, flags, and protocol output.

Keep extraction output reviewable. A useful manifest entry includes source text, status, occurrences, file path, line, call/context kind, and enough source context to explain why the string is UI.

## Upgrade Flow

When upstream changes:

1. Update the pinned tag and commit SHA.
2. Re-fetch or reset clean upstream source.
3. Build upstream before localization.
4. Re-run extraction on the clean source.
5. Diff catalog and manifest counts, statuses, and occurrences.
6. Review new `needs_review` strings and stale accepted strings.
7. Update extraction rules for new UI idioms or moved code.
8. Generate missing translation batches only after review.
9. Merge translations and validate all locales.
10. Apply translations, run patch contract tests, rebuild, and smoke test.

Read `references/checklists.md` when performing a real upgrade, assessing another project, or preparing a release.

## Verification

Do not call the pipeline complete until the current project has evidence for:

- Unmodified upstream build succeeds or the upstream build failure is documented.
- Extraction produced expected catalog/manifest changes and suspicious deltas were reviewed.
- Translation validation passes for target locales.
- Apply step reports no stale locations or missing translations.
- Localized build starts and key UI surfaces render translated text.
- Release artifacts include source revision, localized revision, checksums, and known limitations.
