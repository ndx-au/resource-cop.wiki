<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Resource Cop Manual

`resource-cop` is a Rust resource governor for developer workstations and AI agents.
It prevents swap spirals, `systemd-oomd` terminal wipes, duplicate MCP storms, runaway builds, and `tmpfs` exhaustion.

It works with [TMOG (Task Manager OG)](https://tmog.org).
TMOG gives high-frequency diagnostics, while `resource-cop` gives policy, cgroup v2 containment, storage hygiene, and admission control.

## Released Version and Tested Platforms

The latest coordinated prerelease is **`v0.1.0-alpha.3`** (published `2026-12-15`).

| Target | Build Architecture | Status | Notes |
| --- | --- | --- | --- |
| **Linux (glibc)** | `x86_64`, `aarch64` | Alpha prerelease | Watchdog, CLI, TUI, MCP, tray, and UI built. Debian 13 reset rehearsal passed. |
| **WSL 2 (Linux)** | `x86_64`, `aarch64` | Alpha prerelease | Supported via NDU user units. Field trial open. |
| **macOS 15** | `x86_64`, `aarch64` (`darwin`) | Alpha prerelease | Unnotarized. Advisory telemetry (`rcop-macos`) and LaunchAgent support. |

> [!NOTE]
> Seven-day field qualification (`#65`), 24-hour Debian soak (`#64`), live Sleepi pairing (`#69`), and `mesh` integration remain open.
> `resource-cop` runs standalone without NDU, Sleepi, or any suite daemon.

## Manual Contents

- [Installation](Installation): Standalone build and NDU suite install (`ndx-dev-utils`), `--no-services`, `--replace`, and `-rm`.
- [Quick Start](Quick-Start): First `v0.1.0-alpha.3` commands with expected JSON output.
- [Configuration](Configuration): Observation (`--disable-governor`) compared with governance, L0–L3 ladder, profiles, and cgroup slices.
- [CLI](CLI): `rcop` subcommands, stdout, stderr, exit codes `0`/`1`/`2`/`3`, and JSON contracts.
- [TUI and Desktop](TUI-and-Desktop): `rcop tui`, `resource-cop-tray`, `resource-cop-ui`, and TMOG handoff.
- [Integration](Integration): [Sleepi](https://github.com/ndx-au/sleepi/wiki) `startup_lease` v1, Ops Man passive reads, and proposed `mesh` work.
- [Troubleshooting](Troubleshooting): Offline daemon, I/O deferral, recovery, and open issues (`#64`, `#65`, `#69`, `#70`).
- [Agent Guide](Agent-Guide): `rcop skill install`, `rcop mcp`, and noninteractive JSON rules.
- [Build Admission and Storage Hygiene](Build-Admission-and-Storage-Hygiene): Build volumes, I/O deferral, and open-FD-safe cleanup.
- [Incident History and Recovery](Incident-History-and-Recovery): `history-v1.ring` and `--previous-boot` recovery.
