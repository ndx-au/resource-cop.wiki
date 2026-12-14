# Resource Cop Manual

**Resource Cop** (`resource-cop`) is an ultra-lightweight, thrash-resilient Rust resource governor for developer workstations and autonomous AI coding agents. It prevents swap death spirals, `systemd-oomd` terminal wipes, duplicate MCP process storms, runaway compiler/container builds, and silent `tmpfs`/disk exhaustion.

It is designed to complement **[TMOG (Task Manager OG)](https://tmog.org)**: TMOG provides the high-frequency diagnostic microscope and flight recorder, while `resource-cop` provides active policy, cgroup v2 containment, storage hygiene, and agent admission control.

> [!NOTE]
> **Project maturity:** The Linux watchdog (`resource-copd`), CLI/TUI/MCP (`rcop`), systray (`resource-cop-tray`), and on-demand native UI (`resource-cop-ui`) are implemented. Linux reset recovery passed a disposable Debian 13 guest rehearsal. Seven-day headless field qualification and live two-client startup coordination remain open gates. See [Platform Support and Status](Platform-Support-and-Status).

---

## Five Problems It Solves

1. **Invisible `tmpfs` RAM drain** from stale zero-FD files in `/tmp` and `/dev/shm`.
2. **VM / zram / swap drift** driving kernel PSI memory stalls into thrashing.
3. **Coarse terminal cgroup blast radius** where `systemd-oomd` wipes dozens of shells and agents at once.
4. **$N \times M$ AI agent and MCP server multiplication** plus orphaned Node/Python helpers hidden across RAM and zram.
5. **Uncapped compilers, containers, and caches** (`target/`, `~/.npm/_cacache`, `/var/tmp`, Docker images).

---

## Architecture at a Glance

| Component | Role | Memory Target |
| --- | --- | --- |
| `resource-copd` | Always-on headless watchdog, PSI/zram/`tmpfs` monitor, policy & lease engine | `< 8 MiB` RSS (`mlockall`) |
| `rcop` | Developer & agent CLI (`--json`), emergency TUI (`rcop tui`), stdio MCP server (`rcop mcp`) | Short-lived / `< 5 MiB` TUI |
| `resource-cop-tray` | Featherweight systray indicator (`ksni` D-Bus on Linux) with **Open in TMOG** handoff | `< 6 MiB` RSS |
| `resource-cop-ui` | On-demand native Rust (`egui`) dashboard for caps, hygiene, and drift audit | `0 MiB` closed / `~15–25 MiB` open |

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

## Quick Start

```sh
# 1. Check whether the host can safely accept a build
rcop budget --need-ram 2G --need-disk 1G --kind build --json

# 2. Run a build inside an isolated cgroup v2 scope with a concurrency lease
rcop run --profile rust-build --wait-lease -- cargo test

# 3. Inspect live daemon status or open the emergency terminal UI
rcop status --json
rcop tui
```

---

## Manual Contents

- [Installation and Setup](Installation-and-Setup) — Building from source, `.deb`/tarball packages, `install-system`, systemd units, and cgroup slices.
- [How It Works](How-It-Works) — Watchdog hardening, PSI monitoring, the 4-tier containment ladder, and tray/UI behavior.
- [CLI and TUI Reference](CLI-and-TUI-Reference) — Every `rcop` subcommand, flag, exit code, and `rcop tui` keybinding.
- [Build Admission and Storage Hygiene](Build-Admission-and-Storage-Hygiene) — Dedicated build volumes, I/O pressure deferral, `rcop disk scan`, and open-FD-safe `rcop clean`.
- [Incident History and Recovery](Incident-History-and-Recovery) — Observation-only mode (`--disable-governor`), `history-v1.ring`, and post-reset diagnostics.
- [AI Agents and Integrations](AI-Agents-and-Integrations) — Bundled agent skill, `rcop mcp` server, and optional `startup-v1` capacity coordination with [Sleepi](https://github.com/ndx-au/sleepi).
- [Platform Support and Status](Platform-Support-and-Status) — Linux, macOS, Windows crate status, and open qualification gates.
