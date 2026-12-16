<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Build Admission and Storage Hygiene

`resource-cop` protects dedicated build volumes, `/` headroom, and `tmpfs` space.
It also defers new launches during sustained storage I/O stalls.

<!-- ndx-ste-mode: procedure -->
## Admit a Build on a Dedicated Volume

On Linux, reserve peak bytes on a required volume across cooperating clients.

1. Preview headroom.

```sh
rcop budget --kind build --destination "$BUILD" --required-mount "$VOLUME" --expected-bytes 2G --json
```

2. Launch with a lease.

```sh
rcop run --profile rust-build --wait-lease \
  --destination "$BUILD" --required-mount "$VOLUME" --expected-bytes 2G \
  -- cargo build
```

<!-- ndx-ste-mode: description -->
Volume admission uses three rules.

- **Mount checks:** The client inspects `--required-mount` (device and mount ID) and protects a 1 GiB reserve on `/`.
- **Reservations:** `resource-copd` tracks byte reservations across cooperating clients. It fails closed when offline.
- **Job isolation:** Each run gets a mode-`0700` `rcop-job-<uuid>` directory with `RCOP_SCRATCH`, `TMPDIR`, `CARGO_TARGET_DIR`, and `GOCACHE`.

## Sustained I/O Pressure Deferral

`resource-copd` defers new builds during sustained storage stalls even when RAM is free.
It also defers disk scans.

- **Entry:** 1 continuous second with I/O PSI `some avg10 >= 15%` and at least 2 in-flight requests on one device.
- **Release:** 1 continuous second at `<= 5%` I/O PSI `some`, `< 2` in-flight requests, or missing data.
- **No false containment:** I/O pressure alone never triggers memory throttling, freezing, or kills.
- **Retry guidance:** Deferred `rcop budget --json` calls return `io.reason`, `io.retry_ms`, and queue depth.

<!-- ndx-ste-mode: procedure -->
## Storage Scanning and Cleanup

1. Scan reclaimable caches, RAM-backed mounts, dev artifacts, Docker, and journald.
   ```sh
   rcop disk scan --json
   rcop disk inventory --destination "$BUILD" --json
   ```
2. Preview safe cleanup before you delete files.
   ```sh
   rcop clean --dry-run --json
   ```
3. If the preview is safe, delete allowlisted unopened targets.
   ```sh
   rcop clean --allowlist-only --yes --json
   ```

> [!CAUTION]
> Run `rcop clean --dry-run --json` before you pass `--yes` with custom `--cache-root` or `--dev-root` paths.
> Deleting files without preview can remove artifacts you wanted to keep.

<!-- ndx-ste-mode: description -->
`rcop clean` skips any file with an open file descriptor or an unsafe symlink.
`rcop disk inventory` inspects completed Cargo job outputs (`target/{debug,release}/deps`) and is advisory only.
