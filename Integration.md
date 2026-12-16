<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Integration

## Sleepi Startup Capacity (`startup-v1`)

Linux service managers such as [Sleepi](https://github.com/ndx-au/sleepi/wiki) can coordinate cold starts through `startup_lease` on `$XDG_RUNTIME_DIR/resource-cop/daemon.sock`.
See `docs/contracts/startup-v1.json` for the JSON-RPC 2.0 schema.

Contract rules:

- **Admission only:** Resource Cop decides whether RAM, disk, and I/O headroom allow a start (`begin`, `acquire`, `release`).
- **Consumer ownership:** Sleepi owns readiness, retries, and shutdown.
- **Fail-closed:** On socket failure, timeout, or malformed reply, the consumer defers startup.
- **No provider shutdown:** Resource pressure never authorizes stopping a running service.

> [!NOTE]
> Simulated consumers passed `python3 scripts/p12-startup.py`.
> Live pairing with Sleepi remains open (`#69`) pending M4 field qualification.

## Ops Man Passive Reads

[Ops Man](https://github.com/ndx-au/ops-man/wiki) reads `rcop incidents --history --last 10 --json` or an operator-published snapshot file (`OPS_MAN_RCOP_SNAPSHOT`).
It avoids `rcop status` and `rcop budget` because those paths can reap expired leases.

---

## Roadmap and Proposed Features (Not in `v0.1.0-alpha.3`)

- **`mesh` / `meshd` v1:** Planned NDU suite telemetry sharing (`--mesh`) is proposed in `ndx-au/ndu` and not released in `v0.1.0-alpha.3`.
- **Public beta qualification:** Seven-day field trial (`#65`) and 24-hour Debian soak (`#64`) remain open before beta sign-off.
