# Padel Court Automation — Parts Selection Guide
### Lighting & Access Control System

> **Critical Safety Note — Lock Behavior on Power Loss:**
> All lock options in this guide are **Fail-Safe (Fail-Open)** type. This means the lock **releases and allows entry** when power is cut or lost. This is both a safety requirement (emergency egress) and your stated requirement. Do NOT accidentally purchase Fail-Secure locks for this application.

---

## Table of Contents
1. [System Overview](#1-system-overview)
2. [Controllers / Brains](#2-controllers--brains)
3. [Lighting Control](#3-lighting-control)
4. [Lock / Access Control](#4-lock--access-control)
5. [Power Supply & UPS](#5-power-supply--ups)
6. [Wiring & Infrastructure](#6-wiring--infrastructure)
7. [User Interface / Access Methods](#7-user-interface--access-methods)
8. [Recommended Build Combinations](#8-recommended-build-combinations)
9. [Wiring Diagram Reference](#9-wiring-diagram-reference)

---

## 1. System Overview

```
[Booking/App/Keypad]
        |
  [Controller/PLC]
     /        \
[Lighting]   [Lock]
 Contactors   Fail-Safe EM Lock or Electric Strike
```

The system allows:
- Automated lighting activation when a court is booked/occupied
- Time-limited or booking-triggered door/gate unlock
- Remote override capability
- Safe state on power failure (lights off, lock open)

---

## 2. Controllers / Brains

Choose **one** controller tier based on your technical skill and feature needs.

---

### Option A — Raspberry Pi 4 (DIY, Most Flexible)
| Property | Detail |
|----------|--------|
| **Model** | Raspberry Pi 4 Model B — 2GB RAM |
| **Approx. Cost** | €45–65 |
| **I/O** | GPIO pins via relay HAT add-on |
| **Connectivity** | WiFi, Ethernet, Bluetooth |
| **Software** | Home Assistant, Node-RED, custom Python |
| **Skill Level** | Medium–High |
| **Best For** | Full custom control, integration with booking systems |

**Required Add-ons:**
- Relay HAT (e.g., Waveshare 4-channel relay HAT) — ~€20
- MicroSD card 32GB — ~€8
- Official PSU 5V/3A USB-C — ~€10

---

### Option B — ESP32-based Controller (Budget DIY)
| Property | Detail |
|----------|--------|
| **Model** | ESP32 DevKit v1 + relay module |
| **Approx. Cost** | €10–20 total |
| **I/O** | GPIO, up to 4 relay channels |
| **Connectivity** | WiFi, Bluetooth |
| **Software** | ESPHome (easy YAML config), custom Arduino/MicroPython |
| **Skill Level** | Medium |
| **Best For** | Simple timer-based or MQTT-triggered automation |

**Required Add-ons:**
- 4-channel 5V relay module — ~€5
- 5V USB power adapter — ~€5
- ESPHome flashed via USB (free software)

---

### Option C — Shelly Pro 2PM (Commercial-Grade, Plug-and-Play)
| Property | Detail |
|----------|--------|
| **Model** | Shelly Pro 2PM |
| **Approx. Cost** | €35–50 |
| **I/O** | 2 relay outputs (up to 25A each), inputs |
| **Connectivity** | WiFi, LAN, MQTT, REST API |
| **Software** | Shelly Cloud app, Home Assistant integration, scripting |
| **Skill Level** | Low–Medium |
| **Best For** | Quick deployment, remote app control, no server needed |

> Note: You may need 2 units — one for lighting relays, one for the lock circuit.

---

### Option D — Siemens LOGO! 8 PLC (Industrial / Most Reliable)
| Property | Detail |
|----------|--------|
| **Model** | Siemens LOGO! 8.3 — 6ED1052-1FB08-0BA1 |
| **Approx. Cost** | €150–200 |
| **I/O** | 8 digital inputs, 4 relay outputs (expandable) |
| **Connectivity** | Ethernet, web interface, LOGO! Soft Comfort software |
| **Software** | LOGO! Soft Comfort (free programming software) |
| **Skill Level** | Low–Medium (ladder logic / FBD) |
| **Best For** | Multi-court facilities, industrial reliability, 24/7 operation |

**Expansion Modules (if needed):**
- LOGO! DM8 12/24R — adds 4 in / 4 relay out — ~€70

---

## 3. Lighting Control

### 3A — Contactors (for High-Power Court Lights)

Padel court floodlights are typically 400W–2000W per fixture. A standard relay module cannot handle this — use **contactors**.

#### Option A1 — Schneider Electric LC1D09 Contactor
| Property | Detail |
|----------|--------|
| **Model** | Schneider LC1D09M7 (9A, 220V coil) |
| **Approx. Cost** | €25–40 each |
| **Load Rating** | 9A / 4kW at 400V (per phase) |
| **Coil Voltage** | 220V AC (order M7 suffix) or 24V DC (BD suffix) |
| **Control** | Triggered by controller relay output |
| **Best For** | Standard 3-phase or single-phase court lighting |

> Order one contactor per lighting zone/circuit.

---

#### Option A2 — ABB AF09 Contactor
| Property | Detail |
|----------|--------|
| **Model** | ABB AF09-30-10-13 |
| **Approx. Cost** | €30–45 each |
| **Load Rating** | 9A AC3 |
| **Coil Voltage** | 100–250V AC/DC (universal coil, very convenient) |
| **Control** | Controller relay output |
| **Best For** | Flexible coil voltage, industrial grade |

---

#### Option A3 — Shelly 3EM (Smart Energy Monitoring + Control)
| Property | Detail |
|----------|--------|
| **Model** | Shelly 3EM |
| **Approx. Cost** | €60–80 |
| **Function** | 3-phase energy monitoring + relay switching |
| **Max Current** | 120A per phase (with CT clamps) |
| **Connectivity** | WiFi, MQTT, REST API |
| **Best For** | Monitoring energy use per court + remote switching |

---

### 3B — Smart Relay / Dimmer (for Low-Power LED Panels)

If using lower-power LED panels (e.g. walkway lights, reception):

#### Option B1 — Shelly Plus 1PM
| Property | Detail |
|----------|--------|
| **Model** | Shelly Plus 1PM |
| **Approx. Cost** | €15–22 |
| **Load Rating** | 16A / 3680W (single phase) |
| **Connectivity** | WiFi, Home Assistant, MQTT |
| **Best For** | Single circuit LED switching, easy app control |

---

#### Option B2 — Sonoff POW Elite
| Property | Detail |
|----------|--------|
| **Model** | Sonoff POW Elite 20A |
| **Approx. Cost** | €18–25 |
| **Load Rating** | 20A |
| **Connectivity** | WiFi, eWeLink app, MQTT (with Tasmota firmware) |
| **Best For** | Budget option with power monitoring |

---

## 4. Lock / Access Control

> **CRITICAL: All options below are FAIL-SAFE (Fail-Open)**
> They unlock automatically when power is removed. Verify this when purchasing — always look for "Fail-Safe" or "NO" (Normally Open) in the product specification.

---

### Option A — Electromagnetic Lock (Magloc / EM Lock) — FAIL-SAFE

**How it works:** An electromagnet holds a steel plate on the door. Power = locked. No power = open.

#### Option A1 — BEA Maglock 600 lbs Fail-Safe
| Property | Detail |
|----------|--------|
| **Model** | Generic 600 lbs EM Lock (12/24V DC) |
| **Approx. Cost** | €40–70 |
| **Holding Force** | 600 lbs (272 kg) |
| **Voltage** | 12V DC or 24V DC |
| **Current Draw** | ~500mA at 12V |
| **Fail-Safe** | YES — releases on power loss |
| **Best For** | Gates, swing doors, simple installations |
| **Search Terms** | "600lb fail safe electromagnetic lock" |

**Wiring:** Controller relay → Lock PSU → EM Lock coil

---

#### Option A2 — Securitron M62 Maglock
| Property | Detail |
|----------|--------|
| **Model** | Securitron M62 (650 lbs) |
| **Approx. Cost** | €80–120 |
| **Holding Force** | 650 lbs (295 kg) |
| **Voltage** | 12V or 24V DC |
| **Fail-Safe** | YES |
| **Best For** | Higher security, quality brand, commercial use |

---

### Option B — Electric Strike — FAIL-SAFE (Normally Open)

**How it works:** Replaces the door strike plate. When powered, it holds the latch. When power is removed, the latch can pass freely (door opens).

> Look for **"Fail-Safe" or "Normally Open (NO)"** electric strike — NOT "Fail-Secure" or "NC".

#### Option B1 — Von Duprin 6211 Electric Strike (Fail-Safe)
| Property | Detail |
|----------|--------|
| **Model** | Von Duprin 6211FS-24V |
| **Approx. Cost** | €120–180 |
| **Voltage** | 24V DC |
| **Fail-Safe** | YES (FS suffix = Fail-Safe) |
| **Compatible With** | Standard mortise locks, cylindrical locks |
| **Best For** | Padel court entrance doors with existing handle/lock hardware |

---

#### Option B2 — Alpro EA100 Electric Strike (Fail-Safe)
| Property | Detail |
|----------|--------|
| **Model** | Alpro EA100-12FS |
| **Approx. Cost** | €50–90 |
| **Voltage** | 12V DC |
| **Fail-Safe** | YES |
| **Compatible With** | Most standard door frames |
| **Best For** | Budget-friendly, easy to install |

---

#### Option B3 — HES 9600 Electric Strike (Fail-Safe)
| Property | Detail |
|----------|--------|
| **Model** | HES 9600-12/24D-630 |
| **Approx. Cost** | €80–130 |
| **Voltage** | 12V or 24V DC |
| **Fail-Safe** | YES |
| **Best For** | Indoor padel courts, hollow metal frames |

---

### Option C — Motorized Gate Lock / Solenoid Bolt — FAIL-SAFE

For outdoor padel court gates or sliding doors:

#### Option C1 — Fail-Safe Solenoid Bolt Lock
| Property | Detail |
|----------|--------|
| **Type** | Solenoid bolt, Fail-Safe (retracted when powered) |
| **Approx. Cost** | €30–60 |
| **Voltage** | 12V DC |
| **Fail-Safe** | YES — bolt retracts (unlocks) on power loss |
| **Best For** | Gates, sliding doors |
| **Search Terms** | "fail safe solenoid bolt lock 12V" |

---

#### Option C2 — CDVI ATRIUM Electric Lock (Gate)
| Property | Detail |
|----------|--------|
| **Model** | CDVI Gate Lock |
| **Approx. Cost** | €60–100 |
| **Voltage** | 12/24V DC |
| **Fail-Safe** | YES (select fail-safe model) |
| **Best For** | Outdoor padel gates, weatherproof |

---

## 5. Power Supply & UPS

### 5A — Lock Power Supply (12V or 24V DC)

#### Option A1 — Meanwell DR-60-12
| Property | Detail |
|----------|--------|
| **Model** | Meanwell DR-60-12 |
| **Approx. Cost** | €20–35 |
| **Output** | 12V DC, 5A (60W) |
| **Mount** | DIN rail |
| **Best For** | Powering 1–3 EM locks or electric strikes |

---

#### Option A2 — Meanwell DR-60-24
| Property | Detail |
|----------|--------|
| **Model** | Meanwell DR-60-24 |
| **Approx. Cost** | €20–35 |
| **Output** | 24V DC, 2.5A (60W) |
| **Mount** | DIN rail |
| **Best For** | 24V locks and control systems |

---

### 5B — UPS / Battery Backup

> A UPS keeps the lock powered during a mains power outage. However, since your requirement is **Fail-Safe (open on power loss)**, a UPS would actually keep the lock **locked** during a brief outage — which may or may not be desired. See the design note below.

**Design Decision:**
| Scenario | With UPS | Without UPS |
|----------|----------|-------------|
| Brief power blip (seconds) | Lock stays locked ✓ | Lock opens momentarily ✗ |
| Extended outage | Lock stays locked until battery dies, then opens | Lock opens immediately |
| Power-out = emergency egress | UPS delays open — may be safer | Opens immediately — always safe |

**Recommendation:** Do NOT use a UPS on the lock circuit if your goal is "open on power outage." The Fail-Safe lock alone satisfies your requirement.

If you want UPS only for the controller (not the lock), to keep automation logic running:

#### Option B1 — APC BE600M1 UPS
| Property | Detail |
|----------|--------|
| **Model** | APC Back-UPS BE600M1 |
| **Approx. Cost** | €60–90 |
| **Capacity** | 600VA / 330W |
| **Best For** | Keeping controller, router, and access reader online |

---

## 6. Wiring & Infrastructure

### 6A — Control Cable (Lock Wiring)

| Item | Spec | Approx. Cost |
|------|------|--------------|
| Low voltage cable (lock) | 2-core 0.75mm² shielded | €1–2/meter |
| Low voltage cable (sensors/inputs) | 4-core 0.5mm² | €0.80–1.50/meter |

---

### 6B — DIN Rail Enclosure

| Option | Model | Cost |
|--------|-------|------|
| Budget | Gewiss GW40006 IP65 300x400x150mm | €40–60 |
| Mid-range | Schneider NSYPLM43G IP66 400x300mm | €60–90 |

---

### 6C — Circuit Breakers & Fuses

| Item | Spec | Cost |
|------|------|------|
| MCB for lighting circuits | Schneider A9F74310 (10A, C-curve) | €8–15 each |
| MCB for lock circuit | 2A or 4A single pole | €6–10 |
| Fuse holder + fuse | 5×20mm, 2A (lock protection) | €3–5 |

---

## 7. User Interface / Access Methods

### Option A — PIN Keypad

#### A1 — Hikvision DS-K1T804MF Keypad
| Property | Detail |
|----------|--------|
| **Approx. Cost** | €40–70 |
| **Features** | PIN code, Mifare card reader |
| **Interface** | Wiegand output → controller input |
| **Best For** | Multi-user PIN codes per booking |

---

#### A2 — ZKTeco standalone keypad
| Property | Detail |
|----------|--------|
| **Model** | ZKTeco K2 Plus |
| **Approx. Cost** | €30–50 |
| **Features** | PIN + RFID card, 2000 user capacity |
| **Output** | Relay output (direct lock control) or Wiegand |
| **Best For** | Standalone use without separate controller |

---

### Option B — RFID / NFC Card Reader

#### B1 — ACM-204 Wiegand Reader
| Property | Detail |
|----------|--------|
| **Approx. Cost** | €20–35 |
| **Protocol** | Wiegand 26-bit |
| **Cards** | EM4100, Mifare |
| **Best For** | Connecting to controller with Wiegand input |

---

### Option C — Bluetooth / App Access

#### C1 — Nuki Smart Lock Pro (Retrofit)
| Property | Detail |
|----------|--------|
| **Approx. Cost** | €200–280 |
| **Features** | Bluetooth, WiFi, app-based time-limited access codes |
| **Best For** | Easy retrofit without rewiring, booking system integration via API |
| **Note** | Battery powered — add your own Fail-Safe lock for power-out behavior |

---

#### C2 — Tedee GO Smart Lock
| Property | Detail |
|----------|--------|
| **Approx. Cost** | €120–160 |
| **Features** | Bluetooth, temporary PINs, app control |
| **Best For** | Simple app-based access |

---

### Option D — QR Code / Time-Limited Access

| Component | Product | Cost |
|-----------|---------|------|
| QR Reader | Newland NLS-FR40 | €80–120 |
| Management | Custom booking system with API | Varies |

---

## 8. Recommended Build Combinations

### Build 1 — Budget DIY (1 Court, App-Controlled)
| Component | Choice | Estimated Cost |
|-----------|--------|----------------|
| Controller | ESP32 + ESPHome | €15 |
| Lighting relay | Shelly Plus 1PM | €20 |
| Lock | EM Lock 600 lbs Fail-Safe | €50 |
| Lock PSU | Meanwell DR-60-12 | €25 |
| Access | ZKTeco K2 Plus keypad | €40 |
| Enclosure + wiring | Generic IP65 box + cable | €30 |
| **Total** | | **~€180** |

---

### Build 2 — Mid-Range (1–2 Courts, Home Assistant)
| Component | Choice | Estimated Cost |
|-----------|--------|----------------|
| Controller | Raspberry Pi 4 + Relay HAT | €75 |
| Lighting contactor | Schneider LC1D09 × 2 | €60 |
| Smart switch | Shelly Plus 1PM (status/monitoring) | €20 |
| Lock | Alpro EA100 Electric Strike Fail-Safe | €70 |
| Lock PSU | Meanwell DR-60-12 | €25 |
| Access | Hikvision keypad + Wiegand | €60 |
| Enclosure + breakers | Schneider enclosure + MCBs | €80 |
| **Total** | | **~€390** |

---

### Build 3 — Commercial / Multi-Court (Industrial PLC)
| Component | Choice | Estimated Cost |
|-----------|--------|----------------|
| Controller | Siemens LOGO! 8 PLC | €180 |
| I/O expansion | LOGO! DM8 expansion | €70 |
| Lighting contactor | ABB AF09 × 4 (4 courts) | €160 |
| Energy monitoring | Shelly 3EM per court | €240 |
| Lock | Von Duprin 6211FS per court × 4 | €600 |
| Lock PSU | Meanwell DR-60-24 × 2 | €60 |
| Access | ZKTeco K2 Plus × 4 | €160 |
| UPS (controller only) | APC BE600M1 | €80 |
| Enclosure + wiring | Full DIN rail cabinet | €200 |
| **Total** | | **~€1,750** |

---

## 9. Wiring Diagram Reference

### Lock Circuit (Fail-Safe EM Lock)

```
230V Mains ──[ MCB 2A ]──► Lock PSU (12V DC)
                                    │
                              (+)   │   (-)
                               │         │
Controller Relay ─────►  [COM] ─ [NO] ─────► EM Lock (+) ─── EM Lock (-)
                                                                    │
                                                                   GND (PSU -)
```

- Relay **Normally Open (NO)** contact in series with lock supply
- Lock is powered (locked) when relay is closed (controller energized)
- Lock opens when: relay opens (controller command) OR mains power fails
- Both conditions result in a Fail-Safe open state ✓

---

### Lighting Circuit

```
230V Mains ──[ MCB 10A ]──► Contactor (A1 coil)
                                    │
Controller Relay ──────────────► Contactor Coil (A1-A2)
                                    │
Contactor Load Side ───────────► Court Floodlights (L1-T1)
```

---

## Parts Sourcing

| Supplier | Good For | Region |
|----------|----------|--------|
| RS Components (rs-online.com) | Schneider, ABB, Meanwell | EU/UK |
| Mouser Electronics | ESP32, Raspberry Pi, components | Global |
| Conrad Electronic | Everything DIY/industrial | EU |
| Elfa Distrelec | Industrial automation parts | EU |
| Amazon / eBay | Budget EM locks, ZKTeco keypads | Global |
| Nuki / Tedee official site | Smart lock kits | EU |

---

*Document version: 1.0 — March 2026*
*Always verify fail-safe behavior of lock products before purchasing by checking the product datasheet.*
