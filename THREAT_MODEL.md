# Threat Model

`wickra-timemachine` replays recorded market events to a point in time and hands back
the state it finds there. This document records what it protects, where the trust
boundary is, and the guarantees the code is held to. It is a living document — update
it when the attack surface changes.

It connects to no exchange, places no orders and holds no keys. The feeds it reads use
the event types of `wickra-exchange-core`; none of that crate's clients is part of it.

## Assets

1. **The reconstructed state.** A snapshot for the same recording and the same moment
   must be the same bytes in every language. A silent difference is the failure that
   matters most.
2. **Availability of the host.** A hostile recording, spec or command must not crash
   the program that embeds the library.
3. **Memory across the C ABI.** No command may make the library read or write memory
   it was not given.

## Trust boundary

```
   recording (JSONL or JSON) · TimelineSpec · command
                     │
        ┌────────────▼────────────┐   ← the boundary: `command_json`,
        │ parse and validate      │      or the files the CLI reads
        └────────────┬────────────┘
                     │  typed events
        ┌────────────▼────────────┐
        │ the re-fold             │      safe Rust
        └─────────────────────────┘
```

Everything above the line is untrusted. The six languages on the C ABI reach it
through `bindings/c`, the only crate that dereferences foreign pointers. The program
that calls the library is trusted, and so is whoever made the recording when it comes
to the truth of what is in it: the library cannot know whether a trade took place.

## Guarantees the code is held to

- **Deterministic state.** Snapshots are built from sorted maps, golden files pin them
  byte for byte across the languages, and a test holds seeking equal to playing.
- **Validated specs.** `book_depth`, `tape_cap` and `snapshot_interval` must be above
  zero, and every indicator must be one the registry knows, with valid parameters.
- **Defensive parsing.** The spec, the commands, the event fold and seeking are fuzzed
  (`spec_parse`, `command_json`, `event_fold`, `seek`); malformed input comes back as
  an error.
- **No unwinding into the caller.** The release profile is `panic = "abort"`: a panic
  would end the process.

## Out of scope

- How large a recording is. It is loaded into memory, so whoever accepts recordings
  from strangers has to bound their size.
- Whether a recording is genuine or complete.
- Vulnerabilities in the exchanges the events came from.
