# Wickra Time Machine examples — R

`seek.R` puts a recording into a command string and seeks in it, by means of the
[R package](../../bindings/r). Installed from this checkout:

```bash
cargo build -p wickra-timemachine-c --release
export WKTIMEMACHINE_INC="$PWD/bindings/c/include" WKTIMEMACHINE_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKTIMEMACHINE_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/seek.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `seek.R` | Looks for `"last":110` in the snapshot and prints `TRUE`. |
