<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Installation

You can install Resource Cop as part of the NDU suite or build it standalone from source.

<!-- ndx-ste-mode: procedure -->
## NDU Suite Install (`v0.1.0-alpha.3`)

The suite installer requires GitHub CLI (`gh`) with active `ndx-au` membership (`read:org`).

1. Run the reviewed suite installer (`--no-services` skips user units).

```sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh -s -- --no-services
```

2. Answer `y` if unmanaged files exist in `~/.local/bin`, or pass `--replace` noninteractively.
3. For the development installer on `ndx-au/ndu` `main`, use `gh api` instead of `ndx.au`.

<!-- ndx-ste-mode: description -->
Without `--no-services`, the installer enables `ndx-resource-copd.service` (Linux/WSL 2) or `au.ndx.dev-utils.resource-copd` (macOS).
Both run `resource-copd --disable-governor` (observation only).
To uninstall offline while keeping configuration and history, run `~/.local/bin/ndx-dev-utils -rm`.

<!-- ndx-ste-mode: procedure -->
## Standalone Build from Source

On Linux, install a stable Rust toolchain and Cargo first.

1. Build the CLI and daemon binaries.

```sh
cargo build --release --locked -p rcop -p resource-copd
```

2. Build the full workspace if you want `resource-cop-tray` and `resource-cop-ui`.

```sh
cargo build --release --locked --workspace
```

3. Install binaries into `~/.local/bin`.

```sh
install -Dm755 target/release/rcop "$HOME/.local/bin/rcop"
install -Dm755 target/release/resource-copd "$HOME/.local/bin/resource-copd"
```

## System-Wide Linux Units

1. Preview planned writes and `systemctl` actions without changing files.

```sh
rcop install-system --dry-run --json
```

2. Install system units, cgroup slices, Polkit policy, and default configuration.

```sh
sudo rcop install-system --json
```

3. Remove system units and configuration when needed.

```sh
rcop uninstall-system --dry-run --json
sudo rcop uninstall-system --json
```
