# AGENTS.md

## Project Goal

`logpulse` is a fast Rust CLI for filtering system logs, analyzing time ranges,
and correlating Syslog errors with nearby Git commits.

Target characteristics:
- handle large files with bounded memory use and low per-line allocation;
- use `memmap2` and `rayon` where they fit the workload and their trade-offs
  have been considered;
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
cargo fmt
cargo fmt --check
cargo test
cargo clippy --all-targets -- -D warnings
cargo run -- --help
```

`cargo fmt` applies formatting; `cargo fmt --check` verifies it without
changing files. Run the latter with the test and lint checks before submitting.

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
- Prefer clear, idiomatic Rust and standard types. Choose more complex or
  specialized approaches only when they address a demonstrated need.
- Represent recoverable failures with `Result` and propagate them with `?` or
  handle them explicitly. Do not silently discard errors or turn invalid input
  into a successful default. For CLI input, report invalid values clearly and
  exit unsuccessfully.
- Use `expect` (or, where appropriate, `unwrap`) only when a nearby, clear
  invariant makes failure a programming error rather than a recoverable one.
  Avoid panics for ordinary input and I/O failures; tests may use `unwrap`.
- Treat CLI arguments, output, and exit status as user-facing interfaces.
  Change them only when required, and update the README and tests accordingly.
- Do not remove or modify unrelated local changes.
- Keep shared state thread-safe. Preserve deterministic output when processing
  in parallel; collect or order results before writing if iteration order is
  unspecified.

## Performance Practices

- Do not require atomics for every counter in Rayon scans. Prefer per-worker
  accumulation with `fold`/`reduce` when practical; use shared atomics only
  when justified by the operation and measurements.
- Avoid collecting complete strings or copies of each journal line without need.
- In `filter.rs`, perform byte-level matching with `&[u8]`; do not allocate a
  `String` per line just to search it.
- When slicing a `str`, use valid UTF-8 character boundaries. Byte slices
  (`&[u8]`) may be indexed at any byte boundary; validate UTF-8 before treating
  input as text. For fixed-format text, validate the expected ASCII prefix or
  use checked string slicing rather than assuming arbitrary input has boundaries
  at particular byte offsets.
- File-backed `memmap2` mappings are `unsafe`: the mapped file must not be
  modified or truncated by this process or another while the mapping is used.
  Keeping a `File` open does not by itself guarantee immutability. Document the
  safety assumptions next to each mapping and use another I/O strategy if they
  cannot be met.
- Do not regenerate large `inputs/*.log` files in normal tests.
- Use the small example files or unit tests for normal validation.
- Measure representative release-build workloads before introducing complex
  optimizations; prefer the simplest implementation that meets measured needs.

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
- Test the changed behavior and its meaningful edge cases, such as empty or
  malformed input, timestamp boundaries, or case sensitivity when relevant.
- Name tests after behavior, for example `test_correlate_incidents_found`.
- Test visible behavior and edge cases rather than implementation constants.
- Verify ANSI formatting, line order, and empty reports for UI changes.
- Verify output ordering when parallel processing can affect visible order.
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
