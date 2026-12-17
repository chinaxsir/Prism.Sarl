<div align="center">

# 🌐 Prism User Guide

 | **English** |[简体中文](./README_CN.md)|

**Covering installation, node management, smart routing, real-time dual-track traffic monitoring, private LAN interconnection, modular extensions, and diagnostics.**  
*Manage your network routing efficiently and compliantly across desktop and mobile devices.*

`Unified Cross-Platform` · `Granular Routing` · `Dual-Track Waveform` · `Go AIM Optimization` · `Go Lan Private LAN` · `Go Cus Modules`

</div>

---

<details>
<summary><b>📑 Expand Full Table of Contents (15 Chapters)</b></summary>

- [01. Product Overview](#01-product-overview)
  - [1.1 Core Capabilities](#11-core-capabilities)
  - [1.2 Five-Page Navigation](#12-five-page-navigation)
  - [1.3 Supported Platforms & Edition Comparison](#13-supported-platforms--edition-comparison)
- [02. Installation & Quick Start](#02-installation--quick-start)
  - [2.1 Download & Installation](#21-download--installation)
  - [2.2 3-Minute Quick Start](#22-3-minute-quick-start)
  - [2.3 Connection Status](#23-connection-status)
  - [2.4 Desktop vs. Mobile Differences](#24-desktop-vs-mobile-differences)
- [03. Dashboard & Traffic Monitoring](#03-dashboard--traffic-monitoring)
  - [3.1 Outbound Modes (Instant Effect)](#31-outbound-modes-instant-effect)
  - [3.2 Active Node & Today's Traffic](#32-active-node--todays-traffic)
  - [3.3 Real-Time Speed & Dual-Track Waveform](#33-real-time-speed--dual-track-waveform)
  - [3.4 Pro Engine Quick Cards](#34-pro-engine-quick-cards)
- [04. Proxy Center](#04-proxy-center)
  - [4.1 Nodes: Search, AIM Check & Latency Test](#41-nodes-search-aim-check--latency-test)
  - [4.2 Latency Colors, Filtering & Sorting](#42-latency-colors-filtering--sorting)
  - [4.3 AIM Check Detail Dialog (Multilingual)](#43-aim-check-detail-dialog-multilingual)
  - [4.4 Connections (Pro)](#44-connections-pro)
  - [4.5 Rules (Pro)](#45-rules-pro)
- [05. Subscriptions & Node Import](#05-subscriptions--node-import)
  - [5.1 Three Import Methods](#51-three-import-methods)
  - [5.2 Subscription Card Management](#52-subscription-card-management)
  - [5.3 Supported Standard Protocols](#53-supported-standard-protocols)
- [06. Traffic Analytics](#06-traffic-analytics)
- [07. System Settings](#07-system-settings)
  - [7.1 Appearance & Language](#71-appearance--language)
  - [7.2 Inbound Mode (Desktop) & Local Ports](#72-inbound-mode-desktop--local-ports)
  - [7.3 Advanced Options & About](#73-advanced-options--about)
- [08. Prism Pro Licensing](#08-prism-pro-licensing)
  - [8.1 License Types](#81-license-types)
  - [8.2 Activation Steps](#82-activation-steps)
  - [8.3 Real-Time Device Sync & Deactivation](#83-real-time-device-sync--deactivation)
  - [8.4 Troubleshooting License Messages](#84-troubleshooting-license-messages)
- [09. Go AIM Smart Optimization](#09-go-aim-smart-optimization)
  - [9.1 Setup & Real-Time Dashboard](#91-setup--real-time-dashboard)
  - [9.2 Five-Level Badges & Report Export](#92-five-level-badges--report-export)
  - [9.3 Auto-Selection vs. Manual Lock](#93-auto-selection-vs-manual-lock)
- [10. Go Lan Private LAN](#10-go-lan-private-lan)
  - [10.1 Multi-Profile Blank Isolation](#101-multi-profile-blank-isolation)
  - [10.2 Two Connection Methods](#102-two-connection-methods)
  - [10.3 On-Demand Direct & Connectivity Check](#103-on-demand-direct--connectivity-check)
- [11. Go Cus Module Extensions](#11-go-cus-module-extensions)
  - [11.1 Module Import & Management](#111-module-import--management)
  - [11.2 Scripting & HTTPS Debugging (MitM)](#112-scripting--https-debugging-mitm)
- [12. Logs & Diagnostics](#12-logs--diagnostics)
  - [12.1 Seven Independent Categories](#121-seven-independent-categories)
  - [12.2 Auto-Rotation & One-Click Export](#122-auto-rotation--one-click-export)
- [13. FAQ](#13-faq)
- [14. Security, Privacy & Compliance](#14-security-privacy--compliance)
- [15. Glossary & Appendix](#15-glossary--appendix)

</details>

---

## 01. Product Overview

**Prism** is a multi-platform network routing management and link quality diagnostics client. It unifies node management, rule-based routing, traffic analytics, and private LAN interconnection into five intuitive pages, while offering three Pro engines (**Go AIM**, **Go Lan**, **Go Cus**) for advanced users.

> [!IMPORTANT]
> **Important Positioning Notice**  
> Prism is strictly a local network configuration and routing tool. It **does not provide, bundle, or sell any proxy nodes, servers, or content services**. Please use only network configurations and private LAN resources that you legally own or are authorized to access.

### 1.1 Core Capabilities

- **One-Tap Cross-Platform Experience**: System Proxy & TUN on desktop; smooth system network extensions on mobile. Instant Dark/Light theme and English/Chinese switching.
- **Precision Routing**: Custom rules, module rules, built-in base rules, and subscription rules work together by priority with Direct, Proxy, and Reject policies.
- **Full Observability**: Dual-track real-time speed waveforms, cross-network smooth daily traffic, active connection tracking, Top Domain/IP rankings, and 7-category logs.
- **Three Pro Engines**: `Go AIM` smart link optimization, `Go Lan` multi-profile private LAN tunneling, and `Go Cus` modular rule/debug extensions.

### 1.2 Five-Page Navigation

| Page | Core Features | Common Actions |
| :--- | :--- | :--- |
| **Dashboard** | Outbound mode, connect toggle, active node, daily traffic, dual-track waveform, Pro cards | Start/stop, quick switch node, view waveforms |
| **Proxy Center** | 4 tabs: Nodes, Connections, Rules, Go Cus | Speed test, AIM check & details, manage connections/rules |
| **Subscriptions** | Subscription URLs, QR scan, manual nodes, usage/expiry info | Add config, update all, toggle, rename, delete |
| **Analytics** | Routing ratio, Top Domain/IP, rule types, rule hit ranking | Inspect traffic, add rules from rankings |
| **Settings** | Theme & language, inbound mode, ports, Go Lan, advanced, logs, license & help | Switch language, configure ports, manage Pro, export logs |

### 1.3 Supported Platforms & Edition Comparison

#### Supported Platforms

| Platform | Requirements & Notes |
| :--- | :--- |
| **macOS** | Supports Apple Silicon & Intel. If prompted on first launch, allow it in `System Settings → Privacy & Security`. |
| **iOS / iPadOS** | Adaptive UI for iPhone & iPad. Install via official channels and approve the Network Extension prompt. |
| **Android** | Android 7.0+ (`arm64`). Approve VPN permission on first connect and disable aggressive battery optimization. |

> [!NOTE]
> A Windows desktop edition is planned for a future release. Follow official channels for updates.

#### Free vs. Prism Pro

| Feature | Free | Prism Pro |
| :--- | :---: | :---: |
| **Subscription Sources** | 1 source | Multiple sources + cloud sync |
| **Node Browse, Test & Switch** | ✅ Yes | ✅ Yes |
| **Dual-Track Waveform, Analytics & Logs** | ✅ Yes | ✅ Yes |
| **Desktop System Proxy** | ✅ Yes | ✅ Yes |
| **Desktop TUN Virtual NIC** | ❌ No | ✅ Yes |
| **Connections Manager & Custom Rules** | ❌ No | ✅ Yes |
| **Go AIM / Go Lan / Go Cus Engines** | ❌ No | ✅ Yes |

---

## 02. Installation & Quick Start

1. **Import Config**: Go to **Subscriptions**, paste your subscription URL (or use **QR Scan** / **Manual Add**).
2. **Start Connection**: On **Dashboard**, select an outbound mode (**Rule** recommended) and tap **Start**. Wait until the status changes to **Connected**.
3. **Test & Select**: Open **Proxy Center → Nodes**, tap **Speed Test**, and pick a low-latency, stable node.
4. **Customize**: Open **Settings** to adjust language, appearance, LAN sharing, or activate **Prism Pro**.

> [!WARNING]
> **Do not tap repeatedly while in "Starting" state.** Initialization takes a few seconds to load configs and establish system network channels.

### 2.3 Connection Status

| Status | Description | Available Actions |
| :--- | :--- | :--- |
| **Disconnected** | Service stopped | Start, preview nodes, pre-test speed, manage subscriptions |
| **Starting** | Loading config & network channel | Wait briefly until ready |
| **Connected** | Running normally | Switch nodes, manage connections, run AIM check |
| **Failed** | Config error, port conflict, or missing permission | Check alert card and Chapters 12/13 |

### 2.4 Desktop vs. Mobile Differences

- **Desktop (macOS)**: Sidebar navigation; closing the window minimizes to the system tray. Use tray menu **Quit** to exit completely and restore system proxy settings. Supports both System Proxy and TUN (Pro).
- **Mobile (iOS / iPadOS / Android)**: Bottom 5-tab navigation. Stays active in the background. Uses system Network Extension / VPN without manual port configuration.

---

## 03. Dashboard & Traffic Monitoring

### 3.1 Outbound Modes (Instant Effect)

| Mode | Behavior | Best For |
| :--- | :--- | :--- |
| **Rule** | Routes traffic via custom, module, built-in, and subscription rules | Daily use |
| **Global** | Routes all traffic through the selected node | Unified exit or debugging |
| **Direct** | Sends all traffic directly via local network | Temporarily bypassing nodes while keeping logs/LAN active |

### 3.2 Active Node & Today's Traffic

- **Active Node**: Displays the current node name and latency. Tap to open a quick switcher sorted by latency.
- **Today's Traffic**: Smooth daily cumulative counter across Wi-Fi and cellular networks (local estimate only).

### 3.3 Real-Time Speed & Dual-Track Waveform

Simultaneously displays **Download (Green)** and **Upload (Blue)** speed curves and peaks, continuing to sample smoothly even while the app is in the background.

### 3.4 Pro Engine Quick Cards

Displays **Go AIM**, **Go Lan**, and **Go Cus** status cards at the bottom of the Dashboard. Activate Prism Pro in **Settings → Prism Pro** to enable controls.

---

## 04. Proxy Center

Includes four tabs: **Nodes** (Free), **Connections**, **Rules**, and **Go Cus** (Pro).

### 4.1 Nodes: Search, AIM Check & Latency Test

Features a single-row toolbar with node search, **AIM Check** (Pro), and **Speed Test**, plus a live progress banner showing the active node, manual lock badge, and check progress.

### 4.2 Latency Colors, Filtering & Sorting

| Value | Color | Meaning |
| :--- | :---: | :--- |
| `< 100 ms` | 🟢 Green | Low latency, fast response |
| `100 – 299 ms` | 🟡 Yellow | Moderate latency |
| `≥ 300 ms` | 🔴 Red | High latency |
| `Untested / Timeout` | ⚪ Gray | Not tested or unreachable |

- **Fake Latency Filter**: Abnormally low loopback latencies are automatically filtered and marked as timeout.
- **Smart Sorting**: `Valid latency ascending → Untested → Timeout` (with `Go AIM` enabled, verified quality nodes appear at the top).
- **Manual Lock**: Selecting a node manually locks it with a **Pinned** badge so auto-selection won't override it. Tap **Restore Auto** anytime.

### 4.3 AIM Check Detail Dialog (Multilingual)

Tap **Details** on any probed node to inspect egress info, overall score, latency, and per-service five-level results (`Verified` / `Accessible` / `Partial` / `Blocked` / `Unknown`). Everything—including exported plain-text reports—switches immediately with the app language without re-probing.

### 4.4 Connections (Pro)

Monitors live connections with totals, speeds, protocols, source/target, matched rule, outbound, and bytes. Supports **Pause/Snapshot**, closing individual/all connections, copying targets, and one-tap rule creation.

### 4.5 Rules (Pro)

Split into **Custom Rules** (higher priority, top-down matching) and **Active Rules**. Supports manual entry and batch selection from collected Analytics/Connections domains and IPs.

---

## 05. Subscriptions & Node Import

- **Three Import Methods**: Subscription URL (`http://` / `https://`), QR code scan, or manual node link paste.
- **Card Management**: Independent toggle, single/batch update (retains last cached nodes on failure), daily auto-update on launch, inline rename, confirmed delete, and Pro cloud sync.
- **Supported Protocols**: Shadowsocks, VMess, VLESS, Trojan, Hysteria / Hysteria2, TUIC, AnyTLS, SOCKS5, HTTP, and standard subscription encodings.

---

## 06. Traffic Analytics

Aggregates traffic into **Routing Ratio** (Proxy / Direct / Go Lan), **Top Hostnames** (Top 12 Domains / IPs with search and one-tap rule add), **Rule Type Distribution**, and **Rule Hit Ranking**.

> [!TIP]
> Historical analytics are stored locally and remain intact across tab switches or when disconnected.

---

## 07. System Settings

### 7.1 Appearance & Language

- **Language**: `System / 简体中文 / English` (updates UI and AIM details instantly).
- **Theme**: `Auto / Dark / Light`.

### 7.2 Inbound Mode (Desktop) & Local Ports

| Option | Description |
| :--- | :--- |
| **System Proxy** | Captures apps honoring system proxy (Free). Auto-restores on stop/quit. |
| **TUN Mode (Pro)** | Network-layer capture across apps (requires Pro & system permission). |
| **Mixed Port** | Combined HTTP & SOCKS5 local port (`1024–65535`). |
| **Allow LAN** | Lets LAN devices use this proxy and displays your local LAN proxy address. |
| **Set System Proxy / Launch at Login** | Desktop-only convenience toggles. |

### 7.3 Advanced Options & About

| Option | Description | Recommendation |
| :--- | :--- | :--- |
| **IPv6** | Enable IPv6 resolution and forwarding | Enable only if both local ISP and node support IPv6 |
| **Block QUIC** | Blocks UDP QUIC to fall back to TCP | Try when apps stall or rules misfire |
| **Close Connections on Switch** | Drops existing connections on node switch | Keep ON for immediate node takeover |
| **Auto-Update Subscriptions** | Updates enabled subscriptions once daily on launch | Recommended ON |

---

## 08. Prism Pro Licensing

Unlocks multi-subscription sync, TUN mode, Connections Manager, Custom Rules, and **Go AIM / Go Lan / Go Cus**.

### 8.1 License Types

- **Trial**: Time-limited evaluation of full Pro features.
- **Pro Subscription**: Periodic renewal with multi-device quota management.
- **Lifetime**: Permanent license within the authorized version scope.
- **Beta Invite**: Special evaluation license with quotas shown on the license page.

### 8.2 Activation & Device Management

1. Open **Settings → Prism Pro**.
2. Enter your official **License Key** and registered **Email**, then confirm.
3. Open **License Info** to view/copy **Device ID**, plan, expiry, and real-time device quota. Quota auto-syncs when opening the dialog or returning from the web portal; tap **Verify** to refresh manually.
4. Use **Deactivate** on an old device to release a slot before switching devices (not available for beta invite licenses).

---

## 09. Go AIM Smart Optimization

Evaluates node connectivity and latency against major online AI and streaming services, automatically recommending the best nodes.

| Badge | Status | Meaning |
| :---: | :--- | :--- |
| 🟢 | **Verified** | Real request passed; service fully available |
| 🔵 | **Accessible** | Entry reachable; full service features pending confirmation |
| 🟡 | **Partial** | Only partial capabilities/catalogs available |
| 🔴 | **Blocked** | Explicitly restricted or rejected |
| ⚪ | **Unknown** | Timeout or jitter; retry later |

---

## 10. Go Lan Private LAN

Securely access home, office, or studio LAN resources (NAS, routers, internal apps) via encrypted tunnels while away, and automatically switch to direct LAN access when on the same Wi-Fi.

- **Blank Profile Isolation**: Every new profile created via **+ Add LAN** starts completely blank—never copying servers, keys, CIDRs, DNS, or device codes from existing profiles.
- **Two Setup Methods**: Manual (WireGuard `.conf` paste or single compliant link + LAN CIDR like `192.168.10.0/24`) or Managed (server URL + device code → **Pull Now**).
- **On-Demand Direct & Probe**: Each profile has its own **Auto-Direct on Same LAN** toggle and a bottom `IP:Port` connectivity tester.

---

## 11. Go Cus Module Extensions

Modular rule overrides, URL rewrites, local Host mappings, custom scripts, and HTTPS debugging (MitM).

- **Import & Templates**: Import `.sgmodule`, `.conf`, `.plugin`, `.stoverride` via URL or paste, or use built-in templates (Cleanup, Privacy Headers, Short-Link Expand, Local Hosts).
- **MitM Safety**:

> [!CAUTION]
> **Security Warning**  
> The local CA private key never leaves your device. Never share it or enable MitM on public devices. Only install trusted modules/scripts, and disable MitM & remove the local CA cert when finished debugging.

---

## 12. Logs & Diagnostics

Open **Settings → Logs → View Logs** to inspect seven independent categories: **Core**, **Node**, **Rule**, **Go AIM**, **Go Lan**, **Go Cus**, and **Subscription**. Older logs auto-rotate at the size cap. Tap **Export Logs** to copy and save/share a sectioned report (redact tokens, keys, and private addresses before submitting tickets).

---

## 13. FAQ

<details>
<summary><b>Q1. Stuck on "Starting" or connection fails?</b></summary>

1. Ensure at least one valid node is imported and enabled.
2. Change the Mixed Port to avoid conflicts.
3. On desktop, switch back to **System Proxy** to verify TUN permissions.
4. Restart the app and export **Core** logs if the issue persists.
</details>

<details>
<summary><b>Q2. No internet after closing Prism on desktop?</b></summary>

Force-killing the process may leave system proxy settings behind. Reopen Prism and toggle **Start → Stop** once to restore them cleanly.
</details>

<details>
<summary><b>Q3. Node list empty or subscription update failed?</b></summary>

Verify the subscription URL is valid and toggled ON. Free edition supports 1 subscription source. Check **Settings → Logs → Subscription** for details.
</details>

<details>
<summary><b>Q4. Why is my manual node selection not auto-switching under Go AIM?</b></summary>

Manual selection pins the node with a **Pinned** badge. Tap **Restore Auto** to re-enable automatic switching.
</details>

<details>
<summary><b>Q5. Go Lan still shows "Tunnel" on home Wi-Fi?</b></summary>

Confirm the profile and **Auto-Direct on Same LAN** are ON, the LAN CIDR matches your home subnet, and you are connected to Wi-Fi rather than cellular.
</details>

---

## 14. Security, Privacy & Compliance

- **Local-First Privacy**: Preferences, rules, stats, logs, and modules stay on your device. Prism never collects browsing history or plaintext traffic.
- **Compliance & Disclaimer**: Prism is a neutral client tool providing no nodes or content. You are solely responsible for complying with local laws, terms of service, and any third-party configs you import.
- **Intellectual Property**: All rights to Prism software, UI, branding, and this guide are reserved. Unauthorized copying, reverse engineering, or redistribution is prohibited.

---

## 15. Glossary & Appendix

| Item | Details |
| :--- | :--- |
| **Product** | Prism |
| **Guide Version** | v0.4.33 (Updated: 2026-12-01) |
| **Platforms** | macOS · iOS / iPadOS · Android |
| **Support** | In-app **Settings → About & Help** for User Guide, Terms, Privacy Policy, Tickets, and Official Channel |
