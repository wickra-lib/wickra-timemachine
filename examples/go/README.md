# Wickra Time Machine examples — Go

`seek.go` loads a recording into the [Go binding](../../bindings/go) and unmarshals the
snapshot it seeks to. Lay the engine where the unreleased module expects it:

```bash
cargo build -p wickra-timemachine-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_timemachine.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `seek.go` | Declares only the fields it prints, of the many a snapshot has. |
