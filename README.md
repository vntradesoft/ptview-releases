# PtView Workstation — Official Releases

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6)](https://github.com/vntradesoft/ptview-releases/releases)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](https://dotnet.microsoft.com/)
[![Docs](https://img.shields.io/badge/Docs-PTView%20Portal-2962FF)](https://docs.ptview.app/)

Official distribution repository for **PtView Workstation** — a native `.NET 10` Windows desktop cryptocurrency charting, orderflow, derivatives, research, paper trading, and 24/7 bot execution workstation featuring a 60 FPS `DrawingVisual` WPF chart engine, flexible **1–16 multi-chart grids**, **Footprint & TPO Market Profile Orderflow**, **Derivatives Market Pulse & Funding Matrix**, dynamic multi-exchange real-time WebSocket streaming across a **29-exchange** `CryptoClients.Net` engine, **Crypto Screener & Market Heatmap**, **Volume Profile & Bar Replay**, **Paper Trading & Prop-Firm Challenge**, **Strategy Lab v2 & 24/7 Bot Console**, an integrated **ReAct AI Copilot & MCP Server (162 canonical tools)**, and isolated out-of-process plugins (`PTView.SDK v0.4.0`).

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

## 100% Free Full-Featured Desktop Workstation

**PtView Workstation** ships as a **100% free, full-featured Windows desktop application** with zero paywalls, zero credit card requirements, and zero account login required:
- Unlimited workspace tabs, flexible **1–16 multi-chart grids**, **Footprint & TPO Orderflow**, **CVD & DOM Liquidity Walls**, **Derivatives Market Pulse & Funding Matrix**, unlimited indicators, and 50,000+ historical bars per timeframe.
- Full **Crypto Screener & Market Heatmap**, **Volume Profile (`FRVP`/`VRVP`/`SVP` + True-Tick/Delta)**, **Anchored VWAP & Drawing Alerts**, **Long/Short Position (`R:R`)**, and zero-lookahead **Bar Replay**.
- Full **Paper Trading & Prop-Firm Challenge**, **Strategy Lab v2** (Portfolio Backtest, 2D Grid Optimizer, Walk-Forward, Monte Carlo), and **24/7 Multi-Bot Console**.
- External `PTView.SDK v0.4.0` C# plugins, Breaking News AI, and the complete **ReAct AI Copilot & 162 MCP tools** suite.

See the **[Release Channels & Packages Guide](https://docs.ptview.app/editions-and-channels)** for package details and update channel options.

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

