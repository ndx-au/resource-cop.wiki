# How It Works

When a workstation runs out of memory headroom, standard tools either freeze alongside the workload or rely on `systemd-oomd`, which can kill an entire terminal slice and take dozens of shells and AI agents down together. `resource-cop` separates **observation**, **graduated containment**, and **admission control** so the host stays responsive.

## Thrash-Immune Watchdog (`resource-copd`)

`resource-copd` is designed to keep running even during severe memory pressure:

- **Pinned in physical RAM:** Uses `mlockall` so the daemon's pages are not swapped out.
- **OOM protection:** Configured with `OOMScoreAdjust=-1000` and `MemoryMin` protection in systemd.
- **Event-driven PSI monitoring:** Uses Linux kernel Pressure Stall Information (PSI) `epoll` triggers for fast reaction without polling overhead when idle (15-second idle cadence; sub-second sampling during transitions).
- **Non-blocking history worker:** Sends observation frames over an 8-entry non-blocking channel to a dedicated writer so disk stalls never block the watchdog loop.

## 4-Tier Graduated Containment Ladder

Instead of jumping straight to killing processes, the governor steps through four levels:

| Level | State | Typical Signals | Actions |
| --- | --- | --- | --- |
| **L0** | Healthy | PSI `some avg10 < 10%`, zram `< 70%`, `/tmp < 1 GiB` | Normal operation; build/container leases granted. |
| **L1** | Advisory | Elevated PSI `some`, zram `>= 75%`, swap growth, or `/tmp >= 1 GiB` | `rcop budget` shifts to constrained (`allow_constrained`); agents lower job counts; tray turns Amber. |
| **L2** | Containment | Sustained high PSI `some` (default L2 threshold `20.0`, configurable via `--l2-psi-some`) / high zram | Tightens `memory.high` and `cpu.max` on build/container slices; applies atomic `cgroup.freeze` to lowest-priority unprotected scopes; denies new non-urgent leases. |
| **L3** | Surgical Emergency | Critical PSI `full` approaching `systemd-oomd` kill thresholds | Terminates **one** highest-scoring unprotected offender (never the protected terminal/desktop session), writes a Black-Box snapshot, and thaws frozen scopes after cooldown (`--thaw-cooldown-ms`, default 30 s) once pressure subsides. |

> [!IMPORTANT]
> Run `resource-copd --disable-governor` if you want pure observation and incident recording without any automatic throttling, freezing, or termination.

## Protected Desktop & Session Allowlist

`resource-cop` maintains a protected allowlist so desktop compositors, display managers, SSH sessions, terminals, and the daemon itself are never frozen or killed by automatic containment or manual `rcop freeze` / `rcop processes --action` calls.

## Tray and On-Demand Native UI

- **`resource-cop-tray`** (`< 6 MiB` RSS): Exposes a D-Bus StatusNotifierItem icon (Green/Amber/Red) with quick status and a **1-click Open in TMOG** handoff.
- **`resource-cop-ui`** (`0 MiB` when closed): An `egui` native control panel spawned strictly on demand from the tray. Closing the window exits the UI process so it consumes zero RAM in the background.
