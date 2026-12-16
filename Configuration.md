<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Configuration

## Observation Compared with Governance

`resource-copd` supports two modes:

- **Observation mode (`--disable-governor`):** Records telemetry, `history-v1.ring` frames, and proposed actions without throttling, freezing, or killing.
- **Governance mode (default):** Enforces the 4-tier graduated containment ladder on unprotected cgroup v2 scopes.

The NDU suite installer enables observation mode (`--disable-governor`) by default.

## 4-Tier Graduated Containment Ladder

| Level | State | Typical Signals | Actions |
| --- | --- | --- | --- |
| **L0** | Healthy | PSI `some avg10 < 10%`, zram `< 70%`, `/tmp < 1 GiB`. | Normal operation and lease grants. |
| **L1** | Advisory | High PSI `some`, zram `>= 75%`, swap growth, or `/tmp >= 1 GiB`. | `rcop budget` returns constrained (`exit 2`) and the tray turns Amber. |
| **L2** | Containment | Sustained PSI `some` (`--l2-psi-some`, default `20.0`) or high zram. | Tightens `memory.high` and `cpu.max` and freezes idle scopes. |
| **L3** | Emergency | Critical PSI `full` near `systemd-oomd` kill thresholds. | Stops one top offender and thaws after `--thaw-cooldown-ms` (`30000`). |

Desktop compositors, display managers, SSH sessions, terminals, and `resource-copd` are protected and never frozen or killed.

## Daemon Flags (`resource-copd`)

| Flag | Default | Purpose |
| --- | --- | --- |
| `--config <PATH>` | Default path | Explicit TOML configuration file. |
| `--socket <PATH>` | `$XDG_RUNTIME_DIR/resource-cop/daemon.sock` | Unix domain socket path. |
| `--incidents-dir <PATH>` | `$XDG_STATE_HOME/resource-cop/incidents` | Directory for snapshots and `history-v1.ring`. |
| `--watch-cgroup <PATH>` | None | Specific cgroup v2 directory to monitor. |
| `--disable-governor` | Off | Observation-only mode (no containment actions). |
| `--thaw-cooldown-ms <MS>` | `30000` | Auto-thaw cooldown in milliseconds. |
| `--l2-psi-some <PCT>` | `20.0` | L2 PSI `some` avg10 threshold. |

## Cgroup Slices and `rcop run` Profiles

Systemd packaging (`packaging/systemd/`) provides `rcop-builds.slice`, `rcop-ai-local.slice`, and `workstation-containers.slice`.
`rcop run --profile <PROFILE>` supports `rust-build`, `node-build`, `python-build`, `go-build`, `jvm-build`, `cpp-build`, `bazel-build`, `ai-local`, `docker-build`, `test`, and `agent-worker`.
It sets `CARGO_BUILD_JOBS`, `RAYON_NUM_THREADS`, `GOMAXPROCS`, and `MAKEFLAGS` automatically.

See [Build Admission and Storage Hygiene](Build-Admission-and-Storage-Hygiene) for build volume reservations and I/O deferral defaults.
