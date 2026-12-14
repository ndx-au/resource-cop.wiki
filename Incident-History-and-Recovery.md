# Incident History and Recovery

When a workstation freezes or resets hard, volatile in-memory ring buffers are lost. `resource-copd` writes a bounded, checksummed Linux observation journal so you can inspect what happened **before** a reboot—even when the daemon is not currently running.

## Observation-Only Mode

To collect telemetry and proposed containment actions without automatically throttling, freezing, or killing any processes:

```sh
resource-copd --disable-governor --incidents-dir "$HOME/.local/state/resource-cop/incidents"
```

Default `--incidents-dir` resolution order:
1. `$XDG_STATE_HOME/resource-cop/incidents`
2. `$HOME/.local/state/resource-cop/incidents`
3. System state directory when neither is set

Read the journal as the same user that owns the daemon.

## Querying History After a Reset

```sh
# Latest 10 observation or action records (newest first)
rcop incidents --history --last 10

# Records from the most recent prior boot ID (useful right after a crash/reset)
rcop incidents --previous-boot --last 20 --json

# Live daemon status, including evidence.samples, saved, and dropped counts
rcop status --json
```

> [!NOTE]
> `rcop incidents --history` and `--previous-boot` read `history-v1.ring` directly from disk; no running daemon is required. Plain `rcop incidents` (without `--history` / `--previous-boot`) reads legacy containment snapshots.

## How `history-v1.ring` Works

- **Fixed size:** Up to **256** records of **4 KiB** each (`1 MiB` total), separate from the 512 KiB volatile emergency ring.
- **Integrity:** Each slot includes a version marker, space-padded JSON, and an 8-byte FNV-1a checksum. Recovery ignores torn records and orders entries by monotonic sequence number across clock jumps.
- **Retention:** At the idle 15-second cadence, 256 slots hold roughly 64 minutes; PSI transitions and actions sample faster and shorten wall-clock retention.
- **Sync window:** Each journal write requests a data sync, but a sudden reset can still lose the interval since the last completed sync (up to 1 in-flight + 8 queued events). Check `evidence.samples`, `saved`, and `dropped` in `rcop status --json`.

## Interpreting Frame Data

- **`frame.workloads`:** Descends through systemd slices and user managers (up to 256 groups), retaining the top 8 ranked by I/O byte deltas then resident cgroup memory. Nested helpers are counted once under their owning scope/service.
- **Privacy:** Process arguments and environment variables are omitted. Long identifiers fall back to a cgroup inode.
- **`null` vs. `0`:** JSON `null` means unavailable (including the very first delta and counter resets); `0` is a measured zero.
- **Stale/truncated frames:** Intervals over 30 seconds mark a frame stale; truncated frames may omit some workloads.
- **Onset flag:** The worker flags onset at `>= 80%` memory usage or `>= 5%` PSI `avg10` memory or I/O stall.
