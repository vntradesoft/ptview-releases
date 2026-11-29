# PtView Workstation — Official Releases

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6)](https://github.com/vntradesoft/ptview-releases/releases)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](https://dotnet.microsoft.com/)
[![Docs](https://img.shields.io/badge/Docs-PTView%20Portal-2962FF)](https://docs.ptview.app/)

Official distribution repository for **PtView Workstation** — a native `.NET 10` Windows desktop cryptocurrency charting, research, paper trading, and 24/7 bot execution workstation featuring a 60 FPS `DrawingVisual` WPF chart engine, dynamic multi-exchange real-time WebSocket streaming across a **29-exchange** `CryptoClients.Net` engine, **Crypto Screener & Market Heatmap**, **Volume Profile & Bar Replay**, **Paper Trading & Prop-Firm Challenge**, **Strategy Lab v2 & 24/7 Bot Console**, an integrated **ReAct AI Copilot & MCP Server (134 canonical tools)**, and isolated out-of-process plugins (`PTView.SDK v0.3.0`).

---

## Download & Installation

Visit the **[Releases](https://github.com/vntradesoft/ptview-releases/releases)** page and choose your preferred distribution package:

| Package | Description | Recommended For |
|---|---|---|
| **`PTViewWorkstation-win-Setup.exe`** | One-click user-scope Windows installer (`%LocalAppData%\PTViewWorkstation`, no Administrator rights required) with Desktop/Start Menu shortcuts, bundled `PTView.PluginWorker.exe`, `PTView.ExecutionWorker.exe`, and `PTView.Mcp.exe`, and **Velopack background delta auto-updates**. | **Most Users (Recommended)** |
| **`PTViewWorkstation-win-Portable.zip`** | Self-contained portable archive (includes Desktop, PluginWorker, ExecutionWorker CLI, and Stdio MCP server). Extract anywhere and launch `PTView.Desktop.exe`. | USB drives, sandboxed or restricted environments |
| **`checksums-sha256.txt`** | SHA-256 verification hashes for every release artifact. | Integrity verification |

### System Requirements
- **OS**: Windows 10 (version 1809 or later) / Windows 11 — **64-bit (`win-x64`)**
- **Runtime**: Self-contained (`.NET 10` Desktop Runtime is bundled inside the installer and portable package)
- **Network**: Internet connection for live exchange WebSocket/REST streams and optional AI Copilot providers

---

## Editions: Community vs. Pro (Unified Binary)

PTView ships as a **single unified binary** — no separate downloads or reinstalls are needed to upgrade:
- **28-Day Complimentary Pro Trial**: Automatically activated on first launch — unlimited indicators, 4-chart grid layouts, full **Crypto Screener & Market Heatmap**, **Volume Profile (`FRVP`/`VRVP`/`SVP`)**, **Bar Replay**, **Paper Trading & Prop-Firm Challenge**, **Strategy Lab v2 & 24/7 Multi-Bot Console**, external `PTView.SDK` plugins, full ReAct AI Copilot & **134 MCP tools**, and 50,000+ historical bars.
- **Community Edition (Free Forever)**: Up to 2 concurrent charts per grid, up to 5 active indicators per chart, real-time multi-exchange feeds (29-exchange engine governed per region), Personal Watchlist, built-in drawing & Long/Short Position tools, starter Bar Replay & Paper Trading quotas, and Crypto Screener/Heatmap basics.

See the **[Editions & Update Channels Guide](https://docs.ptview.app/editions-and-channels)** for full comparison details.

---

## Release Channels (`Stable` vs. `Beta`)

- **Stable Channel** (`vX.Y.Z`): Production-vetted releases recommended for daily live trading.
- **Beta Channel** (`vX.Y.Z-beta.N`): Early-access pre-releases featuring new UI workflows, AI Copilot / MCP enhancements, and experimental indicators.

To switch channels inside the app: **Settings (`Ctrl+P` / `F2`) -> Updates -> Select Channel (`Stable` / `Beta`) -> Check for Updates**.

---

## Checksum Verification (PowerShell)

Verify downloaded artifacts against `checksums-sha256.txt` before installing:

```powershell
Get-FileHash .\PTViewWorkstation-win-Setup.exe -Algorithm SHA256
```

---

## Ecosystem Links

- **Official Documentation & Release Notes**: [docs.ptview.app](https://docs.ptview.app/)
- **Indicator & Plugin SDK (`PTView.SDK`)**: [github.com/vntradesoft/ptview-sdk](https://github.com/vntradesoft/ptview-sdk)
- **Bug Reports & Feature Requests**: [Issues](https://github.com/vntradesoft/ptview-releases/issues)

---

## License & Third-Party Notices

Copyright (c) 2026 PtView. All rights reserved.

Application binaries are licensed under the PtView End-User License Agreement (EULA) presented on first launch. Open-source component notices are included in `ThirdPartyNotices.txt` inside the distribution package.

