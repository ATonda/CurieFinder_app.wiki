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
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-tracks--files">Tracks &amp; Files</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-points-of-interest-poi">Points of Interest (POI)</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-heatmap">Heatmap</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-curiefinder-hw-device">CurieFinder HW Device</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-module--external-bt-adapter">CurieBT Module — External BT Adapter</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-third-party-compatible-devices">Third-Party Compatible Devices</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-technical-specifications">Technical Specifications</a></li>
</ol>
<hr>
<h2>Introduction</h2>
<p>CurieFinder is <strong>not a replacement for manufacturer apps</strong>. It is a field tool designed for <strong>localization of radiation sources</strong>, mapping areas with elevated activity, prospecting and tracing ore veins. Optimized for small-area work — meters to hundreds of meters — not long-distance track logging.</p>
<hr>
<h2>1. CurieFinder Ecosystem</h2>
<p>CurieFinder is an open ecosystem for ionizing radiation measurement. It consists of an Android application, proprietary hardware devices and support for compatible third-party instruments.</p>
<h3>1.1 CurieFinder Application</h3>
<p>The Android app is the central element of the ecosystem.</p>
<ul>
<li>Real-time CPS (counts per second) and µSv/h display</li>
<li>Continuous graph and moving average</li>
<li>GPS track logging with radiation values → CSV export</li>
<li>Heatmap on OpenStreetMap overlay</li>
<li>Points of Interest (POI) with icons and descriptions</li>
<li>Import/export (CSV, PNG)</li>
<li>Sound signalization — click or tone mode</li>
<li>6 languages: CS, SK, IT, EN, PL, HU</li>
</ul>
<h3>1.2 CurieFinder HW Device</h3>
<p>Portable dosimeter based on a scintillation detector — photomultiplier tube (PMT) with crystalline scintillator.</p>
<p><strong>Key features:</strong></p>
<ul>
<li>Custom PMT connection</li>
<li>Adjustable high voltage (HV) up to ~1,200 V for PMT supply</li>
<li>Adjustable click volume</li>
<li>Smooth click frequency divider</li>
<li>Switchable sound mode: click / continuous tone</li>
<li>On startup: automatic 10 s background measurement, sends <code>BG=</code> via Bluetooth</li>
<li>Background (BG) is continuously recalculated during operation</li>
<li>Sends CPS only, 4× per second — µSv/h not supported</li>
<li>Communicates via Bluetooth Classic SPP</li>
</ul>
<h3>1.3 CurieBT — External BT Module</h3>
<p>Firmware for ESP32 WROOM-32 that adds Bluetooth connectivity to any existing Geiger-Mueller instrument. Reads pulses from comparator output, calculates CPS and µSv/h, streams data via SPP at 4× per second. See <a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-module--external-bt-adapter">chapter 10</a>.</p>
<h3>1.4 Compatible Third-Party Devices</h3>

Device | Protocol | CPS | µSv/h | BG | Note
-- | -- | -- | -- | -- | --
CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | CPS only
CurieBT module | BT Classic SPP | ✓ | ✓ | — | External adapter
Raysid | BLE | ✓ | ✓ | — | Auto-detect
RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect
RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | Requires RadPro FW 3.1.1+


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
6. [[Tracks & Files](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-tracks--files)](#6-tracks--files)
7. [[Points of Interest (POI)](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-points-of-interest-poi)](#7-points-of-interest-poi)
8. [[Heatmap](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-heatmap)](#8-heatmap)
9. [[CurieFinder HW Device](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-curiefinder-hw-device)](#9-curiefinder-hw-device)
10. [[CurieBT Module — External BT Adapter](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-module--external-bt-adapter)](#10-curiebт-module--external-bt-adapter)
11. [[Third-Party Compatible Devices](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-third-party-compatible-devices)](#11-third-party-compatible-devices)
12. [[Troubleshooting](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-troubleshooting)](#12-troubleshooting)
13. [[Technical Specifications](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-technical-specifications)](#13-technical-specifications)

---

## Introduction

CurieFinder is **not a replacement for manufacturer apps**. It is a field tool designed for **localization of radiation sources**, mapping areas with elevated activity, prospecting and tracing ore veins. Optimized for small-area work — meters to hundreds of meters — not long-distance track logging.

---

## 1. CurieFinder Ecosystem

CurieFinder is an open ecosystem for ionizing radiation measurement. It consists of an Android application, proprietary hardware devices and support for compatible third-party instruments.

### 1.1 CurieFinder Application

The Android app is the central element of the ecosystem.

- Real-time CPS (counts per second) and µSv/h display
- Continuous graph and moving average
- GPS track logging with radiation values → CSV export
- Heatmap on OpenStreetMap overlay
- Points of Interest (POI) with icons and descriptions
- Import/export (CSV, PNG)
- Sound signalization — click or tone mode
- 6 languages: CS, SK, IT, EN, PL, HU

### 1.2 CurieFinder HW Device

Portable dosimeter based on a scintillation detector — photomultiplier tube (PMT) with crystalline scintillator.

**Key features:**
- Custom PMT connection
- Adjustable high voltage (HV) up to ~1,200 V for PMT supply
- Adjustable click volume
- Smooth click frequency divider
- Switchable sound mode: click / continuous tone
- On startup: automatic 10 s background measurement, sends `BG=` via Bluetooth
- Background (BG) is continuously recalculated during operation
- Sends CPS only, 4× per second — µSv/h not supported
- Communicates via Bluetooth Classic SPP

### 1.3 CurieBT — External BT Module

Firmware for ESP32 WROOM-32 that adds Bluetooth connectivity to any existing Geiger-Mueller instrument. Reads pulses from comparator output, calculates CPS and µSv/h, streams data via SPP at 4× per second. See [[chapter 10](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-module--external-bt-adapter)](#10-curiebт-module--external-bt-adapter).

### 1.4 Compatible Third-Party Devices

| Device | Protocol | CPS | µSv/h | BG | Note |
|---|---|:---:|:---:|:---:|---|
| CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | CPS only |
| CurieBT module | BT Classic SPP | ✓ | ✓ | — | External adapter |
| Raysid | BLE | ✓ | ✓ | — | Auto-detect |
| RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect |
| RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | Requires RadPro FW 3.1.1+ |

> **µSv/h** is shown only if the device sends `RATE=` in its data packet.
> **BG** is shown only if the device sends `BG=`.

---

## 2. Installation & First Launch

### 2.1 Installation

Install CurieFinder by sideloading the APK file. Minimum Android version: **8.0 (API 26)**.

> ⚠️ Allow installation from unknown sources: **Settings → Security → Unknown sources**

### 2.2 Required Permissions

| Permission | Purpose |
|---|---|
| Precise location | GPS track logging, map position |
| Background location | Uninterrupted GPS recording with screen locked |
| Bluetooth | Connect to CurieFinder HW, CurieBT, Raysid, RadiaCode |
| Bluetooth scan | BLE device search in wizard (Android 12+) |
| USB | Connect RadPro via USB CDC cable |
| Notifications | Active recording status notification (Android 13+) |

### 2.3 First Launch — Connection Wizard

On first launch the connection wizard opens automatically.

1. Power on your CurieFinder HW or CurieBT module.
2. The wizard shows a list of paired BT devices. Devices starting with "CurieFinder" or "CurieBT" are highlighted.
3. Tap the device name — the app connects automatically.
4. After successful connection the wizard closes and data starts appearing.

### 2.4 Pairing Devices in Android

BT devices must be paired in Android system Bluetooth settings before using the wizard. The app does not pair devices itself.

1. Open **Settings → Bluetooth** on your phone.
2. Power on CurieFinder HW or CurieBT module.
3. Find the device name starting with "CurieFinder" or "CurieBT".
4. Tap and confirm pairing. No PIN required.
5. Return to CurieFinder app — device appears in the wizard.

> ⚠️ Always pair via Android system Bluetooth settings.

---

## 3. Connecting Devices

### 3.1 CurieFinder HW / CurieBT — Bluetooth Classic SPP

Both devices use Bluetooth Classic SPP (Serial Port Profile), providing continuous data stream without BLE connection interval delays.

> ⚠️ BT Classic SPP is supported only by the original ESP32 chip (WROOM-32, WROVER). ESP32-S3, C3 and S2 do not support it — see [[chapter 10](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-module--external-bt-adapter)](#10-curiebт-module--external-bt-adapter).

### 3.2 BLE Devices — Automatic Discovery

Raysid and RadiaCode RC-10x use BLE. The app recognizes them automatically by name during BLE scan.

1. Open the connection wizard by tapping the status bar.
2. Tap **SEARCH NEW DEVICE** — a 10-second BLE scan starts.
3. Found devices appear with signal strength in dBm.
4. Tap the device name — app connects and identifies the device type.

### 3.3 RadPro — USB CDC Only

RadPro devices connect exclusively via **USB-C/USB-C cable**. BLE is not supported.

> 🔴 **Critical — correct connection order:** Power on RadPro first, then connect USB-C. Connecting USB before powering on prevents RadPro from booting correctly.

1. Power on the RadPro device.
2. Then connect the USB-C/USB-C cable between the device and the phone.
3. Android will ask for USB permission — confirm.
4. The app connects automatically.

> ⚠️ If the device is unresponsive after wrong USB connection, reset it with a pin in the reset hole next to the USB connector.

### 3.4 Offline Mode

The app can be used without a connected device — for browsing tracks, heatmap work or POI management. Tap **OFFLINE** in the wizard.

### 3.5 Auto Reconnect

On Bluetooth connection loss the app automatically attempts reconnection every 10 seconds.

---

## 4. Main Screen

### 4.1 CPS and µSv/h Display

Tap the main display to switch between CPS and µSv/h — switching is available only if the device sends `RATE=`.

| Element | Description |
|---|---|
| CPS | Counts per second — raw detector value |
| µSv/h | Dose rate — from `RATE=` sent by device |
| AVG | Exponential Moving Average (EMA) — smooths random fluctuations |
| BACKGROUND (BG) | Natural background — only if device sends `BG=` |
| CPS/BG | Ratio of current value to background — only with `BG=` |
| VBAT | Device battery voltage in Volts |
| RSSI | Bluetooth signal strength in dBm |

**Update frequency depends on connected device:**

| Device | Frequency |
|---|---|
| CurieFinder HW | 4× per second |
| CurieBT module | 4× per second |
| RadPro (USB) | 1× per second |
| Raysid | every 4–5 s |
| RadiaCode RC-10x | 1× per second |

### 4.2 Average and Background (BG)

Radioactive decay is a random process — pulses do not arrive uniformly. The instantaneous CPS value naturally fluctuates even at constant source activity. The app suppresses this scatter using an Exponential Moving Average (EMA), which weights recent measurements more heavily. The result is a stable readout that responds smoothly to actual changes in radiation — without unnecessary noise.

Background (BG) is shown only if the connected device sends `BG=` in its data packet. CurieFinder HW measures it automatically for the first 10 seconds after power-on and continuously recalculates it. Other devices (CurieBT, Raysid, RadiaCode, RadPro) do not send `BG=` — the background field remains empty.

### 4.3 CPS/BG Ratio

Value of 1.0 corresponds to natural background. Values above 1 indicate elevated radiation. Available only if device sends `BG=`.

### 4.4 Battery Voltage (VBAT) and Signal Strength (RSSI)

VBAT shows device battery voltage — available only if device sends `VBAT=`. RSSI: less negative = stronger signal (−50 dBm = excellent, −85 dBm = marginal).

### 4.5 Sound Signalization

| Mode | Behavior |
|---|---|
| SOUND (off) | Silent |
| CLICK | Individual click per impulse. Volume varies with CPS/BG ratio. |
| TONE | Continuous tone — pitch and volume vary with CPS. |

### 4.6 Reset Average and Graph

- **⟳ RESET** — resets the running average
- **⟳ RESET GRAPH** — clears graph history

Saved CSV data and GPS log are not affected.

---

## 5. Map & GPS

### 5.1 Map Layers

Multiple map layers available via OpenStreetMap and other tile servers. Switch in the **🎨 APPEARANCE** panel on the map toolbar.

### 5.2 Follow Mode

The map automatically follows the phone's GPS position. Manual map panning temporarily pauses follow mode, which resumes on the next GPS update.

### 5.3 Compass and Map Orientation

Compass rose shows N/S/E/W. Tap the compass to toggle between north-up and heading-up orientation.

### 5.4 Starting and Stopping GPS Recording

1. Tap the **LOG** button — optionally enter a log note.
2. The app records track points with GPS coordinates, CPS value and timestamp.
3. To stop: tap LOG again and confirm.
4. CSV file is saved automatically to phone storage.

> ℹ️ GPS recording continues with the screen locked if background location permission is granted.

### 5.5 Log Note

A text note (location name, date etc.) can be entered at log start. Saved in the CSV file header.

### 5.6 Interrupted Log Recovery

If the app crashes during recording, on next launch it detects the unfinished log. The CSV file remains intact on disk.

---

## 6. Tracks & Files

### 6.1 Track Panel

Open with the **📂 TRACK** button on the map toolbar. Shows all saved CSV files with date, note and size.

### 6.2 Displaying Tracks on Map

- 👁 **ALL** — show all tracks
- 👁 **SELECTION** — show only checked files
- 👁 **HIDE** — hide all tracks

### 6.3 Display Style

Tracks can be shown as a colored line or individual points. Color corresponds to radiation intensity — green → yellow → red.

### 6.4 Deleting Tracks

Select files by checkbox and tap Delete. Deletion is permanent.

### 6.5 Sharing and CSV Export

Selected files can be shared via Android share (email, Google Drive, Bluetooth...) in CurieFinder CSV v1 format.

### 6.6 CSV Import

Import CSV files via the **📂 IMPORT** button. The app automatically recognizes file type from the header.

### 6.7 Custom CSV — File Structure

**Track — CurieFinder CSV v1 format:**
```
# CurieFinder CSV v1
# title=Track name
# created=2026-05-28 10:50:00

timestamp,lat,lon,cps,poi,label,icon,rate
2026-05-28 10:50:15,50.0872,14.4213,5.20,,,,2.89
```

**POI and custom layers:**
```
# CurieFinder
lat,lon,label,icon,desc
50.0872,14.4213,Shaft Antonín,mine,Depth 45m
```

**Mine workings:** import any CSV with columns `lat`, `lon`, `label` — the app automatically assigns the appropriate icon.

> ℹ️ Files named `CF_heat_` are automatically recognized as heatmap files.

---

## 7. Points of Interest (POI)

### 7.1 Adding a Point

1. Long-press a location on the map (~1 second).
2. Enter the point name.
3. Optionally enter a description.
4. Select an icon from the list.
5. Confirm — the point appears on the map immediately.

### 7.2 Moving a Point

Open the point detail (tap the point) and choose **Move**:
- Current GPS position of the phone
- Current map center

### 7.3 Deleting a Point

In the point detail tap Delete. Deletion is permanent.

### 7.4 Showing and Hiding POI

Toggle all points at once via the switch in the track panel.

---

## 8. Heatmap

### 8.1 What Is a Heatmap

A color visualization of radiation intensity distribution on a map overlay. Generated from GPS track points. Color gradient: green → yellow → orange → red.

### 8.2 Parameters

| Parameter | Description | Default |
|---|---|---|
| Area radius (m) | How far each point influences its surroundings | 100 m |
| Max point distance (m) | Points farther apart won't be connected | 3 m |
| Grid resolution (m) | Grid precision — smaller = more detailed | 1 m |
| Opacity (%) | Heatmap transparency over map layer | 100 % |

### 8.3 Generation and Management

- **⚡ GENERATE** — generates heatmap from selected tracks
- **➕ ADD TO EXISTING** — merges new track data with existing heatmap (takes maximum per cell)
- **👁 SHOW/HIDE** — toggles visibility
- **🗑 DELETE** — removes heatmap from memory

### 8.4 Export

- **💾 EXPORT CSV** — lat/lon/cps grid for GIS tools (QGIS, Python)
- **🖼 EXPORT PNG** — 1024×1024 px with OSM background

> ⚠️ PNG export requires active internet connection to download OSM tiles.

---

## 9. CurieFinder HW Device

Portable dosimeter with PMT and crystalline scintillator. Communicates via BT Classic SPP at 4× per second.

- **Power on:** short press of power button
- **Power off:** hold power button for 3 seconds
- **Charging:** USB-C (red LED = charging, green = full, ~2–3 hours)
- **Pairing:** see [[chapter 2.4](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#24-pairing-devices-in-android)](#24-pairing-devices-in-android)

---

## 10. CurieBT Module — External BT Adapter

Firmware for ESP32 that adds Bluetooth connectivity to any existing Geiger-Mueller instrument.

### 10.1 Supported Boards

> 🔴 CurieBT firmware uses BT Classic SPP. Supported **only on ESP32 WROOM-32 / WROVER**.

| Variant | BT Classic SPP | BLE NUS |
|---|:---:|:---:|
| ESP32 WROOM-32 / WROVER | ✓ | ✓ |
| ESP32-S3 | — | ✓ |
| ESP32-C3 | — | ✓ |
| ESP32-S2 | — | — |

### 10.2 Hardware Connections

**GPIO 23 — pulse input from comparator**

ESP32 GPIO is NOT 5V tolerant! Maximum voltage: **3.3 V**.

```
V_comp ── R1 ──┬── GPIO 23 (ESP32)
               │
              R2
               │
             GND
```

`V_GPIO = V_comp × R2 / (R1 + R2)` — condition: V_GPIO < 3.3 V

| R1 (kΩ) | R2 (kΩ) | V at GPIO with 5V input |
|:---:|:---:|:---:|
| 10 | 18 | 2.81 V ✓ |
| 22 | 33 | 3.00 V ✓ |
| 100 | 100 | 2.50 V ✓ |

**GPIO 34 — battery voltage measurement**

| Battery type | Max Vbat | R1 (kΩ) | R2 (kΩ) |
|---|:---:|:---:|:---:|
| Li-Ion / LiPo 1S | 4.2 V | 100 | 150 |
| 3× AA NiMH | 3.9 V | 100 | 100 |
| 4× AA alkaline | 6.4 V | 100 | 56 |
| 9 V block | 9.5 V | 100 | 39 |
| 12 V | 12.6 V | 100 | 27 |

### 10.3 Configuration WiFi Portal

After every power-on a WiFi AP runs for **60 seconds** for configuration.

1. Connect to network: `CurieBT 192.168.4.1`
2. Open in browser: `http://192.168.4.1`

**BT & WiFi section:** device name, WiFi password (min. 8 chars)

**GM tube section:**

| Tube | Sensitivity (CPM/µSv/h) | Factor (µSv/CPS) |
|---|:---:|:---:|
| SBM-20 | 108 | 0.5556 |
| SBM-19 | 150 | 0.4000 |
| SI-3BG / LND-712 | 120 | 0.5000 |
| SI-22G | 470 | 0.1277 |
| J305 | 108 | 0.5556 |

**Battery (VBAT) section:** enable VBAT= transmission, enter R1 and R2

### 10.4 Deep Sleep

Module enters deep sleep after **5 minutes without BT connection**. Wake up: reset via EN/RST button or power cycle.

| State | Current |
|---|---|
| Active (BT connected) | ~100–160 mA |
| Active (BT not connected) | ~80–120 mA |
| Config AP + BT | ~150–200 mA |
| Deep sleep | < 0.01 mA |

---

## 11. Third-Party Compatible Devices

### 11.1 Raysid

BLE dosimeter, auto-detected during BLE scan. Sends CPS and µSv/h, update rate ~4–5 s.

### 11.2 RadiaCode RC-10x

BLE spectrometer and dosimeter, auto-detected during BLE scan. Sends CPS and µSv/h, update rate 1 s.

### 11.3 RadPro (FNIRSI GC-01) — USB CDC Only

Requires RadPro firmware **3.1.1 or newer**. Update rate: 1× per second.

> 🔴 **Connection order:** power on RadPro first, then connect USB-C — see [[chapter 3.3](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#33-radpro--usb-cdc-only)](#33-radpro--usb-cdc-only).

### 11.4 GM Factor Setup

The conversion factor CPS → µSv/h is set in the CurieBT web configuration interface.

`µSv/CPS = 60 / sensitivity [CPM/µSv/h]`

Example: SBM-20 (108 CPM/µSv/h) → factor = 60/108 = **0.5556 µSv/CPS**

---

## 12. Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| App won't connect | Device not paired | Pair in Settings → Bluetooth |
| Device not visible in BT | Deep sleep | Reset via EN/RST button |
| 0.00 CPS with radiation | Wrong GPIO 23 wiring | Check wiring, verify with voltmeter |
| Wrong VBAT value | Incorrect R1/R2 | Check R1/R2 in portal 192.168.4.1 |
| GPS not recording | Missing permission | Enable background location |
| Portal 192.168.4.1 not responding | 60s window expired | Reset module |
| RadPro not recognized | Wrong connection order | Power on RadPro → then USB |
| PNG export without map | No internet | Check connection |

---

## 13. Technical Specifications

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