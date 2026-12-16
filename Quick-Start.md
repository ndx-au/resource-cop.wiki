<!-- ndx-ste-mode: procedure -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Quick Start

Run these commands to test `v0.1.0-alpha.3` in an isolated observation session.

1. Print CLI and IPC schema versions.

```sh
rcop version --json
```

Expected output (`exit 0`):

```json
{"cli_version":"0.1.0","ipc_schema_version":1}
```

2. Start `resource-copd` in observation-only mode (`--disable-governor`).

```sh
resource-copd --disable-governor --socket /tmp/rcop-test.sock --incidents-dir /tmp/rcop-incidents &
```

3. Ping the daemon and inspect live status.

```sh
rcop --socket /tmp/rcop-test.sock ping --json
rcop --socket /tmp/rcop-test.sock status --json
```

Expected `ping` output (`exit 0`):

```json
{"pong":true,"daemon_version":"0.1.0","schema_version":1}
```

4. Run a pre-flight budget test.

```sh
rcop --socket /tmp/rcop-test.sock budget --need-ram 2G --need-disk 1G --kind build --json
```

Expected `decision` fields (`exit 0` when healthy):

```json
{"schema_version":1,"decision":"allow","level":"L0_HEALTHY","recommended_jobs":6}
```

5. Read recorded observation history (works even after the daemon stops).

```sh
rcop incidents --incidents-dir /tmp/rcop-incidents --history --last 5 --json
```
