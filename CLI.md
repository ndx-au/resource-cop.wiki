<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# CLI

The `rcop` binary (`resource-cop` symlink in NDU installs) is the primary interface for humans, scripts, and agents.
Most commands accept `--json` for schema-v1 stdout output and `--socket <PATH>` to override the daemon socket.

## Subcommands

| Command | Purpose |
| --- | --- |
| `rcop ping [--json]` | Ping `resource-copd`. |
| `rcop status [--json]` | Query pressure level, headroom, leases, frozen scopes, and top groups. |
| `rcop budget [OPTIONS] [--json]` | Run a pre-flight test for RAM, disk, and I/O headroom. |
| `rcop run [OPTIONS] -- <CMD...>` | Run a command inside a transient cgroup v2 scope. |
| `rcop lease <acquire\|renew\|release\|list>` | Manage concurrency leases (default `--slot build`, `--ttl 15m`). |
| `rcop freeze <TARGET> [--json]` | Freeze an unprotected cgroup scope, PID, or process name. |
| `rcop thaw <TARGET> [--json]` | Thaw a frozen target. |
| `rcop incidents [OPTIONS] [--json]` | View containment snapshots or offline Linux history. |
| `rcop processes [OPTIONS] [--json]` | List, group (`signature`, `cgroup`, `mcp`), and `freeze` or `reap` processes. |
| `rcop disk <scan\|inventory>` | Scan reclaimable caches or inventory completed build outputs. |
| `rcop clean [OPTIONS] [--json]` | Clean allowlisted caches after open-FD and symlink checks. |
| `rcop audit [--fix] [--dry-run] [--json]` | Audit OS and toolchain drift (`zram`, `swappiness`, `/tmp`, `oomd`, Cargo, Docker). |
| `rcop tui [--interval-ms 1000]` | Open the Ratatui emergency TUI (`< 5 MiB` RSS). |
| `rcop mcp` | Run the stdio JSON-RPC 2.0 MCP server. |
| `rcop skill install [OPTIONS]` | Install the bundled `SKILL.md` for AI agents. |
| `rcop install-system` / `uninstall-system` | Manage systemd units, slices, Polkit policy, and default configuration. |
| `rcop version [--json]` | Print CLI and IPC schema versions. |

## `rcop budget` Exit Codes

| Exit Code | Outcome | Meaning |
| --- | --- | --- |
| `0` | `allow` | Safe to proceed. Honor `recommended_jobs` and `recommended_memory_max_mib`. |
| `2` | `allow_constrained` | Tight headroom. Limit parallelism and wrap with `rcop run`. |
| `3` | `deny` | Memory, PSI, or sustained I/O pressure. Defer and wait for `io.retry_ms`. |
| `1` | Error | `resource-copd` is offline or arguments are invalid (errors on `stderr`). |

## Noninteractive `stdout` and `stderr` Rules

- With `--json`, `rcop` writes one valid JSON object to `stdout` and errors to `stderr`.
- `rcop run --report-json` writes the child command output normally and sends the JSON report to `stderr`.
- `rcop clean` defaults to `--dry-run` and never deletes files unless `--yes` is passed.
