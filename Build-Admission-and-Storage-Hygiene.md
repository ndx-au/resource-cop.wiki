# Build Admission and Storage Hygiene

`resource-cop` protects both **dedicated build volumes** and **root/`tmpfs` space**, and defers new launches during sustained storage I/O stalls.

## Admitting a Build on a Dedicated Volume

On Linux, you can require that a build's scratch and compiler outputs live on a specific mounted volume and reserve estimated peak space across cooperating clients:

```sh
# 1. Preview without reserving capacity or creating directories
rcop budget --kind build --destination "$BUILD" --required-mount "$VOLUME" --expected-bytes 2G --json

# 2. Launch with lease wait and private job directories
rcop run --profile rust-build --wait-lease \
  --destination "$BUILD" --required-mount "$VOLUME" --expected-bytes 2G \
  -- cargo build
```

How it works:
- **Mount & space checks:** The client resolves the nearest existing directory in its own mount namespace, verifies `--required-mount` identity (device number + Linux mount ID), and checks available space on both the destination and `/` (protecting a 1 GiB root reserve).
- **Cooperative reservations:** Reservations are tracked by `resource-copd` across cooperating clients on the same filesystem. Missing estimates, missing mounts, or offline/legacy providers fail closed for opted-in launches.
- **Private job isolation:** Each admitted run gets a mode-`0700` `rcop-job-<uuid>` directory with `RCOP_SCRATCH`, `TMPDIR`, `TMP`, `TEMP`, `GOTMPDIR`, `CARGO_TARGET_DIR`, `CARGO_BUILD_TARGET_DIR`, `CARGO_BUILD_BUILD_DIR`, `GOCACHE`, `TEST_TMPDIR`, `CARGO_TARGET_TMPDIR`, and `RCOP_TEST_OUTPUT_DIR` set. Outputs remain after exit.

## Sustained I/O Pressure Deferral

Even when RAM is plentiful, `resource-copd` defers new builds or disk scans during sustained storage stalls:

- **Entry:** 1 continuous second of both I/O PSI `some avg10 >= 15%` and at least `2` in-flight requests on a single device in `/proc/diskstats`.
- **Release:** 1 continuous second at `<= 5%` I/O PSI `some`, `< 2` in-flight requests, or missing corroboration.
- **No false containment:** I/O pressure alone **never** triggers memory throttling, freezing, or kills.
- **Retry guidance:** When deferred, `rcop budget --json` returns an `io` object with `reason`, `retry_ms`, and queue depth. Clients can retry after `retry_ms` (queued tickets use 250 ms pacing).

## Storage Scanning and Open-FD-Safe Cleanup

Inspect reclaimable caches, RAM-backed mounts (`/tmp`, `/dev/shm`), dev artifacts, Docker, and journald:

```sh
rcop disk scan --json
rcop disk inventory --destination "$BUILD" --json
```

- `rcop disk inventory` inspects completed private Cargo job outputs (`target/{debug,release}/deps` `.rmeta`, `.rlib`, `.o`) that have no open file descriptor and no worktree ancestor. It is advisory only.
- `rcop clean` defaults to `--dry-run` (report-only). Passing `--yes` deletes only allowlisted regenerable targets that pass both **open-FD verification** (never deleting a file held open by any process) and **symlink-escape checks**.

```sh
# Preview safe cleanup
rcop clean --dry-run --json

# Execute verified-safe cleanup on allowlisted targets
rcop clean --allowlist-only --yes --json
```

> [!CAUTION]
> Always run `rcop clean --dry-run --json` first when adding custom `--cache-root` or `--dev-root` paths.
