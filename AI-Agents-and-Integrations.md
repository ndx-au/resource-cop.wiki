<!-- ndx-ste-mode: description -->
# AI Agents and Integrations

`resource-cop` is built for multi-agent coding sessions where several agents and MCP servers share one host.

<!-- ndx-ste-mode: procedure -->
## 1. Bundled Agent Skill (`rcop skill install`)

Install `skills/resource-cop/SKILL.md` so AI agents use `rcop budget`, leases, and `rcop run`.

1. Install into a harness.

```sh
rcop skill install --target agents --json
```

2. Install into a directory.

```sh
rcop skill install --dir /path/to/skills --json
```

<!-- ndx-ste-mode: description -->
## 2. Thin MCP Server (`rcop mcp`)

`rcop mcp` runs a stdio JSON-RPC 2.0 MCP server.
It exposes five tools.

| MCP Tool | Purpose |
| --- | --- |
| `get_budget` | Inspect RAM, disk, and I/O headroom. |
| `acquire_lease` | Acquire a concurrency lease for a slot. |
| `release_lease` | Release an active lease by ID. |
| `scan_disk` | Scan reclaimable caches and dev artifacts. |
| `audit_system` | Run a read-only drift audit. |

## 3. Optional Startup Capacity Coordination (`startup-v1`)

Linux service managers such as [Sleepi](https://github.com/ndx-au/sleepi) can coordinate cold starts through `startup_lease` on `$XDG_RUNTIME_DIR/resource-cop/daemon.sock`.
See `docs/contracts/startup-v1.json` for the JSON-RPC 2.0 schema.

Contract rules:

- **Admission only:** Resource Cop decides whether RAM, disk, and I/O headroom allow a start (`begin`, `acquire`, `release`).
- **Consumer ownership:** The service manager owns readiness, retries, and shutdown.
- **Fail-closed:** On socket failure, timeout, or malformed reply, the consumer defers startup.
- **No provider shutdown:** Resource pressure never authorizes stopping a running service.

> [!NOTE]
> Simulated consumers passed `python3 scripts/p12-startup.py`.
> Live pairing with Sleepi remains an open gate pending M4 qualification.
