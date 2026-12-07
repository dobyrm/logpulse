# AGENTS.md

## Project Goal

`logpulse` is a fast Rust CLI for filtering system logs, analyzing time ranges,
and correlating Syslog errors with nearby Git commits.

Target characteristics:
- process large files through `memmap2`;
- read and split lines in parallel through `rayon`;
- keep hot paths allocation-light;
- provide deterministic and readable text/ANSI output.

## Code Structure

- `src/main.rs` — Clap argument parsing, CLI entry points, and module orchestration.
- `src/models.rs` — domain types: `SystemLog`, `GitCommit`, `LogEntry`, and `LogLevel`.
- `src/parser.rs` — conversion of log lines into typed models.
- `src/filter.rs` — byte-level pattern search without per-line string allocation.
- `src/forensics.rs` — event sorting and commit lookup within a time window.
- `src/ui.rs` — formatting of log lines, summaries, and reports.
- `tools/*.py` — generation of test data of approximately 10 MB.
- `inputs/example_*.log` — small files for examples and checks.
- `inputs/*.log` — generated large data; ignored by Git except for example files.

Preserve the existing module responsibilities:
- do not add business logic to `main.rs`;
- do not mix parsing with output;
- do not duplicate log structures across modules.

## Development Commands

Run commands from the repository root:

```bash
cargo test
cargo fmt
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo run -- --help
```

Typical CLI checks:

```bash
cargo run --release -- --sys-file inputs/example_syslog.log
cargo run --release -- --sys-file inputs/example_syslog.log --filter ERROR
cargo run --release -- --sys-file inputs/example_syslog.log \
  --since "2026-11-13 11:00:00" \
  --until "2026-11-13 12:00:00"
cargo run --release -- \
  --sys-file inputs/example_syslog.log \
  --git-file inputs/example_git_commit.log \
  --window-minutes 15
```

For a quick validation, run `cargo test`, `cargo fmt --check`, and Clippy.
For a behavioral change, also run the complete command set above.

## Rust Standards

- Use edition `2024`.
- Keep dependency changes minimal and explicitly justified.
- Use idiomatic Rust and standard types unless they worsen latency or memory use.
- Handle errors explicitly instead of silently converting failures into success.
- Do not use `unwrap()` in production paths unless a clear invariant makes it safe.
- Do not change public types or CLI flag names without a requirement and a README update.
- Do not remove or modify unrelated local changes.
- Preserve thread safety for parallel output and shared state.

## Performance Practices

- Keep counters in Rayon parallel scans atomic or otherwise lock-free.
- Avoid collecting complete strings or copies of each journal line without need.
- In `filter.rs`, perform byte-level matching with `&[u8]` and do not convert the line
  to `String`.
- When changing the parser, account for UTF-8 and never index a byte slice that may
  split a Unicode character boundary.
- Memory-map only open files that will remain unchanged during scanning.
- Do not regenerate large `inputs/*.log` files in normal tests.
- Use the small example files or unit tests for normal validation.
- Measure release-build impact before replacing simple structures with more complex
  allocation optimization.

## Parsing and Models

- Syslog uses an RFC 3164-like timestamp: `%b %e %H:%M:%S`.
- Git entries use hashes, author, email, Unix timestamp, and commit message separated
  by spaces and tabs.
- Add support for a new format through a dedicated parser function and unit tests.
- Unparsed lines must not silently alter the matched count when time filters are active.
  Preserve the existing behavior or cover a behavior change explicitly with tests.
- When changing `LogEntry`, update all matching branches in `parser.rs`,
  `forensics.rs`, and `ui.rs`.
- Do not rely on the local time for date parsing. Verify timezone and `NaiveDateTime`
  behavior with tests.

## Tests

- Add `#[cfg(test)] mod tests` beside the module being changed.
- Cover happy paths, empty input, malformed input, timestamp boundaries, and
  case sensitivity where filtering is relevant.
- Name tests after behavior, for example `test_correlate_incidents_found`.
- Test visible behavior and edge cases rather than implementation constants.
- Verify ANSI formatting, line order, and empty reports for UI changes.
- Keep parallel output thread-safe.
- Do not commit generated large journal files.

## CLI Compatibility

- Describe CLI arguments through Clap derive macros in `main.rs`.
- Add a README example for a new user-facing option or output format change.
- The double dash (`--`) separates Cargo arguments from the executable arguments.
- Time flags use `%Y-%m-%d %H:%M:%S`.
- Do not change exit codes or established output text without a requirement and test.

## Python Utilities

- Run scripts in `tools/` from the repository root.
- Keep their generated format compatible with the Rust parser.
- Do not change these scripts only to make a failing test pass.
- Update example files or README explanations after format changes.
