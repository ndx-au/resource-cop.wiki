<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Troubleshooting

## Common Issues

- **`rcop` exits `1` (daemon offline):** Make sure `resource-copd` is running (`systemctl --user status ndx-resource-copd.service` on Linux or `rcop ping --json`).
- **Empty or missing incident history:** Make sure you run `rcop incidents --history` as the daemon owner with the same `--incidents-dir`.
- **`rcop budget` exits `3` (`io.deferred: true`):** Sustained storage I/O stall (`>= 15%` PSI and `>= 2` in-flight requests). Wait `io.retry_ms` before retrying.
- **Broken pipe panic when piping `rcop` to `head`:** `rcop` prints full JSON and exits `0`. Parse JSON directly instead of truncating with `head`.
- **NDU suite install conflict or removal:** Pass `--replace` to back up conflicting binaries. Run `~/.local/bin/ndx-dev-utils -rm` to uninstall offline.

<!-- ndx-ste-mode: procedure -->
## Safe Recovery After a Reset

1. Query the prior boot directly from `history-v1.ring` (no live daemon needed).

```sh
rcop incidents --previous-boot --last 20 --json
```

2. Compare `frame.workloads` I/O and memory deltas and inspect `dropped` counts.

<!-- ndx-ste-mode: description -->
## Open Upstream Qualification Issues

- [`#64`](https://github.com/ndx-au/resource-cop/issues/64): 1-hour idle CPU and 24-hour memory soak on disposable Debian 13.
- [`#65`](https://github.com/ndx-au/resource-cop/issues/65): Seven-day matched field observation trial (`scripts/p11-report.py`).
- [`#69`](https://github.com/ndx-au/resource-cop/issues/69): Optional Sleepi pairing after M4 qualification.
- [`#70`](https://github.com/ndx-au/resource-cop/issues/70): Operator checklist for Debian soak and field trial.
