<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Incident History and Recovery

Volatile ring buffers disappear when a workstation freezes or resets.
`resource-copd` writes a bounded, checksummed Linux journal so you can inspect activity after a reboot.

<!-- ndx-ste-mode: procedure -->
## Observation-Only Mode

Run `resource-copd` with `--disable-governor` to record telemetry without automatic throttling, freezing, or kills:

```sh
resource-copd --disable-governor --incidents-dir "$HOME/.local/state/resource-cop/incidents"
```

<!-- ndx-ste-mode: description -->
Default `--incidents-dir` order:

1. `$XDG_STATE_HOME/resource-cop/incidents`.
2. `$HOME/.local/state/resource-cop/incidents`.
3. The system state directory when neither variable is set.

<!-- ndx-ste-mode: procedure -->
## Query History After a Reset

Run `rcop incidents` as the daemon owner (no running daemon is needed):

1. Read the latest 10 observation or action records:
   ```sh
   rcop incidents --history --last 10
   ```
2. Read records from the most recent prior boot ID:
   ```sh
   rcop incidents --previous-boot --last 20 --json
   ```
3. Inspect live daemon counters (`evidence.samples`, `saved`, and `dropped`):
   ```sh
   rcop status --json
   ```

> [!NOTE]
> Plain `rcop incidents` (without `--history` or `--previous-boot`) reads legacy containment snapshots.

<!-- ndx-ste-mode: description -->
## How `history-v1.ring` Works

- **Fixed size:** The ring holds up to 256 records of 4 KiB each (`1 MiB` total).
- **Integrity:** Each slot contains a version marker, space-padded JSON, and an 8-byte FNV-1a checksum.
- **Retention:** At the 15-second idle cadence, 256 slots hold about 64 minutes of history.
- **Sync window:** Each write requests a data sync. A hard reset can lose up to 1 in-flight and 8 queued events.

## Interpreting Frame Data

- **`frame.workloads`:** Ranks up to 8 groups by I/O byte deltas then resident memory, counting nested helpers once.
- **Privacy:** Process arguments and environment variables are omitted, and long names use a cgroup inode.
- **`null` compared with `0`:** JSON `null` means unavailable (first delta or reset), while `0` is a measured zero.
- **Stale frames:** Intervals over 30 seconds mark a frame stale, and truncated frames can omit workloads.
- **Onset flag:** The worker flags onset at `>= 80%` memory usage or `>= 5%` PSI `avg10` stall.
