<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Agent Guide

AI coding agents use `rcop` to avoid OOM kills and thrashing during parallel builds.

<!-- ndx-ste-mode: procedure -->
## 1. Install the Bundled Agent Skill

1. Install `skills/resource-cop/SKILL.md` into a harness (`agents`, `claude`, `codex`, `cursor`, `gemini`, or `all`).

```sh
rcop skill install --target agents --json
```

2. Or install into an explicit directory (`<DIR>/resource-cop/SKILL.md`).

```sh
rcop skill install --dir /path/to/skills --json
```

<!-- ndx-ste-mode: description -->
## 2. Use the MCP Server (`rcop mcp`)

`rcop mcp` runs a stdio JSON-RPC 2.0 MCP server with five tools:

| Tool | Purpose |
| --- | --- |
| `get_budget` | Inspect RAM, disk, and I/O headroom. |
| `acquire_lease` | Acquire a concurrency lease for a slot. |
| `release_lease` | Release an active lease by ID. |
| `scan_disk` | Scan reclaimable caches and dev artifacts. |
| `audit_system` | Run a read-only drift audit. |

## 3. Agent Rules

- Always run `rcop budget --need-ram 2G --need-disk 1G --kind build --json` before heavy builds.
- Honor exit codes (`0` allow, `2` constrained, `3` defer and wait `io.retry_ms`, `1` error).
- Wrap heavy builds with `rcop run --profile rust-build --wait-lease -- <cmd>`.
- Never restart `resource-copd` or run `ndx-dev-utils` refreshes during an active observation trial.
