# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.2] - 2026-12-31

### Changed

- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.27.4). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038.

## [2.1.1] - 2026-11-14

### Security

- **Rebuilt with Go 1.27.4, which `go.mod` now requires** (it was `go 1.25.0`).
  Nothing the tool does changed. v2.1.0 was built with Go 1.26.4, and 24
  standard-library advisories have been fixed since. `govulncheck -mode binary`
  finds none of the affected functions in the published binary — the tool links
  neither `net/http` nor `crypto/tls` — so this brings the build onto a current
  toolchain rather than closing a known exposure.

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.
- `make check` passes again. Lint findings stopped it before the tests ran;
  they are cleared by making ignored errors explicit, with no change in what
  the tool does.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [2.1.0] - 2026-07-12

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source.

### Changed

- **Linux release archives are now `.tar.gz`** (darwin/windows remain `.zip`),
  per `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard. Archives
  still bundle `LICENSE` + `README.md` alongside the canonical binary.
- **darwin code-signature identifier** is now the canonical `lookup`
  (was `lookup-darwin-arm64`), set via `codesign -i` so it stays stable
  after the archived binary is renamed to its canonical name.

No change to the binary's behaviour — a packaging / build-config release.

## [2.0.1] - 2026-05-23

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  `lookup-v2.0.1-darwin-{amd64,arm64}.zip` carry full Apple Developer
  ID Application signatures and notarization tickets from Apple. End
  users on macOS no longer need to bypass Gatekeeper with right-click
  → Open or `xattr -d com.apple.quarantine` on first launch; local
  users who place `lookup` under Dropbox-synced (or any other
  FileProvider-managed) paths are no longer killed by macOS's
  ad-hoc + provenance distrust policy. Pipeline:
  `scripts/codesign-darwin.sh` + `scripts/notarize-darwin.sh`,
  driven by `make package`. Adopts the org-wide convention in
  `nlink-jp/.github` CONVENTIONS.md §Code Signing.

No behaviour change to the binary itself — feature-wise this is
identical to v2.0.0.

## [2.0.0] - 2026-04-14

### Changed

- **Full reimplementation** — rewritten from scratch for testability and maintainability
- Split monolithic main.go (636 lines) into 8 focused modules: config, match, source,
  dns, process, generate, path, main
- All core logic accepts io.Reader/io.Writer — fully unit-testable
- DNS resolver abstracted behind interface for mock testing
- Test coverage: 2.4% → 77% (52 tests, up from 9)
- Architecture documentation added (docs/en/, docs/ja/)
- Added README.ja.md, AGENTS.md, CLAUDE.md

### Migration notes

- CLI interface is **fully backward-compatible** — no flag changes
- Config file format unchanged
- Mapping rule syntax unchanged
- All 4 matching methods (exact, wildcard, regex, cidr) behave identically
- JSON Array and JSONL auto-detection preserved

## [1.4.3] - 2026-04-14

### Fixed
- Renamed remaining `lookup-go` references in help text, version output, and
  test code to `lookup`

## [1.4.2] - 2026-03-28

### Changed
- Unified Makefile: replaced macOS universal binary with separate `darwin/amd64` and `darwin/arm64` targets; standardized targets (`build`, `build-all`, `test`, `lint`, `check`, `package`, `clean`, `help`) and output layout (`dist/` flat directory, `.zip` archives).

## [1.4.1] - 2026-03-28

### Internal

- Updated Go module path to `github.com/nlink-jp/lookup` and renamed binary from `lookup-go` to `lookup` following repository transfer and rename to nlink-jp organization.

## [1.4.0] - 2025-09-18

### Changed
- **BREAKING CHANGE**: The logic for the `-m` mapping flag has been redesigned to be more intuitive and explicit.
  - The format is now `"<config_ref_field> as <input_field>"`.
  - `<config_ref_field>` refers to the `input_field` of a matcher in your `config.json`.
  - `<input_field>` refers to the field in the incoming JSON data from which to get the lookup value.
  - This separates the reference to the lookup rule from the key of the data being processed, preventing ambiguity.

## [1.3.0] - 2025-09-10

### Added

-   `~` (tilde) in the `data_source` path of the configuration file is now expanded to the user's home directory.

## [1.2.0] - 2025-09-10

### Changed

-   **Improved Help Message**: The command-line help (`--help`) has been significantly enhanced to be more user-friendly. It now includes a detailed description, usage patterns, subcommand explanations, and practical examples to make the tool easier to understand and use.

## [1.1.0] - 2025-09-10

### Added

-   **`generate-config` Subcommand**: A new helper command to automatically generate a configuration file template from a given data source (`.csv`, `.json`, or `.jsonl`). This simplifies the initial setup process.
    -   It intelligently scans the entire data file to find all possible lookup keys.
    -   It automatically populates the `input_field` and `lookup_field` in the generated template.

## [1.0.0] - 2025-08-26

This is the initial public release of `lookup-go`.

### Added

-   **Core Lookup Functionality**: Enrich JSON/JSONL data from stdin by looking up values in external CSV or JSON data sources.
-   **Advanced Matching Methods**: 
    -   `exact`: Case-sensitive or insensitive exact string matching.
    -   `wildcard`: Glob-style wildcard matching.
    -   `regex`: Regular expression matching.
    -   `cidr`: IP address against CIDR block matching.
-   **DNS Lookup Mode**: Perform forward (A) or reverse (PTR) DNS lookups as a native feature, with support for custom DNS servers.
-   **Flexible I/O**: Automatically handles both JSON Array and JSON Lines (JSONL) input formats.
-   **Robust Build System**: A comprehensive `Makefile` for testing, building, cross-compiling, and packaging releases.
-   **Automated Testing**: A full black-box test suite (`make test`) to ensure reliability.
-   **MIT License**: The project is licensed under the MIT License.
-   **Initial Documentation**: A `README.md` file with detailed usage instructions and examples.