# Wickra Time Machine — C / C++ examples

`seek.c` rewinds a recording of two trades with the functions of
[`wickra_timemachine.h`](../../bindings/c/include/wickra_timemachine.h); `seek.cpp` rewinds
it with the class of
[`wickra_timemachine.hpp`](../../bindings/c/include/wickra_timemachine.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-timemachine-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/seek.c -I bindings/c/include -L target/release -lwickra_timemachine -lm -o seek
LD_LIBRARY_PATH=target/release ./seek        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/seek.c -I bindings/c/include target/release/wickra_timemachine.dll -lm -o seek.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `seek.c` | Prints how many bytes the snapshot has; reading it is left to your JSON parser. |
| `seek.cpp` | Holds recording and snapshot in strings. |
| `streaming_test.c` | A test: `play` over a range and a `seek` to each step agree. |
| `golden_test.c` | A test: the snapshots of [`golden/`](../../golden), byte for byte. |

## Usage shape

`load` replaces what was loaded before. Keep one handle per recording, and seek in it as
often as you like, in any direction.
