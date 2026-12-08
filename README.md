# Coredumps Inspector

**Expose. Explore. Explain.**

Coredumps Inspector is a read-only inspector for coredump records visible through `systemd-coredump` / `coredumpctl`.

Current release: **0.0.9**

Repository: <https://github.com/linspectacles/coredumps-inspector>

<p align="center">
  <a href="https://github.com/linspectacles/linspectacles/blob/main/screenshots/applets/coredumps-inspector.png">
    <img
      src="https://raw.githubusercontent.com/linspectacles/linspectacles/main/screenshots/applets/coredumps-inspector.png"
      alt="Coredumps Inspector screenshot"
      width="900"
    >
  </a>
</p>

## Overview

Coredumps Inspector answers a focused question: **what coredump records are visible to the current user, and what metadata does systemd report for each record?**

Coredumps Inspector is inspired in part by the crash-diagnostics role of **Microsoft Sysinternals ProcDump**, but its scope is intentionally different: LinSpectacles does **not create dumps** here; it only inspects coredump records already managed by `systemd-coredump`.

The applet reports information available from its documented Linux sources. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

## Highlights

- Machine-readable inventory from `coredumpctl --no-pager --json=short --reverse list`.
- Normalized presentation fields include time, PID, UID, GID, signal, core-file state, executable and size where reported.
- Compatibility handling recognizes corresponding `COREDUMP_*` journal-field names when encountered.
- Metadata Details retains the normalised inventory fields plus every key/value returned in the record's JSON object.
- Records are not assumed to belong to the current boot.

## Data sources and acquisition

- `coredumpctl --no-pager --json=short --reverse list`.
- Journal visibility as granted to the current user through `coredumpctl`.

## Interface

Coredumps Inspector follows the LinSpectacles inventory + **Metadata Details** pattern where applicable: an acquired inventory remains separate from the details for the selected record, and search/filter controls operate on the data the applet has actually collected.

**Options** provides **Appearance**, **Sources**, **Export**, and **About**.

## Read-only and scope boundaries

The applet does not retrieve or modify the core image, delete coredumps, invoke a debugger, create dumps or change `systemd-coredump` configuration. Visibility is limited to records the current user is allowed to see.

## Useful keyboard shortcuts

| Command | Shortcut |
| --- | --- |
| Show / hide Metadata Details | `F3` |
| Toggle Horizontal / Vertical details | `Ctrl+L` |
| Refresh inventory | `Shift+F5` |
| Options | `Ctrl+/` |

## Running from source

The supplied source is directly runnable on Linux. The Python-side requirements are:

- Python 3.
- PyQt6 for the graphical interface.

Create a local virtual environment if you do not already have the required Python packages in the environment you want to use:

The standalone launcher imports the `linspectacles_coredumps_inspector` package. If your extracted source folder has a different name (for example, `coredumps-inspector-main` after downloading from GitHub), rename it to `linspectacles_coredumps_inspector` first. Run the following commands from its parent directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6
python3 linspectacles_coredumps_inspector/standalone.py
```

## LinSpectacles Hub

This applet can run independently, but it can also be installed and used inside **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)**.

LinSpectacles Hub is the optional workbench for the LinSpectacles applet family. It provides shared applet discovery, navigation and management while each inspector remains independently runnable.

To install a portable or user applet through the Hub, open **Configuration... → Applets** and add the applet ZIP. Once discovered, the applet can be enabled and opened from the Hub navigation.

System-installed applets are discovered by the Hub from its system applet store and remain managed by the system package manager.

## Source layout and LinSpectacles integration

The applet source is contained in:

```text
linspectacles_coredumps_inspector/
├── __init__.py
├── applet.json
├── LICENSE
├── README.md
├── standalone.py
└── coredumps_inspector/
    ├── __init__.py
    ├── _support.py
    ├── applet.py
    └── icon.png
```

`applet.json` defines the applet's LinSpectacles identity and integration metadata. `standalone.py` provides direct standalone launching, while the applet entrypoint allows the same inspector to run inside LinSpectacles Hub.

## Configuration

The applet saves Metadata Details layout and Metadata Details visibility.

Persisted UI state does not grant the applet permission to modify the inspected Linux subsystem.

## License

GNU General Public License v3.0 or later. See [`LICENSE`](LICENSE).

## Links

- LinSpectacles organisation: <https://github.com/linspectacles/>
- LinSpectacles Hub: <https://github.com/linspectacles/linspectacles-hub>
- LinSpectacles Fedora COPR: <https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles/>
- Repository: <https://github.com/linspectacles/coredumps-inspector>
- Issues: <https://github.com/linspectacles/coredumps-inspector/issues>

<p align="center">
  <a href="https://github.com/linspectacles/coredumps-inspector">
    <img
      src="coredumps_inspector/icon.png"
      alt="Coredumps Inspector"
      width="256"
    >
  </a>
</p>
