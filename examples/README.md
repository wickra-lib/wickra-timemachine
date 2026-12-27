# Wickra Time Machine examples

Two trades on one symbol, `SYM`, at `ts` 10 and 20. Every program loads them, seeks to 20
and says what the market looked like.

## What every example prints

```
wickra-timemachine 0.2.4
snapshot ts: 20
symbols: 1
SYM last: 110
```

Java, R, C and C++ do not parse the snapshot and print less of it. The commands below belong into
the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | `load` and `seek` as methods, the snapshot as a struct. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-timemachine-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `seek.c` | The recording is a string constant with escaped quotes. |
| `seek.cpp` | The same recording, the class instead of the functions. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-timemachine-c --release
dotnet run --project examples/csharp/Seek
```

| Example | What it does |
| --- | --- |
| `Seek/Program.cs` | Lets `JsonSerializer` escape the recording. |

## Go — `examples/go/`

```bash
cargo build -p wickra-timemachine-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `seek.go` | Unmarshals `ts` and the last price of each symbol. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/seek.R
```

| Example | What it does |
| --- | --- |
| `seek.R` | Escapes the recording with `gsub`, no JSON package needed. |

## Java — `examples/java/`

```bash
cargo build -p wickra-timemachine-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

| Example | What it does |
| --- | --- |
| `src/main/java/org/wickra/timemachine/examples/Seek.java` | A Maven project with one class and one dependency. |

## Python — `examples/python/`

```bash
pip install wickra-timemachine
python examples/python/seek.py
```

| Example | What it does |
| --- | --- |
| `seek.py` | Reads the snapshot as nested dicts. |

## Node.js — `examples/node/`

It depends on `../../bindings/node`, so the first two lines are builds:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/seek.js
```

| Example | What it does |
| --- | --- |
| `seek.js` | Counts the symbols with `Object.keys`. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/scrub.html
```

| Example | What it does |
| --- | --- |
| `scrub.html` | A slider with three positions and the snapshot at each of them. |

## Example datasets

[`data/mini/events.jsonl`](data/mini/events.jsonl) is a recording with a book, trades and
funding, and [`data/specs/mini.json`](data/specs/mini.json) a spec for it:

```bash
cargo run -p wickra-timemachine -- --dataset examples/data/mini \
  --spec examples/data/specs/mini.json --seek 1700000600 --format text
```
