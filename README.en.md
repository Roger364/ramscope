# RamScope

> [🇫🇷 Français (complet)](README.md) · 🇬🇧 English (summary)

![RamScope overview](docs/screenshots/ramscope-overview.png)

Windows 10/11 tool that inventories memory, services, scheduled tasks and startup, explains what uses RAM, and proposes reversible settings. No file deletion, no change without explicit confirmation.

## Quick start

Prerequisites: Rust stable, Windows target.

```text
cd ramscope
cargo build --release
```

Binary: `ramscope/target/release/ramscope.exe`

```text
ramscope.exe                 # real collection; read-only if not elevated
ramscope.exe --admin         # real collection, UAC elevation at launch
ramscope.exe --no-admin      # no elevation requested
ramscope.exe --demo          # simulated data, no machine access
```

## Key points

- Listens only on loopback (`127.0.0.1` or `localhost`); other addresses refused at startup.
- Host header validated against session addresses (DNS rebinding protection).
- Mutations require a CSPRNG session token + exact Origin match + body ≤ 1 MiB.
- Every reversible batch creates a JSON rollback point; process termination is irreversible.
- Gains are labeled measured / estimated / not quantifiable (never invented).

## Full documentation

Detailed documentation (metrics, security, untested areas) is in French in [README.md](README.md).  
See also `SAFETY.md`, `SECURITY.md`, `CONTRIBUTING.md`.
