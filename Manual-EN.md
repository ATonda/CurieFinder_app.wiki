<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📖 User Manual — CurieFinder</h1>
<blockquote>
<p>🇨🇿 <a href="https://github.com/ATonda/CurieFinder_app/wiki/Manual-CS">Česká verze</a> &nbsp;|&nbsp; 🏠 <a href="https://github.com/ATonda/CurieFinder_app/wiki/Home">Back to Home</a></p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#1-curiefinder-ecosystem">CurieFinder Ecosystem</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#2-installation--first-launch">Installation &amp; First Launch</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#3-connecting-devices">Connecting Devices</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#4-main-screen">Main Screen</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#5-map--gps">Map &amp; GPS</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-track-panel">TRACK Panel</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-body-tab">BODY Tab</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-points-of-interest-poi">Points of Interest (POI)</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-heatmap">Heatmap</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curiefinder-hw-device">CurieFinder HW Device</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-module--external-bt-adapter">CurieBT Module — External BT Adapter</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-third-party-compatible-devices">Third-Party Compatible Devices</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#14-technical-specifications">Technical Specifications</a></li>
</ol>
<hr>
<h2>Introduction</h2>
<p>CurieFinder is <strong>not a replacement for manufacturer apps</strong>. It is a field tool designed for <strong>localization of radiation sources</strong>, mapping areas with elevated activity, prospecting and tracing ore veins. Optimized for small-area work — meters to hundreds of meters. Not designed for long-distance track logging.</p>
<hr>
<h2>1. CurieFinder Ecosystem</h2>
<h3>1.1 CurieFinder Application</h3>
<ul>
<li>Real-time CPS and µSv/h display</li>
<li>Continuous graph and Exponential Moving Average (EMA)</li>
<li>GPS track logging → CSV export</li>
<li>Heatmap on OpenStreetMap overlay</li>
<li>Points of Interest (POI) with icons and descriptions</li>
<li>Import/export (CSV, PNG)</li>
<li>Sound signalization — click or tone</li>
<li>6 languages: CS, SK, IT, EN, PL, HU</li>
</ul>
<h3>1.2 CurieFinder HW Device</h3>
<p>Portable dosimeter with photomultiplier tube (PMT) and crystalline scintillator.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Custom PMT connection</li>
<li>Adjustable HV up to ~1,200 V</li>
<li>Adjustable click volume and frequency divider</li>
<li>Switchable sound mode: click / continuous tone</li>
<li>On startup: 10 s automatic background measurement → sends <code>BG=</code> via Bluetooth</li>
<li>BG continuously recalculated during operation</li>
<li>Sends CPS only, 4× per second — µSv/h not supported</li>
<li>Communicates via Bluetooth Classic SPP</li>
</ul>
<h3>1.3 CurieBT — External BT Module</h3>
<p>Firmware for ESP32 WROOM-32 adding Bluetooth to any existing Geiger-Mueller instrument. Sends data 4× per second. See <a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-module--external-bt-adapter">chapter 11</a>.</p>
<h3>1.4 Compatible Third-Party Devices</h3>

Device | Protocol | CPS | µSv/h | BG | Note
-- | -- | -- | -- | -- | --
CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | CPS only
CurieBT module | BT Classic SPP | ✓ | ✓ | — | External adapter
Raysid | BLE | ✓ | ✓ | — | Auto-detect
RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect
RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | RadPro FW 3.1.1+


<h3>BT Communication Format</h3>
<pre><code>CPS=5.00 RATE=2.78              — every 250 ms
CPS=5.00 RATE=2.78 VBAT=3800mV — every 5 s
CPS=5.00 BG=240.00              — CurieFinder HW
</code></pre>
<hr>
<blockquote>
<p>© ATonda — Free to use with attribution &nbsp;|&nbsp; 🇨🇿 <a href="https://github.com/ATonda/CurieFinder_app/wiki/Manual-CS">Česká verze</a></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 📖 User Manual — CurieFinder

> 🇨🇿 [[Česká verze](https://github.com/ATonda/CurieFinder_app/wiki/Manual-CS)](https://github.com/ATonda/CurieFinder_app/wiki/Manual-CS) &nbsp;|&nbsp; 🏠 [[Back to Home](https://github.com/ATonda/CurieFinder_app/wiki/Home)](https://github.com/ATonda/CurieFinder_app/wiki/Home)

---

## Table of Contents

1. [[CurieFinder Ecosystem](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#1-curiefinder-ecosystem)](#1-curiefinder-ecosystem)
2. [[Installation & First Launch](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#2-installation--first-launch)](#2-installation--first-launch)
3. [[Connecting Devices](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#3-connecting-devices)](#3-connecting-devices)
4. [[Main Screen](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#4-main-screen)](#4-main-screen)
5. [[Map & GPS](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#5-map--gps)](#5-map--gps)
6. [[TRACK Panel](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-track-panel)](#6-track-panel)
7. [[BODY Tab](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-body-tab)](#7-body-tab)
8. [[Points of Interest (POI)](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-points-of-interest-poi)](#8-points-of-interest-poi)
9. [[Heatmap](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-heatmap)](#9-heatmap)
10. [[CurieFinder HW Device](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curiefinder-hw-device)](#10-curiefinder-hw-device)
11. [[CurieBT Module — External BT Adapter](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-module--external-bt-adapter)](#11-curiebт-module--external-bt-adapter)
12. [[Third-Party Compatible Devices](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-third-party-compatible-devices)](#12-third-party-compatible-devices)
13. [[Troubleshooting](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-troubleshooting)](#13-troubleshooting)
14. [[Technical Specifications](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#14-technical-specifications)](#14-technical-specifications)

---

## Introduction

CurieFinder is **not a replacement for manufacturer apps**. It is a field tool designed for **localization of radiation sources**, mapping areas with elevated activity, prospecting and tracing ore veins. Optimized for small-area work — meters to hundreds of meters. Not designed for long-distance track logging.

---

## 1. CurieFinder Ecosystem

### 1.1 CurieFinder Application

- Real-time CPS and µSv/h display
- Continuous graph and Exponential Moving Average (EMA)
- GPS track logging → CSV export
- Heatmap on OpenStreetMap overlay
- Points of Interest (POI) with icons and descriptions
- Import/export (CSV, PNG)
- Sound signalization — click or tone
- 6 languages: CS, SK, IT, EN, PL, HU

### 1.2 CurieFinder HW Device

Portable dosimeter with photomultiplier tube (PMT) and crystalline scintillator.

**Features:**
- Custom PMT connection
- Adjustable HV up to ~1,200 V
- Adjustable click volume and frequency divider
- Switchable sound mode: click / continuous tone
- On startup: 10 s automatic background measurement → sends `BG=` via Bluetooth
- BG continuously recalculated during operation
- Sends CPS only, 4× per second — µSv/h not supported
- Communicates via Bluetooth Classic SPP

### 1.3 CurieBT — External BT Module

Firmware for ESP32 WROOM-32 adding Bluetooth to any existing Geiger-Mueller instrument. Sends data 4× per second. See [[chapter 11](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-module--external-bt-adapter)](#11-curiebт-module--external-bt-adapter).

### 1.4 Compatible Third-Party Devices

| Device | Protocol | CPS | µSv/h | BG | Note |
|---|---|:---:|:---:|:---:|---|
| CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | CPS only |
| CurieBT module | BT Classic SPP | ✓ | ✓ | — | External adapter |
| Raysid | BLE | ✓ | ✓ | — | Auto-detect |
| RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect |
| RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | RadPro FW 3.1.1+ |

> **µSv/h** shown only if device sends `RATE=` in data packet.
> **BG** shown only if device sends `BG=`. Currently only CurieFinder HW.

---

## 2. Installation & First Launch

### 2.1 Installation

Install APK directly on your phone. Minimum Android: **8.0 (API 26)**.

> ⚠️ Allow installation from unknown sources: **Settings → Security → Unknown sources**

### 2.2 Required Permissions

| Permission | Purpose |
|---|---|
| Precise location | GPS track logging, map position |
| Background location | Uninterrupted GPS with screen locked |
| Bluetooth | Connect to CurieFinder HW, CurieBT, Raysid, RadiaCode |
| Bluetooth scan | BLE device search in wizard (Android 12+) |
| USB | RadPro connection via USB CDC |
| Notifications | Active recording notification (Android 13+) |

### 2.3 Connection Wizard

Opens automatically on first launch. Can be opened anytime by tapping the status block (top right).

The wizard shows:
- **Our devices** — recently used CurieFinder/CurieBT devices
- **Other paired devices** — other BT devices paired in Android
- **SEARCH NEW DEVICE** button — starts 10s BLE scan for Raysid and RadiaCode

After successful connection a green bar with the device name appears at the top of the wizard. The device name is also shown in the status bar next to the BT / USB icon.

### 2.4 Pairing BT Devices in Android

BT devices must be paired in Android system Bluetooth settings before using the wizard.

1. Open **Settings → Bluetooth**.
2. Power on CurieFinder HW or CurieBT module.
3. Find name starting with "CurieFinder" or "CurieBT".
4. Tap and confirm pairing. No PIN required.
5. Return to app — device appears in wizard.

> ⚠️ Always pair via Android system Bluetooth settings.

---

## 3. Connecting Devices

### 3.1 CurieFinder HW / CurieBT — BT Classic SPP

Continuous data stream without BLE connection interval delays.

> ⚠️ BT Classic SPP supported only on ESP32 WROOM-32/WROVER. ESP32-S3, C3, S2 not supported.

### 3.2 BLE Devices — Raysid and RadiaCode

Automatically recognized during BLE scan in the wizard.

1. Tap status block → wizard opens.
2. Tap **SEARCH NEW DEVICE** — 10s BLE scan.
3. Select device from list.

### 3.3 RadPro — USB CDC Only

Requires RadPro FW 3.1.1+. Connects via **USB-C/USB-C cable only**.

> 🔴 **Critical order:** Power on RadPro first, then connect USB. Connecting USB before power-on prevents RadPro from booting correctly.

1. Power on RadPro device.
2. Connect USB-C/USB-C cable.
3. Confirm USB access request in Android.

> ⚠️ If device is unresponsive, reset with a pin in the hole next to USB connector.

### 3.4 Offline Mode

Tap **OFFLINE** in wizard — app works without connected device (track browsing, heatmap, POI).

### 3.5 Auto Reconnect

On BT connection loss the app retries every 10 seconds automatically.

---

## 4. Main Screen

### 4.1 CPS and µSv/h Display

Tap the main display to switch between CPS and µSv/h — available only if device sends `RATE=`.

| Element | Description |
|---|---|
| CPS | Counts per second — raw detector value |
| µSv/h | Dose rate from `RATE=` — not all devices send this |
| AVG | Exponential Moving Average (EMA) |
| BACKGROUND (BG) | Natural background — only if device sends `BG=` |
| CPS/BG | Ratio to background — only with `BG=` |
| VBAT | Device battery voltage — only if device sends `VBAT=` |
| RSSI | BT signal strength in dBm |

**Update frequency:**

| Device | Frequency |
|---|---|
| CurieFinder HW | 4× per second |
| CurieBT module | 4× per second |
| RadPro (USB) | 1× per second |
| Raysid | every 4–5 s |
| RadiaCode RC-10x | 1× per second |

### 4.2 Average and Background (BG)

Radioactive decay is a random process — pulses do not arrive uniformly. The instantaneous CPS value naturally fluctuates even at constant source activity. The app suppresses this scatter using an Exponential Moving Average (EMA), which weights recent measurements more heavily. The result is a stable readout that responds smoothly to actual changes in radiation — without unnecessary noise.

Background (BG) is shown only if the connected device sends `BG=`. CurieFinder HW measures it automatically for the first 10 seconds after power-on and continuously recalculates it. Other devices do not send `BG=` — the field remains empty.

### 4.3 CPS/BG Ratio

1.0 = natural background. Above 1 = elevated radiation. Available only with `BG=`.

### 4.4 Sound Signalization

| Mode | Behavior |
|---|---|
| SOUND (off) | Silent |
| CLICK | Click per impulse. Volume varies with CPS/BG ratio. |
| TONE | Continuous tone — pitch and volume vary with CPS. |

### 4.5 Reset Average and Graph

- **⟳ RESET** — resets running average
- **⟳ RESET GRAPH** — clears graph history

Saved CSV data and GPS log are not affected.

---

## 5. Map & GPS

### 5.1 Map Toolbar

Toolbar at the bottom edge of the map:

| Button | Function |
|---|---|
| LOG | Start / stop GPS recording |
| 📊 GRAPH | Show / hide graph overlay on map |
| 🎨 APPEARANCE | Map layers and track color scale settings |
| 📂 TRACK | Open track management panel |
| 🌡️ HEAT | Open heatmap panel |

### 5.2 Map Layers

Available in **🎨 APPEARANCE** panel. Supports OpenStreetMap and other tile servers.

### 5.3 Follow Mode

Map automatically follows phone's GPS position. Manual pan temporarily pauses follow mode — resumes automatically.

### 5.4 Compass and Orientation

Compass rose shows N/S/E/W. Tap to toggle between north-up and heading-up.

### 5.5 GPS Recording

1. Tap **LOG** — optionally enter a log note.
2. App records points with GPS coordinates, CPS and timestamp.
3. To stop: tap LOG again and confirm.
4. CSV saved automatically.

> ℹ️ Recording continues with screen locked — requires background location permission.

### 5.6 Interrupted Log Recovery

If app crashes during recording, on next launch it detects the unfinished log. CSV file remains intact.

---

## 6. TRACK Panel

Open with **📂 TRACK** button on the map toolbar.

### 6.1 File List

Each row contains:
- **Green checkbox** — show / hide track on map
- **Name and date**, optional note
- **Yellow checkbox** — select for actions (delete, share...)

Tap a row to jump to that track on the map. Long press to edit the note.

### 6.2 Sorting

- **📅** — sort by date (newest first)
- **AZ** — sort alphabetically
- **✏️** — sort by note

### 6.3 Showing and Hiding Tracks

**👁 ALL** button cycles three modes:
- **ALL** — show all tracks at once
- **SELECTION** — show only tracks checked in the list
- **HIDE** — hide all tracks from map

Individual tracks can be shown or hidden with the green checkbox on each row.

### 6.4 Actions on Selected Files

Select files with yellow checkbox, then use:
- **🗑 DELETE** — delete selected files (permanent, requires confirmation)
- **📤 SHARE** — share via Android (email, Google Drive, Bluetooth...)
- **💾 RAM** — save current session from memory (no GPS coordinates)
- **📥 IMPORT** — import CSV file from phone storage

### 6.5 CSV Format

```
# CurieFinder CSV v1
# title=Track name
# created=2026-05-28 10:50:00

timestamp,lat,lon,cps,poi,label,icon,rate
2026-05-28 10:50:15,50.0872,14.4213,5.20,,,,2.89
```

### 6.6 Custom CSV — Mine Workings and Layers

Any CSV with `lat,lon,label` header can be imported as a custom layer:

```
# CurieFinder
lat,lon,label,icon,desc
50.0872,14.4213,Shaft Antonín,mine,Depth 45m
```

> ℹ️ Files named `CF_heat_` are automatically recognized as heatmaps and appear in the HEATMAPS section of the BODY tab.

---

## 7. BODY Tab

The **📍 BODY** tab (bottom tab bar) contains two sections:

### 7.1 HEATMAPS Section

Manages saved heatmaps. Each heatmap has:
- **Green checkbox** — show / hide on map
- **Name** — editable via long press
- **Yellow checkbox** — select for actions

**VŠE / VÝBĚR / SKRÝT** button (cyclic) — toggles visibility of all heatmaps.

Action buttons: **DAT** (sort by date), **AZ** (alphabetical), **DELETE**, **SHARE**, **IMPORT**

Short tap on heatmap → jumps to it on map.
Long press → rename.

### 7.2 BODY (POI) Section

Manages points of interest. See [[chapter 8](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-points-of-interest-poi)](#8-points-of-interest-poi).

---

## 8. Points of Interest (POI)

### 8.1 Adding a Point

1. On the MAP tab tap the crosshair icon 🎯 (or via POI menu).
2. Move the map so the center is at the desired location.
3. Confirm ✅ or cancel ❌.
4. Enter name, optional description, select icon.

### 8.2 Moving a Point

In point detail (tap point on map) choose **Move**:
- To current GPS position of the phone
- To current map center

### 8.3 Showing and Hiding POI

Via POI menu (🎯 → Show/hide points) or checkboxes in BODY tab.

### 8.4 Deleting a Point

In point detail tap Delete. Deletion is permanent.

---

## 9. Heatmap

### 9.1 What Is a Heatmap

Color visualization of radiation intensity distribution on a map overlay. Generated from GPS track points using IDW interpolation (Inverse Distance Weighting). Color gradient: green → yellow → orange → red.

### 9.2 HEAT Panel

Open with **🌡️ HEAT** button on the map toolbar. Contains generation parameters and control buttons.

### 9.3 Generation Parameters

| Parameter | Description | Default |
|---|---|---|
| Area radius (m) | Radius of area around map center used for calculation | 100 m |
| Max point distance (m) | Points farther apart won't be connected | 3 m |
| Grid resolution (m) | Grid precision — smaller = more detailed, slower | 1 m |
| Opacity (%) | Heatmap transparency over map layer | 100 % |

> ℹ️ **Region of Interest (ROI):** The heatmap is always generated from the area around the **current map center**. Before generating, move the map so the center is at your area of interest. The radius determines how many meters around it are included in the calculation.

### 9.4 Generating

1. In TRACK panel check the tracks to use as source data.
2. Move map to area of interest (map center = calculation center).
3. Set parameters in HEAT panel.
4. Tap **⚡ GENERATE**.

### 9.5 Adding Data to Existing Heatmap

**➕ ADD TO EXISTING** merges new track data with the current heatmap. Takes maximum value per grid cell. Allows gradual expansion without regenerating everything.

### 9.6 Visibility and Deletion

- **👁️ SHOW/HIDE** — toggles visibility without losing data
- **🗑️ DELETE** — removes current heatmap from memory (source CSV data remain)

Saved heatmaps are available in the **BODY tab → HEATMAPS section**.

### 9.7 PNG Export

**🖼️ EXPORT PNG** saves heatmap as 1024×1024 px image with OSM map background.

> ⚠️ PNG export requires active internet connection to download map tiles.

---

## 10. CurieFinder HW Device

Portable dosimeter with PMT and crystalline scintillator. BT Classic SPP, 4× per second.

- **Power on:** short press of power button
- **Power off:** hold power button 3 seconds
- **Charging:** USB-C (red = charging, green = full, ~2–3 hours)
- **Pairing:** see chapter 2.4

---

## 11. CurieBT Module — External BT Adapter

Firmware for ESP32 adding Bluetooth to any existing Geiger-Mueller instrument.

### 11.1 Supported Boards

> 🔴 BT Classic SPP supported **only on ESP32 WROOM-32 / WROVER**.

| Variant | BT Classic SPP | BLE NUS |
|---|:---:|:---:|
| ESP32 WROOM-32 / WROVER | ✓ | ✓ |
| ESP32-S3 | — | ✓ |
| ESP32-C3 | — | ✓ |
| ESP32-S2 | — | — |

### 11.2 Hardware Connections

**GPIO 23 — pulse input (max 3.3 V)**

```
V_comp ── R1 ──┬── GPIO 23 (ESP32)
               │
              R2
               │
             GND
```

`V_GPIO = V_comp × R2 / (R1 + R2)` — condition: V_GPIO < 3.3 V

| R1 (kΩ) | R2 (kΩ) | V at 5V input |
|:---:|:---:|:---:|
| 10 | 18 | 2.81 V ✓ |
| 22 | 33 | 3.00 V ✓ |
| 100 | 100 | 2.50 V ✓ |

**GPIO 34 — battery voltage (max 3.3 V, input-only)**

| Battery type | Max Vbat | R1 (kΩ) | R2 (kΩ) |
|---|:---:|:---:|:---:|
| Li-Ion / LiPo 1S | 4.2 V | 100 | 150 |
| 3× AA NiMH | 3.9 V | 100 | 100 |
| 4× AA alkaline | 6.4 V | 100 | 56 |
| 9 V block | 9.5 V | 100 | 39 |
| 12 V | 12.6 V | 100 | 27 |

### 11.3 Configuration WiFi Portal

After every power-on a WiFi AP runs for **60 seconds**.

1. Connect to: `CurieBT 192.168.4.1`
2. Open in browser: `http://192.168.4.1`

**BT & WiFi:** device name (max 20 chars), WiFi password (min 8 chars)

**GM tube section:**

| Tube | Sensitivity (CPM/µSv/h) | Factor (µSv/CPS) |
|---|:---:|:---:|
| SBM-20 | 108 | 0.5556 |
| SBM-19 | 150 | 0.4000 |
| SI-3BG / LND-712 | 120 | 0.5000 |
| SI-22G | 470 | 0.1277 |
| J305 | 108 | 0.5556 |

**Battery (VBAT):** enable VBAT= transmission, enter R1 and R2

### 11.4 Deep Sleep

Module enters deep sleep after **5 minutes without BT connection**. Wake: reset EN/RST or power cycle.

---

## 12. Third-Party Compatible Devices

### 12.1 Raysid

BLE dosimeter, auto-detected. Sends CPS and µSv/h, update rate ~4–5 s.

### 12.2 RadiaCode RC-10x

BLE spectrometer, auto-detected. Sends CPS and µSv/h, update rate 1 s.

### 12.3 RadPro (FNIRSI GC-01) — USB CDC Only

Requires RadPro FW 3.1.1+. Update rate 1× per second. See [[chapter 3.3](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#33-radpro--usb-cdc-only)](#33-radpro--usb-cdc-only) — critical connection order.

### 12.4 GM Factor Setup

`µSv/CPS = 60 / sensitivity [CPM/µSv/h]`

Example: SBM-20 → 60/108 = **0.5556 µSv/CPS**

Set in CurieBT configuration portal (chapter 11.3).

---

## 13. Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| App won't connect | Device not paired | Pair in Settings → Bluetooth |
| Device not visible in BT | Deep sleep | Reset EN/RST or power cycle |
| 0.00 CPS with radiation | Wrong GPIO 23 wiring | Check wiring, verify with voltmeter |
| Wrong VBAT value | Incorrect R1/R2 | Check in portal 192.168.4.1 |
| GPS not recording | Missing permission | Enable background location |
| Portal 192.168.4.1 not responding | 60s window expired | Reset module |
| RadPro not recognized | Wrong connection order | Power on RadPro → then USB |
| PNG export without map | No internet | Check connection |
| Heatmap empty / too few points | Map center outside track area | Move map to track location, then generate |

---

## 14. Technical Specifications

### CurieFinder Application

| Parameter | Value |
|---|---|
| Minimum Android | 8.0 (API 26) |
| Recommended Android | 10.0 (API 29)+ |
| Bluetooth | Classic SPP + BLE |
| Languages | CS, SK, IT, EN, PL, HU |
| Map layer | OpenStreetMap (Leaflet) |

### CurieBT Module

| Parameter | Value |
|---|---|
| Hardware | ESP32 WROOM-32 (Xtensa LX6, 240 MHz) |
| Bluetooth | Classic SPP / BLE NUS |
| Pulse GPIO | GPIO 23, FALLING, INPUT_PULLUP |
| Battery GPIO | GPIO 34, ADC 12-bit, 11 dB, input-only |
| CPS calculation | Ring buffer 4× 250 ms + EMA α = 0.3 |
| Send interval | 250 ms (normal) / 1,000 ms (during AP) |
| VBAT interval | every 5 s |
| WiFi AP | 60 s after power-on, 192.168.4.1 |
| Deep sleep | 5 min without BT |
| ADC correction factor | 0.6114 (for ESP32 WROOM-32) |

### BT Communication Format

```
CPS=5.00 RATE=2.78              — every 250 ms
CPS=5.00 RATE=2.78 VBAT=3800mV — every 5 s
CPS=5.00 BG=240.00              — CurieFinder HW
```

---

> © ATonda — Free to use with attribution &nbsp;|&nbsp; 🇨🇿 [[Česká verze](https://github.com/ATonda/CurieFinder_app/wiki/Manual-CS)](https://github.com/ATonda/CurieFinder_app/wiki/Manual-CS)