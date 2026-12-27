# Security Policy

`wickra-timemachine` reads recorded market events and rebuilds the market as it stood
at a given moment. It connects to no exchange, sends no orders and needs no key. What
is left to attack is the parsing of a recording, a `TimelineSpec` or a command that
somebody else wrote. [THREAT_MODEL.md](THREAT_MODEL.md) lists the assets and draws the
trust boundary.

## Supported versions

Security fixes land on `main` and ship in the next release. `0.2.4` is the version we
support; older ones get no fixes.

| Version | Supported |
|---------|-----------|
| 0.2.4 (latest) | ✅ |

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for security
problems.** Report privately through either channel:

- GitHub → the repository's **Security** tab → **Report a vulnerability**
  (private advisory), or
- email **support@wickra.org**.

Include a description, affected version/commit, reproduction steps and impact. If a
recording is needed to reproduce it, a cut-down one is best.

We acknowledge a report within 5 working days, agree a disclosure timeline, and credit
reporters who wish to be named once a fix ships.

## Scope

In scope: memory-safety flaws in the C ABI, an event, spec or command that makes the
library panic, and a snapshot that differs between two languages, or between seeking
and playing, for the same recording. Out of scope: whether a recording is genuine, and
the memory a very large one takes.

## Verifying a download

```bash
gh attestation verify <file> --repo wickra-lib/wickra-timemachine
```

GitHub answers it for the crates, the wheels and sdist, the NuGet package, the jar and
the C ABI archives. The other checks, for npm packages and the signed tag, and the
rules our dependencies have to meet are described under
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).
