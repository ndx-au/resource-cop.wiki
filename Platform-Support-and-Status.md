<!-- ndx-ste-mode: description -->
# Platform Support and Status

## Current Implementation Status

| Area | Status | Notes |
| --- | --- | --- |
| **Linux Watchdog (`resource-copd`)** | Implemented | PSI `epoll`, `mlockall`, `OOMScoreAdjust=-1000`, 4-tier ladder, `history-v1.ring`, I/O admission |
| **CLI, TUI, MCP (`rcop`)** | Implemented | `--json` CLI, Ratatui TUI (`< 5 MiB`), stdio MCP, `install-system`, `skill install` |
| **Tray and On-Demand UI** | Implemented | `resource-cop-tray` (D-Bus SNI and TMOG handoff) and `resource-cop-ui` (`egui`, `0 MiB` closed) |
| **macOS (`rcop-macos`)** | Implemented (M3) | Advisory `setrlimit` and Mach telemetry with `scripts/p06-macos-smoke.sh` |
| **Windows (`rcop-windows`)** | Implemented (M3) | Job Objects and `windows_daemon.rs` |
| **Startup Capacity (`startup-v1`)** | Verified with simulators | Live pairing with Sleepi awaits M4 qualification |

## Open Qualification Gates

`full-auto-exit.md` and `docs/headless.md` record three open gates:

1. **Debian 13 Guest Qualification (`#64`):** Reset recovery passed, but 1-hour idle CPU (`< 0.2%`) and 24-hour memory (`< 8 MiB`) runs remain open.
2. **Seven-Day Field Trial (`#65`):** A matched 7-day baseline comparison using `scripts/p11-report.py` remains open.
3. **Live Sleepi Pairing (`#69`):** Coordinated two-client testing on an isolated target awaits M4 qualification.

## Qualification Scripts

- `scripts/p08-recovery.py`: Torn-header and post-reset recovery tests.
- `scripts/p09-replay.py`: Synthetic I/O pressure deferral replay.
- `scripts/p11-guest.py`: Disposable Debian 13 guest rehearsal harness.
- `scripts/p11-report.py`: Seven-day field trial aggregate linter.
- `scripts/p12-startup.py`: Simulated `startup-v1` capacity consumer replay.
