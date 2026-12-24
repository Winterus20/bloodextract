# Changelog

## 0.1.0 - 2026-12-24

### Added
- Initial standalone release of `bloodextract`, a pure Blood article extractor for Blood 0.0.22: Markdown and plain-text main-content extraction from HTML, boilerplate and chrome pruning, fallback root selection, CSS selector scoping with `selector_found`, optional metadata recovery from `<title>`, `<h1>`, `<meta>` tags and JSON-LD, stopword-based language fallback, and optional `max_chars` truncation.
- Public API `ExtractOptions`, `Extracted` and `extract` in namespace `bloodextract`, built on the published `bloodhtml`, `bloodjson` and `bloodtext` v0.1.0 packages.
- Public test suite (`extract_tests.blood`), a compiled usage example, and GitHub Actions CI running `blood pkg fetch`, `blood check` and `blood test`.

### Notes
- Pure, deterministic and offline: no capabilities, services, I/O or network, and `extract` is infallible.
- Metadata recovery and root selection are readability-style heuristics with documented limits; no readability scoring is performed.
