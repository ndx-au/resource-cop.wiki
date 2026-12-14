# CLI and TUI Reference

The `rcop` binary is the primary interface for developers, scripts, and AI coding agents. Most subcommands accept `--json` for schema-v1 structured output and global `--socket <PATH>` to override the daemon Unix socket.

## Subcommands

| Command | Purpose |
| --- | --- |
| `rcop ping [--json]` | Ping `resource-copd` |
| `rcop status [--json]` | Query pressure level, headroom, active leases, frozen scopes, and top memory groups |
| `rcop budget [OPTIONS] [--json]` | Pre-flight admission check for RAM, disk, and I/O headroom |
| `rcop run [OPTIONS] -- <CMD...>` | Execute a command inside an isolated transient cgroup v2 scope |
| `rcop lease <acquire\|renew\|release\|list>` | Manage daemon-backed concurrency leases |
| `rcop freeze <TARGET> [--json]` | Atomically freeze an unprotected cgroup scope, PID, or process name |
| `rcop thaw <TARGET> [--json]` | Thaw a previously frozen target |
| `rcop incidents [OPTIONS] [--json]` | View containment snapshots or offline Linux observation history |
| `rcop processes [OPTIONS] [--json]` | List, group (`signature`, `cgroup`, `mcp`), and optionally `freeze`/`reap` processes |
| `rcop disk <scan\|inventory>` | Scan reclaimable caches or inventory completed private build outputs |
| `rcop clean [OPTIONS] [--json]` | Safely clean allowlisted caches after open-FD and symlink-escape checks |
| `rcop audit [--fix] [--dry-run] [--json]` | Audit OS and toolchain drift (`zram`, `swappiness`, `/tmp`, `oomd`, Cargo, Docker) |
| `rcop tui [--interval-ms 1000]` | Launch the lightweight Ratatui emergency terminal UI (`< 5 MiB` RSS) |
| `rcop mcp` | Run the stdio JSON-RPC 2.0 MCP server |
| `rcop skill install [OPTIONS]` | Install the bundled `SKILL.md` for AI coding agents |
| `rcop install-system` / `uninstall-system` | Manage systemd units, slices, Polkit policy, and default config |
| `rcop version [--json]` | Print CLI and IPC schema versions |

## `rcop budget` Exit Codes

| Exit Code | Meaning | Recommended Caller Action |
| --- | --- | --- |
| `0` | `allow` | Safe to proceed; honor `recommended_jobs` and `recommended_memory_max_mib` |
| `2` | `allow_constrained` | Headroom is tight; cap parallelism and run inside `rcop run` |
| `3` | `deny` | Host is under memory/PSI or sustained I/O pressure; defer and check `io.retry_ms` |
| `1` | Error | `resource-copd` is offline or CLI arguments are invalid |

Key flags for `rcop budget`: `--need-ram <SIZE>`, `--need-disk <SIZE>`, `--kind <build|test|container>`, `--destination <PATH>`, `--expected-bytes <SIZE>`, `--required-mount <PATH>`.

## `rcop run` Profiles and Flags

`rcop run --profile <PROFILE> [OPTIONS] -- <CMD...>` wraps the child command in a transient cgroup v2 scope with profile limits and automatic concurrency environment injection (`CARGO_BUILD_JOBS`, `RAYON_NUM_THREADS`, `GOMAXPROCS`, `MAKEFLAGS`).

Supported `--profile` values:
`rust-build`, `node-build`, `python-build`, `go-build`, `jvm-build`, `cpp-build`, `bazel-build`, `ai-local`, `docker-build`, `test`, `agent-worker`.

Useful options:
- `--ram <SIZE>` — Override `MemoryMax` (e.g. `4G`, `512M`)
- `--cpu <PCT>` — Override `CPUQuota` (e.g. `200%`, `400%`)
- `--wait-lease` — Acquire and hold the matching concurrency lease before launching
- `--report-json` — Emit a schema-v1 JSON telemetry report to `stderr`
- `--destination <PATH>`, `--expected-bytes <SIZE>`, `--required-mount <PATH>` — Admit and isolate build storage on a dedicated Linux volume

## `rcop lease`

Coordinate parallel builds or agents using named semaphore slots (default `--slot build`, `--ttl 15m`, `--owner rcop-caller`):

```sh
rcop lease acquire --slot build --ttl 15m --owner agent-1 --wait --wait-timeout 30s --json
rcop lease list --json
rcop lease renew --id <LEASE_ID> --ttl 15m --json
rcop lease release --id <LEASE_ID> --json
```

Leases monitor the holder `--pid` (defaulting to the parent PID) and are automatically reaped if the holder exits or is killed.

## Emergency TUI (`rcop tui`)

| Key | Action |
| --- | --- |
| `Up` / `k`, `Down` / `j` | Move selection |
| `Tab` | Switch focus |
| `f` | Freeze selected target |
| `t` | Thaw selected target |
| `r` | Refresh |
| `q`, `Esc`, `Ctrl+C` | Quit |
