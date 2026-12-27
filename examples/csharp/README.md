# Wickra Time Machine examples — C#

`Seek/Program.cs` goes back to `ts` 20 with the [C# binding](../../bindings/csharp) and
prints the price of that moment. Its engine is this checkout's:

```bash
cargo build -p wickra-timemachine-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Seek
```

## The examples

| Example | What it does |
|---------|--------------|
| `Seek/Program.cs` | Shows the way from a snapshot to one number: `symbols`, `SYM`, `last`. |
