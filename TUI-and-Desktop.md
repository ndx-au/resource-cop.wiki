<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# TUI and Desktop

## Emergency TUI (`rcop tui`)

`rcop tui` runs in any TTY or SSH session (`< 5 MiB` RSS) with a 1000 ms default poll interval (`--interval-ms`).

Keybindings for `rcop tui`.

- `Up` / `k` and `Down` / `j`: Move selection.
- `Tab`: Switch focus.
- `f`: Freeze selected target.
- `t`: Thaw selected target.
- `r`: Refresh.
- `q`, `Esc`, and `Ctrl+C`: Quit.

## Systray and On-Demand UI

`resource-cop` includes two optional desktop binaries.
Both need a graphical session.

- **`resource-cop-tray` (`< 6 MiB` RSS):** Shows a D-Bus StatusNotifierItem icon (Green, Amber, or Red) and offers an **Open in TMOG** handoff.
- **`resource-cop-ui` (`0 MiB` closed):** An `egui` native control panel launched on demand from the tray. Closing the window exits the process.

The NDU suite installer does not auto-start `resource-cop-tray` or `resource-cop-ui`. Launch them on demand.
