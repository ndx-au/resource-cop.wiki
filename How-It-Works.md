<!-- ndx-ste-mode: description -->
# How It Works

When memory headroom drops, standard tools freeze with the workload or trigger `systemd-oomd`.
`systemd-oomd` can kill an entire terminal slice and stop many shells and agents together.
`resource-cop` separates observation, graduated containment, and admission control to keep the host responsive.

## Thrash-Immune Watchdog (`resource-copd`)

`resource-copd` stays responsive during severe memory pressure:

- **Pinned RAM:** It calls `mlockall` so kernel swap cannot evict its pages.
- **OOM protection:** Systemd sets `OOMScoreAdjust=-1000` and `MemoryMin` on the daemon.
- **PSI triggers:** Kernel PSI `epoll` events wake the daemon without heavy polling.
- **Idle cadence:** When idle, the daemon samples every 15 seconds.
- **Non-blocking history:** A separate worker writes `history-v1.ring` through an 8-entry channel.

## 4-Tier Graduated Containment Ladder

The governor steps through four levels instead of killing processes immediately:

| Level | State | Typical Signals | Actions |
| --- | --- | --- | --- |
| **L0** | Healthy | PSI `some avg10 < 10%`, zram `< 70%`, `/tmp < 1 GiB` | Normal operation and lease grants |
| **L1** | Advisory | High PSI `some`, zram `>= 75%`, swap growth, or `/tmp >= 1 GiB` | `rcop budget` returns constrained and the tray turns Amber |
| **L2** | Containment | High PSI `some` (default `20.0` via `--l2-psi-some`) or high zram | Tightens `memory.high` and `cpu.max` and freezes idle scopes |
| **L3** | Emergency | Critical PSI `full` near `systemd-oomd` thresholds | Stops one top offender and thaws scopes after `--thaw-cooldown-ms` |

> [!NOTE]
> `resource-copd --disable-governor` records telemetry and proposed actions without throttling, freezing, or killing.

## Protected Desktop Allowlist

`resource-cop` protects desktop compositors, display managers, SSH sessions, terminals, and the daemon itself.
Automatic containment, `rcop freeze`, and `rcop processes --action` refuse to target protected processes.

## Tray and On-Demand UI

`resource-cop` includes two optional desktop binaries:

- **`resource-cop-tray` (`< 6 MiB` RSS):** Shows a D-Bus StatusNotifierItem icon and offers an **Open in TMOG** button.
- **`resource-cop-ui` (`0 MiB` closed):** Starts only when opened from the tray and exits on close.
