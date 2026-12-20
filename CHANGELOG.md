# CHANGELOG

## Unreleased

### Bug fixes

- Comment lines longer than the wrap width were written without their `#.` or `#` prefix, producing invalid PO files.

## 2026-01-08 - [0.1.2]

### Bug fixes

- Incomplete entries (msgctxt/msgid without msgstr) could trigger a panic when a new entry begins.
- Previous-translation continuation lines (#| "...") could be accepted without a preceding #| msgid/msgctxt/msgid_plural context.

## 2025-01-20 - [0.1.1]

- Add MSRV.
- Relax dependencies.
- Add support for Python v3.13.

## 2024-01-18 - [0.1.0]

First beta release.

## 2023-03-04 -> 2023-03-10 - [0.0.5]

Alpha releases.

[0.1.2]: https://github.com/mondeja/rspolib/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/mondeja/rspolib/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/mondeja/rspolib/compare/v0.0.5...v0.1.0
[0.0.5]: https://github.com/mondeja/rspolib/compare/v0.0.1...v0.0.5
