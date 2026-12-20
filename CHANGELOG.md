# CHANGELOG

## Unreleased - [0.2.0]

### Breaking changes

- Drop support for Python v3.8 and v3.9.
- Bump MSRV to v1.81.
- `save`, `save_as_pofile` and `save_as_mofile` take any path and return I/O errors instead of panicking or ignoring them. The Python bindings accept path-like objects and raise `OSError`.

### Enhancements

- Add support for Python v3.14 and v3.15.
- Update dependencies.
- Add description, license, keywords and URLs to the Python package metadata.

### Bug fixes

- Comment lines longer than the wrap width were written without their `#.` or `#` prefix, producing invalid PO files.
- Trailing whitespace of `msgstr`, newlines included, was removed when saving PO files.
- `pofile` ignored the content passed as bytes and returned an empty file.
- `mofile` panicked when the path did not exist instead of returning an error.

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

[0.2.0]: https://github.com/mondeja/rspolib/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/mondeja/rspolib/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/mondeja/rspolib/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/mondeja/rspolib/compare/v0.0.5...v0.1.0
[0.0.5]: https://github.com/mondeja/rspolib/compare/v0.0.1...v0.0.5
