# Platform Support and Status

## Current Implementation Status

| Area | Status | Notes |
| --- | --- | --- |
| **Linux Watchdog (`resource-copd`)** | Implemented | PSI `epoll`, `mlockall`, `OOMScoreAdjust=-1000`, 4-tier ladder, `history-v1.ring`, storage/I/O admission |
| **CLI / TUI / MCP (`rcop`)** | Implemented | Full `--json` CLI, Ratatui TUI (`< 5 MiB`), stdio MCP server, `install-system`, `skill install` |
| **Tray & On-Demand UI** | Implemented | `resource-cop-tray` (D-Bus SNI + TMOG handoff) and `resource-cop-ui` (`egui`, `0 MiB` closed) |
| **macOS (`rcop-macos`)** | Crate implemented (M3) | Advisory/`setrlimit` & Mach/VM telemetry; smoke script `scripts/p06-macos-smoke.sh` |
| **Windows (`rcop-windows`)** | Crate implemented (M3) | Job Objects & `windows_daemon.rs`; full live desktop qualification varies by host |
| **Startup Capacity (`startup-v1`)** | Verified with simulated consumers | Live pairing with Sleepi awaits M4 qualification |

## Open Qualification Gates

From `full-auto-exit.md` and `docs/headless.md`:

1. **Disposable Debian 13 Guest Qualification (`#64`):** Reset recovery passed (matching cgroup writes of 8 MiB and 2 MiB across reboot). Long-duration idle CPU (`< 0.2%` of one core over 1 hour) and 24-hour memory (`< 8 MiB` RSS+swap after 24 h, `< 12 MiB` throughout) measurements remain open.
2. **Seven-Day Opted-In Field Trial (`#65`):** A matched 7-day baseline vs. observation-only trial using `scripts/p11-report.py` has not yet been completed.
3. **Live Sleepi Pairing (`#69`):** Coordinated two-client testing on an isolated target is pending M4 qualification.

## Verification Scripts

- `scripts/p08-recovery.py` — Torn-header and post-reset recovery verification
- `scripts/p09-replay.py` — Synthetic I/O pressure deferral replay
- `scripts/p11-guest.py` — Disposable Debian 13 guest rehearsal harness
- `scripts/p11-report.py` — 7-day field trial aggregate validator
- `scripts/p12-startup.py` — Simulated `startup-v1` capacity consumer replay
