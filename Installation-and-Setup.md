<!-- ndx-ste-mode: description -->
# Installation and Setup

`resource-cop` targets Linux (x86-64) with cgroup v2 and systemd.
You can build from source with Cargo or install Linux packages.

<!-- ndx-ste-mode: procedure -->
## Build from Source

On Linux, install a stable Rust toolchain and Cargo first.

1. Build the CLI and daemon binaries:
   ```sh
   cargo build --release --locked -p rcop -p resource-copd
   ```
2. Build the full workspace if you want `resource-cop-tray` and `resource-cop-ui`:
   ```sh
   cargo build --release --locked --workspace
   ```
3. Install `rcop` and `resource-copd` into `~/.local/bin`:
   ```sh
   install -Dm755 target/release/rcop "$HOME/.local/bin/rcop"
   install -Dm755 target/release/resource-copd "$HOME/.local/bin/resource-copd"
   ```

<!-- ndx-ste-mode: description -->
## Linux Packages

The repository includes `scripts/package-linux.sh` and `packaging/deb/control.in`.
They build `.deb` (`resource-cop_0.1.0_amd64.deb`) and `.tar.gz` files with `SHA256SUMS`.

## Systemd Units and Cgroup Slices

The `packaging/systemd/` folder contains these files:

- `resource-copd.service`: System watchdog unit.
- `resource-copd-user.service`: User watchdog unit.
- `rcop-builds.slice`: Cgroup v2 slice for builds.
- `rcop-ai-local.slice`: Cgroup v2 slice for local AI workloads.
- `workstation-containers.slice`: Cgroup v2 slice for container runtimes.
- `packaging/polkit/au.ndx.resource-cop.policy`: Polkit policy for system guard actions.

<!-- ndx-ste-mode: procedure -->
1. Preview planned writes and `systemctl` actions without changing files:
   ```sh
   rcop install-system --dry-run --json
   ```
2. Install system units, slices, Polkit policy, and default configuration:
   ```sh
   sudo rcop install-system --json
   ```
3. Remove installed units and configuration:
   ```sh
   rcop uninstall-system --dry-run --json
   sudo rcop uninstall-system --json
   ```

> [!NOTE]
> The `--root <PATH>` flag targets an alternate root prefix for staged tests.

<!-- ndx-ste-mode: description -->
## Daemon Flags (`resource-copd`)

| Flag | Default | Purpose |
| --- | --- | --- |
| `--config <PATH>` | Default path | Explicit TOML configuration file |
| `--socket <PATH>` | `$XDG_RUNTIME_DIR/resource-cop/daemon.sock` | Unix domain socket path |
| `--incidents-dir <PATH>` | `$XDG_STATE_HOME/resource-cop/incidents` | Directory for snapshots and `history-v1.ring` |
| `--watch-cgroup <PATH>` | None | Specific cgroup v2 directory to monitor |
| `--disable-governor` | Off | Record telemetry without freezing or killing |
| `--thaw-cooldown-ms <MS>` | `30000` | Auto-thaw cooldown in milliseconds |
| `--l2-psi-some <PCT>` | `20.0` | L2 PSI `some` avg10 threshold |

<!-- ndx-ste-mode: procedure -->
## Make Sure the Installation Works

1. Run these commands to inspect versions, daemon health, and system drift:
   ```sh
   rcop version --json
   rcop ping --json
   rcop status --json
   rcop audit --dry-run --json
   ```
2. Review the output from `rcop audit --dry-run --json` before you run `--fix`.
