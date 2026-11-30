# ComfoAir 180 + ComfoSense + Home Assistant

[![ESPHome 2026.6.5 build](https://github.com/samumar82/esphome-comfoair/actions/workflows/bridge-esphome-compile.yml/badge.svg)](https://github.com/samumar82/esphome-comfoair/actions/workflows/bridge-esphome-compile.yml)
[![Python lint](https://github.com/samumar82/esphome-comfoair/actions/workflows/pylint.yml/badge.svg)](https://github.com/samumar82/esphome-comfoair/actions/workflows/pylint.yml)
## The ESP32 bidirectional bridge

**Keep your original ComfoSense wall controller. Add full Home Assistant control. Keep both in sync.**

This project documents my working ESP32-based integration for the **Zehnder ComfoAir 180** ventilation unit and its original **ComfoSense** control panel.

The key feature is **a true two-way serial bridge**, rather than simply replacing the physical controller with Home Assistant:

- **Change ventilation speed on ComfoSense** → ComfoAir 180 responds → **Home Assistant updates**.
- **Change ventilation speed in Home Assistant** → ComfoAir 180 responds → **ComfoSense display updates too**, without touching the panel.
- In my installation, the panel typically reflects Home Assistant changes in **about 4–5 seconds**.

> **Tested in a real installation:** Zehnder ComfoAir **180**, ComfoSense, ESP32-WROOM-32D, ESPHome **2026.6.5**. Compatibility with other units or panels has not yet been validated for this combined bridge.

---

## Why I built it

I wanted the **best of both worlds**: keep the reliable, familiar **ComfoSense** controller on the wall, while exposing the ComfoAir 180 to Home Assistant for monitoring, control and automations.

Simply controlling fan speed from Home Assistant was not enough. The original panel needed to **stay aware of changes made from Home Assistant**, and a speed change on ComfoSense also needed to appear correctly in HA.

This was the missing piece — and the main reason for this project.

## How the bridge works

```text
                              HOME ASSISTANT
                           Fan control • Sensors
                             Climate • Automations
                                    │
                              ESPHome native API
                                    │
                              Wi-Fi connection
                                    │
                           ┌──────────────────┐
                           │ ESP32-WROOM-32D  │
                           │                  │
                           │  Svenar ESPHome  │
                           │  ComfoAir driver │
                           │        +         │
                           │ ComfoSense UART  │
                           │  bridge / proxy  │
                           └──────┬─────┬─────┘
                                  │     │
                          UART 1  │     │  UART 2
                                  │     │
                       MAX3232    │     │    MAX3232
                                  │     │
                         ┌────────┘     └─────────┐
                         │                        │
                  ZEHNDER COMFOAIR 180      COMFOSENSE
                    Ventilation unit       Original wall panel

        Home Assistant ↔ ESP32 ↔ ComfoAir ↔ ESP32 ↔ ComfoSense
                  Two-way fan-speed synchronization
```

The ESP32 connects to **two independent serial interfaces**. It speaks to the ventilation unit using the modern ComfoAir ESPHome component and proxies the original ComfoSense communication, coordinating both traffic streams.

### The essential synchronization fix

During development, **ComfoSense → Home Assistant** already worked, while **Home Assistant → ComfoSense** did *not*: the ventilation unit changed speed, but the wall panel display remained unchanged.

The working solution was to forward **complete, validated response frames** back to ComfoSense, following the approach used by Julianpas, rather than forwarding serial data byte by byte.

**Result:** both controllers now work together, with the physical panel updating after changes made in Home Assistant.

## My real hardware setup

| Component | My configuration |
|---|---|
| Ventilation unit | **Zehnder ComfoAir 180** |
| Physical controller | **Original Zehnder ComfoSense** — retained and fully usable |
| ESP32 board | **ESP32-WROOM-32D** |
| Serial level conversion | **MAX3232-based RS232 ↔ TTL converters** for both interfaces |
| ComfoAir UART | **ESP32 RX GPIO16 / TX GPIO17** |
| ComfoSense UART | **ESP32 RX GPIO25 / TX GPIO26** |
| UART speed | **9600 baud** |
| Power | ComfoAir 12 V supply → regulated ~5 V step-down → ESP32 5 V input |
| Software | **ESPHome 2026.6.5** (ESP-IDF) |
| Integration | **Home Assistant via native ESPHome API** |

> **Important electrical warning:** use proper RS232-to-3.3 V TTL level conversion; never attach RS232 voltages directly to ESP32 GPIO pins. Check your converter's TX/RX labeling and power requirements — module pin labels are not standardized. The wiring above describes **my tested setup**, not a universal Zehnder pinout.

## What works on my ComfoAir 180

| Function | Verified behavior |
|---|---|
| ComfoSense → ComfoAir | ✅ Original panel controls ventilation speed |
| ComfoSense → Home Assistant | ✅ HA reflects fan-speed changes |
| Home Assistant → ComfoAir | ✅ HA controls ventilation speed |
| Home Assistant → ComfoSense | ✅ Original panel display follows HA changes |
| Panel update time | Typically **4–5 seconds** |
| Temperature sensors | ✅ Outdoor, supply, return and exhaust |
| Home Assistant Climate entity | ✅ Current temperature and comfort setpoint are separate |
| Current Climate temperature | ✅ Uses the **return-air temperature** (e.g. 21 °C) |
| Comfort temperature setpoint | ✅ Remains independent (e.g. 23 °C) |
| No enthalpy option installed | ✅ Avoids a misleading `-20 °C` reading |
| Preheating indication | ✅ No spurious on/off oscillation observed |

The rest of Svenar's ComfoAir monitoring and controls remain part of the integration, including ventilation levels, bypass, fan speed, operating hours and other supported values.

## Production-quiet profile (HA-friendly)

The default bridge profile is intentionally quiet while preserving existing controls:

- Raw `comfosense_trace` logging was **removed from the compiled C++ sources**. Normal serial frame forwarding, checksum validation, arbitration and panel synchronization are unchanged.
- ESPHome logger uses `WARN` and disables UART0 console output; warnings and errors remain available through ESPHome logging. This does **not** change the two 9600-baud device UARTs.
- Wi-Fi, uptime and ESPHome version appear as **diagnostic** entities, rather than regular operating controls.
- The optional Developer Mode select is a **disabled-by-default diagnostic** HA entity, not deleted.
- The eight rarely changed ventilation-level calibration numbers are marked **configuration** entities and update every **30 seconds** instead of 5; manual changes might take up to 30 s to appear in HA.
- Fan speed, Climate, temperature measurements, the physical ComfoSense panel, and OTA retain their existing functions and polling. The native API now requires encryption; the standalone HTTP web server is removed.

**Rollout caution:** CI verifies compilation, not physical operation. After any OTA installation, confirm both directions on the **actual ComfoSense display** and make sure no `COMM ERROR` appears.

## Secure local deployment (November 2026)

The default proxy configuration now requires native API encryption, retains authenticated OTA and a password-protected recovery AP, and removes the standalone HTTP web server. Configure your own Wi-Fi (preferably a dedicated IoT network), not a hardcoded network or address. Permit HA to reach TCP 6053 and allow TCP 3232 only from an administrative host during maintenance. See [security notes](SECURITY.md) for migration and recovery.

On 2026-11-30 the owner tested a corresponding locally compiled ESPHome 2026.6.5 firmware on an isolated IoT network: bidirectional fan-speed control, HA availability, manual override and restoration of the original speed passed; the HA registry retained all 96 entries with zero differences. Administrative OTA connectivity was verified during maintenance and blocked afterward. Full automatic scheduling, recovery AP operation and complete isolation were not exhaustively tested. These results refer to the owner's local build, not a byte-identical public binary.

## Device compatibility

**Confirmed on this combined bridge implementation:**
- **Zehnder ComfoAir 180 + ComfoSense** — working installation.

Svenar's upstream repository lists additional ComfoAir, ComfoD, WHR and ComfoAir Q models. **That does not mean this two-UART ComfoSense bridge has been tested on all of them.** Other owners are welcome to report successful or unsuccessful combinations.

## Installation: the complete ComfoSense bridge

**The bidirectional proxy source and ESPHome configuration are included in this fork.** Use:

- [`comfoair_svenar_proxy.yaml`](comfoair_svenar_proxy.yaml) — complete two-UART configuration, including all Svenar climate and monitoring entities.
- [`components/comfoair_ca/`](components/comfoair_ca/) — patched Svenar component, the `comfosense_bridge.h` proxy and all sensor fixes.
- [`secrets.example.yaml`](secrets.example.yaml) — placeholder file to copy privately as `secrets.yaml`.

```powershell
# With ESPHome 2026.6.5 installed, from the cloned repository root:
Copy-Item .\secrets.example.yaml .\secrets.yaml
# Edit secrets.yaml with your personal credentials (never commit it).
py -3 -m esphome config .\comfoair_svenar_proxy.yaml
py -3 -m esphome compile .\comfoair_svenar_proxy.yaml
```

The upstream `comfoair_ca.yaml` is preserved but **does not enable the ComfoSense bridge**. Do not use it for a two-UART installation.

Read the [installation guide](docs/INSTALLATION.md), [hardware notes](docs/HARDWARE.md), [architecture](docs/ARCHITECTURE.md), [regression tests](docs/TESTING.md), and [security notes](SECURITY.md) before flashing.

**Verification status:** the patch sequence and behavior were proven on the owner's real ComfoAir 180. This fork was reconstructed from those patch scripts and upstream files. A **clean ESPHome 2026.6.5 configuration validation and firmware compilation passed on GitHub Actions** ([build run](https://github.com/samumar82/esphome-comfoair/actions/runs/41348538276)). The repository is still a community beta, not a certified firmware binary, and a byte-for-byte comparison with the owner's final Windows build has not been performed.

## Credits

This project combines and builds upon excellent open-source work:

- **[Svenar — esphome-comfoair](https://github.com/svenar-iot/esphome-comfoair):** the modern ESPHome ComfoAir integration, sensors and Climate controls.
- **[Julianpas — esphome-comfoair](https://github.com/julianpas/esphome-comfoair):** the reference ComfoSense proxy and the complete-frame forwarding behavior essential to this bridge.
- **[Wichers — esphome-comfoair](https://github.com/wichers/esphome-comfoair):** the original project lineage of the Julianpas fork.

This repository is a **community fork of Svenar**, and is not affiliated with Zehnder or the upstream authors. Source code remains under the **[GNU GPL v3.0](LICENSE)** license, with the original authors and notices retained.

---

**The goal:** one ComfoAir 180, two fully usable control interfaces — **ComfoSense on the wall and Home Assistant in the smart home**, kept in sync by a single ESP32 bridge.
