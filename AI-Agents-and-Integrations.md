# AI Agents and Integrations

`resource-cop` is built for multi-agent coding environments where several agents and MCP servers share one machine.

## 1. Bundled Agent Skill (`rcop skill install`)

Install the portable `skills/resource-cop/SKILL.md` into your agent harness so coding agents know to check `rcop budget`, acquire leases, and wrap builds in `rcop run`:

```sh
# Install to a specific harness (agents, claude, codex, cursor, gemini, all)
rcop skill install --target agents --json

# Or install to an explicit directory (<DIR>/resource-cop/SKILL.md)
rcop skill install --dir /path/to/skills --json
```

## 2. Thin MCP Server (`rcop mcp`)

`rcop mcp` runs a stdio JSON-RPC 2.0 Model Context Protocol server exposing five tools:

| MCP Tool | Purpose |
| --- | --- |
| `get_budget` | Check RAM/disk/I/O headroom and recommended job count |
| `acquire_lease` | Acquire a concurrency lease for a named slot |
| `release_lease` | Release an active lease by ID |
| `scan_disk` | Scan reclaimable caches and dev artifacts (honors I/O pressure deferral) |
| `audit_system` | Run a read-only OS/toolchain drift audit |

Configure your MCP client to invoke `rcop mcp` over stdio.

## 3. Optional Startup Capacity Coordination (`startup-v1`)

Linux service managers such as [Sleepi](https://github.com/ndx-au/sleepi) can coordinate heavy cold starts through a single local `startup_lease` JSON-RPC 2.0 method on `$XDG_RUNTIME_DIR/resource-cop/daemon.sock` (see `docs/contracts/startup-v1.json`).

Key contract rules:
- **Admission only:** Resource Cop decides whether RAM, disk, and I/O headroom allow a start (`begin` → `acquire` → `release`). The service manager owns readiness, retries, and shutdown.
- **Fail-closed:** On socket failure, timeout, or malformed reply, the consumer defers startup.
- **No provider-driven shutdown:** Resource pressure never authorizes shutting down a running service.

> [!NOTE]
> Simulated consumers verified the `startup-v1` contract via `python3 scripts/p12-startup.py`. Live two-client pairing with Sleepi remains an open integration gate pending M4 field qualification.
