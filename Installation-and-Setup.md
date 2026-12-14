# Installation and Setup

`resource-cop` targets Linux (x86-64, cgroup v2 + systemd) as its primary platform. You can build from source with Cargo or install from Linux release artifacts.

## Build from Source

Requires a current stable Rust toolchain and Cargo on Linux:

```sh
cargo build --release --locked -p rcop -p resource-copd
```

Optional desktop components (`resource-cop-tray`, `resource-cop-ui`) can also be built from the workspace:

```sh
cargo build --release --locked --workspace
```

Install the CLI and daemon binaries onto your `PATH` (for example `~/.local/bin`):

```sh
install -Dm755 target/release/rcop "$HOME/.local/bin/rcop"
install -Dm755 target/release/resource-copd "$HOME/.local/bin/resource-copd"
```

## Linux Packages

The repository includes `scripts/package-linux.sh` and `packaging/deb/control.in` to build `.deb` (`resource-cop_0.1.0_amd64.deb`) and `.tar.gz` artifacts along with `SHA256SUMS`.

## Systemd Units and Cgroup Slices

The `packaging/systemd/` directory provides:

- `resource-copd.service` — system-level watchdog unit
- `resource-copd-user.service` — user-level watchdog unit
- `rcop-builds.slice` — cgroup v2 slice for compiler and build workloads
- `rcop-ai-local.slice` — cgroup v2 slice for local AI/LLM workloads
- `workstation-containers.slice` — cgroup v2 slice for container runtimes
- `packaging/polkit/au.ndx.resource-cop.policy` — Polkit policy for system guard actions

You can preview or apply system unit, slice, Polkit, and default config installation with `rcop install-system`:

```sh
# Preview planned writes and systemctl actions without mutating anything
rcop install-system --dry-run --json

# Install for real (requires appropriate privileges)
sudo rcop install-system --json
```

To remove installed system units and configuration:

```sh
rcop uninstall-system --dry-run --json
sudo rcop uninstall-system --json
```

> [!TIP]
> For staged or container testing, pass `--root <PATH>` to `rcop install-system` or `rcop uninstall-system` to target an alternate root prefix.

## Daemon Flags (`resource-copd`)

When running `resource-copd` directly (for example in foreground testing or headless observation):

| Flag | Default | Purpose |
| --- | --- | --- |
| `--config <PATH>` | Default config | Explicit TOML configuration file path |
| `--socket <PATH>` | `$XDG_RUNTIME_DIR/resource-cop/daemon.sock` | Unix domain socket path override |
| `--incidents-dir <PATH>` | `$XDG_STATE_HOME/resource-cop/incidents` | Directory for incident snapshots and `history-v1.ring` |
| `--watch-cgroup <PATH>` | None | Specific cgroup v2 directory to monitor/contain |
| `--disable-governor` | Off | Observation-only mode: record telemetry and proposed actions without freezing or killing |
| `--thaw-cooldown-ms <MS>` | `30000` | Auto-thaw cooldown in milliseconds |
| `--l2-psi-some <PCT>` | `20.0` | Override L2 PSI `some` avg10 threshold |

## Verify the Installation

```sh
rcop version --json
rcop ping --json
rcop status --json
rcop audit --dry-run --json
```

`rcop audit --dry-run --json` checks OS and toolchain settings (`zram`, `vm.swappiness`, `/tmp` cap, `systemd-oomd`, Cargo `build.jobs`, Docker cgroup slice) and shows recommended diffs before you apply anything with `--fix`.
