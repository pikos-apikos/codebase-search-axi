# Changelog

## 0.1.1 — AXI catalog admission & .NET exclusion updates

- Addressed all five `kunchenguid/axi#246` admission gaps: live content-first bare orientation (`root`, `file_count`, `top_file_types`), consistent exit code `2` with valid command flags in both TOON and JSON modes, minimal default `search` fields (`path`, `line`, `column`, `text`), contextual next-step `help` hints on bounded output, and ambient `HOME` default for `setup hooks <install|status|uninstall>` (with optional `--home PATH` override).
- Added `.NET` build artifact exclusions (`obj/`, `bin/Debug/`, `bin/Release/`) to default optional globs (`--full` still includes them).

## 0.1.0 — published GitHub pre-release

Released from main `3dc5b60ff3adf58086ecdb6f1fd45d1c919fe102` as GitHub pre-release `v0.1.0` on 2026-10-09.

- One TypeScript/Node package uses locked axi-sdk-js 0.1.13 and invokes ripgrep directly; the prototype's Python execution path is removed.
- Files, search, context, and count preserve native matching and ignore behavior; metrics reports bounded observations.
- Default TOON, explicit JSON, field projection, orientation, version/help discovery, and structured nonzero errors.
- Mandatory path exclusions apply in every mode; explicit trusted TOML controls optional exclusions and bounds.
- Separate display/scan bounds, truthful completeness, context deduplication, native multiline counts, and base64 fidelity for non-UTF8 values.
- PR #21 repairs CLI/policy glob precedence, malformed TOML acceptance, bounded non-UTF8 path handling, and content reads before scan-byte checks.
- Packable compiled CLI, portable skill, opt-in SDK hook checks using explicit isolated homes, and dependency notices.

Compatibility: `--all` is removed; `--full` retains mandatory denies and conflicts with explicit bounds. JSON is explicit. Linux is verified; non-UTF8 argument recovery depends on Linux /proc. MIT is selected and initial-material distribution rights are owner-confirmed. Curated evaluation evidence is included under `docs/evaluation/2026-10-09/`; raw transcripts remain excluded. AXI catalog admission and npm publication remain deferred. No quantitative performance improvement is claimed.
