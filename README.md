# 🔒 RobRun-TelemetryBlockerGuard

<div align="center">

### A C++20 Windows 10 & 11 telemetry service disabler, Advertising ID resetter, and local privacy policy guard with instant rollback.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-TelemetryBlockerGuard" src="https://i.postimg.cc/j5sRpJh5/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-TelemetryGuard.zip">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./button2.svg">
      <img src="./button2.svg" alt="Download RobRun-TelemetryGuard" width="340">
    </picture>
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-TelemetryGuard.zip"><b>Direct Download: RobRun-TelemetryGuard.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Stop Windows background telemetry collectors from logging app launches, crash reports, and device activity.** Configures official Group Policy keys, stops `DiagTrack`, resets Advertising IDs, and keeps a 1-click restore snapshot.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Windows Updates can occasionally re-enable `DiagTrack`.** Re-run `RobRun-TelemetryGuard.exe` after major cumulative updates to verify all privacy policies remain locked.

## Quick start

1. **Grab** the newest `RobRun-TelemetryGuard.zip` from [Releases](../../releases/latest/download/RobRun-TelemetryGuard.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-TelemetryGuard`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Launch** `RobRun-TelemetryGuard.exe`.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-TelemetryGuard.exe`.

```text
RobRun-TelemetryBlockerGuard/
├── RobRun-TelemetryGuard.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── privacy.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/privacy.toml`:

```toml
[telemetry]
disable_diagtrack = true
disable_ceip      = true
disable_wer       = true

[identity]
reset_ad_id       = true
clear_activity    = true

[network]
block_telemetry_hosts = true
flush_dns_cache       = true

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-TelemetryGuard.zip`) before running `RobRun-TelemetryGuard.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-TelemetryGuard.exe` and apply your `config/profiles/privacy.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-TelemetryGuard.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    GPO[Group Policy & Registry] --> SVC[DiagTrack / CEIP Service Control]
    SVC --> IDS[Advertising ID & Activity Reset]
    IDS --> HST[Hosts Telemetry Block Profile]
    HST --> DNS[Windows DNS Cache Flush]
    DNS --> AUD[Privacy Compliance Score]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 Group Policy & DiagTrack service controller
- [x] RobRun `privacy.toml` hardened telemetry profile
- [x] Windows Advertising ID & Activity History reset
- [x] 1-click restore to stock Windows telemetry settings
- [ ] Scheduled post-Windows-Update policy verification
- [ ] NVIDIA / AMD driver telemetry task cleaner

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-priv-v1.3`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/privacy.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Windows Privacy & Telemetry Reference](https://learn.microsoft.com/en-us/windows/privacy/)** — Official Group Policy and diagnostic data registry keys

---

**If this project helps you, consider giving it a ⭐**
