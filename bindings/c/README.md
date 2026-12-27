<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/release.svg)](https://github.com/wickra-lib/wickra-timemachine/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — C / C++

---

**Scrub the whole crypto market like a video — for C / C++. `cargo build -p wickra-timemachine-c --release` — a prebuilt shared/static library plus a generated `wickra_timemachine.h`, no system dependencies.**

A replay for a native chart or a post-mortem tool: load what was recorded, move to the
second in question, and read the book, the tape and the funding of every symbol.

## Install

```bash
# wickra-timemachine-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-timemachine/releases
```

The archives leave out
[`wickra_timemachine.hpp`](https://github.com/wickra-lib/wickra-timemachine/blob/main/bindings/c/include/wickra_timemachine.hpp);
it is a single file with a class for C++, to be copied from the repository.

### Building from this repository (contributors)

```bash
cargo build -p wickra-timemachine-c --release      # into target/release/
# after a change to the ABI; CI rejects a header that was not regenerated
cbindgen --config cbindgen.toml --crate wickra-timemachine-c --output include/wickra_timemachine.h
```

## Quick start

[`examples/c/seek.c`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/c/seek.c) loads two trades and goes to the moment of the second:

```c
/* A runnable C example: load a small recorded feed and reconstruct the market
 * snapshot at a past timestamp through the wickra-timemachine C ABI. Every
 * language example loads the same feed and prints the same summary. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include "wickra_timemachine.h"

/* Two trades on SYM; records separated by a newline. */
static const char *FEED =
    "{\"ts\":10,\"symbol\":\"SYM\",\"feed\":{\"kind\":\"market\",\"type\":\"trade\",\"symbol\":{\"base\":\"AAA\",\"quote\":\"USDT\"},\"price\":\"100\",\"quantity\":\"1\",\"aggressor\":\"Buy\",\"timestamp\":10}}\n"
    "{\"ts\":20,\"symbol\":\"SYM\",\"feed\":{\"kind\":\"market\",\"type\":\"trade\",\"symbol\":{\"base\":\"AAA\",\"quote\":\"USDT\"},\"price\":\"110\",\"quantity\":\"2\",\"aggressor\":\"Sell\",\"timestamp\":20}}";

/* Build {"cmd":"load","data":"<JSON-escaped feed>"} into out. */
static void build_load(char *out, size_t cap) {
    size_t n = 0;
    n += (size_t)snprintf(out + n, cap - n, "{\"cmd\":\"load\",\"data\":\"");
    for (const char *p = FEED; *p && n + 2 < cap; p++) {
        if (*p == '"') {
            out[n++] = '\\';
            out[n++] = '"';
        } else if (*p == '\n') {
            out[n++] = '\\';
            out[n++] = 'n';
        } else {
            out[n++] = *p;
        }
    }
    snprintf(out + n, cap - n, "\"}");
}

static char *run(WickraTimeMachine *tm, const char *cmd) {
    int len = wickra_timemachine_command(tm, cmd, NULL, 0);
    if (len < 0) {
        return NULL;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (buf) {
        wickra_timemachine_command(tm, cmd, buf, (size_t)len + 1);
    }
    return buf;
}

int main(void) {
    WickraTimeMachine *tm = wickra_timemachine_new("{}");
    if (!tm) {
        fprintf(stderr, "failed to build time machine\n");
        return 1;
    }
    char load[2048];
    build_load(load, sizeof(load));

    char *loaded = run(tm, load);
    char *snapshot = run(tm, "{\"cmd\":\"seek\",\"ts\":20}");
    if (!loaded || !snapshot) {
        fprintf(stderr, "command failed\n");
        free(loaded);
        free(snapshot);
        wickra_timemachine_free(tm);
        return 1;
    }

    printf("wickra-timemachine %s\n", wickra_timemachine_version());
    printf("snapshot bytes: %zu\n", strlen(snapshot));

    free(loaded);
    free(snapshot);
    wickra_timemachine_free(tm);
    return 0;
}
```

### Surface

```c
typedef struct WickraTimeMachine WickraTimeMachine;

WickraTimeMachine *wickra_timemachine_new(const char *spec_json);   /* NULL on an invalid spec */
void          wickra_timemachine_free(WickraTimeMachine *handle);   /* NULL-safe */
int32_t       wickra_timemachine_command(WickraTimeMachine *handle, const char *cmd_json,
                                    char *out, uintptr_t cap);
const char   *wickra_timemachine_version(void);                /* static NUL string */
```

`"{}"` is the default spec. How large a snapshot gets depends on the number of symbols and
the depth of the book, so ask first:

```c
int32_t len = wickra_timemachine_command(tm, cmd, NULL, 0);      /* seeks, and keeps the snapshot */
char *snapshot = malloc((size_t)len + 1);                        /* + 1 for the NUL */
wickra_timemachine_command(tm, cmd, snapshot, (size_t)len + 1);  /* fetches the kept one */
/* len < 0: -1 a null pointer, -2 cmd is not UTF-8, -3 a panic was caught */
```

A recording that cannot be read, or a `seek` without `ts`, is answered with
`{"ok":false,"error":...}`. The commands are `load`, `seek`, `play` and `version`:
[SEEK.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SEEK.md#commands).

### Determinism

Go to a moment from the left, from the right or straight after loading, and the bytes of
the snapshot are the same. `streaming_test.c` and `golden_test.c` hold the library to it.

## Benchmark

About six million events a second: 10 000 events in some 1.6 ms, 100 000 in 16.5
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **C and C++ API page:** <https://timemachine.wickra.org/api/c>
- **Examples:** [`seek.c` and `seek.cpp`](https://github.com/wickra-lib/wickra-timemachine/tree/main/examples/c)
- **What a snapshot contains:** [SNAPSHOTS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SNAPSHOTS.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-timemachine/blob/main/SECURITY.md>.

## Disclaimer

Wickra Time Machine is a research tool, provided "as is" without warranty of any
kind. It reconstructs recorded market microstructure for analysis; nothing here is
financial advice, and trading carries risk of loss.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-timemachine/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-timemachine/blob/main/LICENSE-MIT) at your option.
