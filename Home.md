<!-- ndx-ste-mode: description -->
# Resource Cop Manual

`resource-cop` is a Rust resource governor for workstations and AI agents.
It prevents swap spirals, `systemd-oomd` terminal wipes, duplicate MCP storms, runaway builds, and `tmpfs` exhaustion.

It works with [TMOG (Task Manager OG)](https://tmog.org).
TMOG gives high-frequency diagnostics and a flight recorder.
`resource-cop` gives active policy, cgroup v2 containment, storage hygiene, and admission control.

> [!NOTE]
> The Linux daemon (`resource-copd`), CLI/TUI/MCP (`rcop`), systray (`resource-cop-tray`), and native UI (`resource-cop-ui`) are implemented.
> Linux reset recovery passed a disposable Debian 13 guest rehearsal.
> Seven-day field qualification and live startup coordination remain open.
> See [Platform Support and Status](Platform-Support-and-Status) for details.

---

## Five Problems It Solves

`resource-cop` prevents five common failures:

1. **RAM drain in `tmpfs`:** Stale files with zero open descriptors fill `/tmp` and `/dev/shm`.
2. **Swap and zram drift:** Bad VM limits cause memory stalls and kernel thrashing.
3. **Coarse terminal kills:** `systemd-oomd` stops many shells and agents together in one cgroup.
4. **Agent and MCP growth:** Duplicate MCP servers and orphaned helpers consume RAM and zram.
5. **Uncapped builds and caches:** Compilers, containers, and caches fill disks without limits.

---

## Architecture

| Component | Role | Memory Target |
| --- | --- | --- |
| `resource-copd` | Always-on watchdog, PSI monitor, policy engine, lease engine | `< 8 MiB` RSS (`mlockall`) |
| `rcop` | Developer and agent CLI (`--json`), emergency TUI (`rcop tui`), MCP server (`rcop mcp`) | `< 5 MiB` TUI |
| `resource-cop-tray` | Systray indicator (`ksni` D-Bus on Linux) with TMOG handoff | `< 6 MiB` RSS |
| `resource-cop-ui` | On-demand native Rust (`egui`) panel for caps, hygiene, and drift | `0 MiB` closed / `~15–25 MiB` open |

```mermaid
flowchart LR
    Agent["AI Agent / Developer Shell"] -->|"budget / run / lease / mcp"| CLI["rcop CLI"]
    CLI -->|"JSON-RPC 2.0 (Unix socket)"| Daemon["resource-copd (< 8 MiB, mlockall)"]
    Daemon -->|"PSI epoll + /proc + cgroup v2"| Kernel["Linux Kernel & cgroups"]
    Daemon -->|"4 KiB checksummed slots"| Ring["history-v1.ring (1 MiB)"]
    Tray["resource-cop-tray (< 6 MiB)"] -->|"Status poll"| Daemon
    Tray -->|"Spawns on demand"| UI["resource-cop-ui (0 MiB closed)"]
```

---

<!-- ndx-ste-mode: procedure -->
## Quick Start

1. Test whether the host can accept a build.
   ```sh
   rcop budget --need-ram 2G --need-disk 1G --kind build --json
   ```
2. Run a build inside a cgroup v2 scope.
   ```sh
   rcop run --profile rust-build --wait-lease -- cargo test
   ```
3. Inspect live daemon status or open the emergency TUI.
   ```sh
   rcop status --json
   rcop tui
   ```

---

<!-- ndx-ste-mode: description -->
## Manual Contents

The manual contains these pages:

- [Installation and Setup](Installation-and-Setup): Build steps, Linux packages, `install-system`, systemd units, and cgroup slices.
- [How It Works](How-It-Works): Watchdog hardening, PSI monitoring, the 4-tier ladder, and the UI.
- [CLI and TUI Reference](CLI-and-TUI-Reference): Subcommands, flags, exit codes, and `rcop tui` keys.
- [Build Admission and Storage Hygiene](Build-Admission-and-Storage-Hygiene): Build volumes, I/O deferral, `rcop disk scan`, and `rcop clean`.
- [Incident History and Recovery](Incident-History-and-Recovery): Observation mode (`--disable-governor`), `history-v1.ring`, and post-reset diagnostics.
- [AI Agents and Integrations](AI-Agents-and-Integrations): Agent skill, `rcop mcp` server, and `startup-v1` coordination with [Sleepi](https://github.com/ndx-au/sleepi).
- [Platform Support and Status](Platform-Support-and-Status): Linux, macOS, Windows crate status, and open gates.
