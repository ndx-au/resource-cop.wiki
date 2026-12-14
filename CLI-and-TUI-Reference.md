<!-- ndx-ste-mode: description -->
# CLI and TUI Reference

The `rcop` binary is the primary interface for developers, scripts, and AI agents.
Most subcommands accept `--json` for schema-v1 output and `--socket <PATH>` to override the daemon socket.

## Subcommands

| Command | Purpose |
| --- | --- |
| `rcop ping [--json]` | Ping `resource-copd` |
| `rcop status [--json]` | Query pressure level, headroom, leases, frozen scopes, and top groups |
| `rcop budget [OPTIONS] [--json]` | Run a pre-flight test for RAM, disk, and I/O headroom |
| `rcop run [OPTIONS] -- <CMD...>` | Run a command inside a transient cgroup v2 scope |
| `rcop lease <acquire\|renew\|release\|list>` | Manage concurrency leases |
| `rcop freeze <TARGET> [--json]` | Freeze an unprotected cgroup scope, PID, or process name |
| `rcop thaw <TARGET> [--json]` | Thaw a frozen target |
| `rcop incidents [OPTIONS] [--json]` | View containment snapshots or offline Linux history |
| `rcop processes [OPTIONS] [--json]` | List, group (`signature`, `cgroup`, `mcp`), and `freeze` or `reap` processes |
| `rcop disk <scan\|inventory>` | Scan reclaimable caches or inventory completed build outputs |
| `rcop clean [OPTIONS] [--json]` | Clean allowlisted caches after open-FD and symlink checks |
| `rcop audit [--fix] [--dry-run] [--json]` | Audit OS and toolchain drift (`zram`, `swappiness`, `/tmp`, `oomd`, Cargo, Docker) |
| `rcop tui [--interval-ms 1000]` | Open the Ratatui emergency TUI (`< 5 MiB` RSS) |
| `rcop mcp` | Run the stdio JSON-RPC 2.0 MCP server |
| `rcop skill install [OPTIONS]` | Install the bundled `SKILL.md` for AI agents |
| `rcop install-system` / `uninstall-system` | Manage systemd units, slices, Polkit policy, and default configuration |
| `rcop version [--json]` | Print CLI and IPC schema versions |

## `rcop budget` Exit Codes

| Exit Code | Meaning | Recommended Caller Action |
| --- | --- | --- |
| `0` | `allow` | Proceed and follow `recommended_jobs` and `recommended_memory_max_mib` |
| `2` | `allow_constrained` | Limit parallelism and wrap the command with `rcop run` |
| `3` | `deny` | Defer heavy work and wait for `io.retry_ms` |
| `1` | Error | `resource-copd` is offline or arguments are invalid |

The `rcop budget` command accepts `--need-ram <SIZE>`, `--need-disk <SIZE>`, `--kind <build|test|container>`, `--destination <PATH>`, `--expected-bytes <SIZE>`, and `--required-mount <PATH>`.

## `rcop run` Profiles and Flags

`rcop run` wraps a command in a cgroup v2 scope and sets `CARGO_BUILD_JOBS`, `RAYON_NUM_THREADS`, `GOMAXPROCS`, and `MAKEFLAGS`.

Supported `--profile` values are:
`rust-build`, `node-build`, `python-build`, `go-build`, `jvm-build`, `cpp-build`, `bazel-build`, `ai-local`, `docker-build`, `test`, and `agent-worker`.

Common `rcop run` flags include:

- `--ram <SIZE>`: Override `MemoryMax` (for example `4G` or `512M`).
- `--cpu <PCT>`: Override `CPUQuota` (for example `200%` or `400%`).
- `--wait-lease`: Acquire and hold the matching concurrency lease before launch.
- `--report-json`: Write a schema-v1 JSON report to `stderr`.
- `--destination <PATH>`, `--expected-bytes <SIZE>`, `--required-mount <PATH>`: Admit and isolate storage on a dedicated Linux volume.

<!-- ndx-ste-mode: procedure -->
## `rcop lease`

Use `rcop lease` to coordinate parallel builds on named slots.
The defaults are `--slot build`, `--ttl 15m`, and `--owner rcop-caller`.

```sh
rcop lease acquire --slot build --ttl 15m --owner agent-1 --wait --wait-timeout 30s --json
rcop lease list --json
rcop lease renew --id <LEASE_ID> --ttl 15m --json
rcop lease release --id <LEASE_ID> --json
```

<!-- ndx-ste-mode: description -->
Leases watch the holder `--pid` (defaulting to the parent PID) and expire automatically when that process exits.

## Emergency TUI (`rcop tui`)

| Key | Action |
| --- | --- |
| `Up` / `k`, `Down` / `j` | Move selection |
| `Tab` | Switch focus |
| `f` | Freeze selected target |
| `t` | Thaw selected target |
| `r` | Refresh |
| `q`, `Esc`, `Ctrl+C` | Quit |
