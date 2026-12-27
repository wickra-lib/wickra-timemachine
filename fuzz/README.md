# Fuzzing Wickra Time Machine

Recordings are written by programs that crash halfway through a line. What a torn line, a
timestamp from the year 292 billion or an empty file does to a seek is tried here, with
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html).

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a timeline spec. |
| `event_fold` | Arbitrary bytes as a recording. |
| `seek` | An arbitrary recording and an arbitrary moment to seek to. |
| `command_json` | Arbitrary bytes as a command. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu event_fold
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu seek
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu command_json
```

A run ends with a finding or with you. Under CI it ends after half a minute:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```
