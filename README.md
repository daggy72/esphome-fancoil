# ESPHome Fancoil Controller

Smart 3-speed fancoil controller for Home Assistant, built on the **Athom 4CH ESP32 Relay Board**.
Replaces legacy mechanical slider controls with connected, proportional speed control driven by [Versatile Thermostat](https://github.com/jmcollin78/versatile_thermostat).

---

## Overview

Each fancoil unit has 4 relay outputs mapped as follows:

| Relay | GPIO | Function |
|-------|------|----------|
| 1 | GPIO27 | Fan Speed 1 — Low |
| 2 | GPIO14 | Fan Speed 2 — Medium |
| 3 | GPIO12 | Fan Speed 3 — High |
| 4 | GPIO13 | Valve (on/off) |

| Button | GPIO | Function |
|--------|------|----------|
| 1 | GPIO36 | Set speed 1 (hold 4s = factory reset) |
| 2 | GPIO39 | Set speed 2 |
| 3 | GPIO34 | Set speed 3 |
| 4 | GPIO35 | Toggle on/off |

**Interlocking:** Only one speed relay is ever energised at a time. All relays switch off before the new one turns on (break-before-make) to protect the fan motor windings.

**Valve logic:** Relay 4 (valve) opens automatically when the fan turns on and closes when it turns off.

---

## Hardware

- **Controller:** [Athom 4CH ESP32 Relay Board](https://www.athom.tech/blank-1/4ch-inching-self-lock-relay-for-esphome)
  - ESP32, preflashed with ESPHome
  - 4 × 10A relays
  - AC 90–250V input (no separate PSU needed)
  - DIN-rail mountable

---

## Repository Structure

```
esphome-fancoil/
└── fancoil-base.yaml   # Shared base config — edit this to update all devices
```

Each device has its own YAML in the ESPHome config directory on the NAS (not in this repo), containing only the device name and room, referencing this base via remote package.

---

## ESPHome Setup

### 1. Copy device YAMLs to ESPHome config directory

Place the 10 device files in `/volume1/docker/homeassistant/esphome/config/`.
Each file looks like this (e.g. `fancoil-01.yaml`):

```yaml
substitutions:
  name: "fancoil-01"
  friendly_name: "Fancoil 01"
  room: "OpenSpace"

packages:
  base:
    url: https://github.com/daggy72/esphome-fancoil
    ref: main
    file: fancoil-base.yaml
    refresh: 1d
```

The `refresh: 1d` means ESPHome checks GitHub for updates to the base config once a day.

### 2. Add secrets

Ensure `/volume1/docker/homeassistant/esphome/config/secrets.yaml` contains:

```yaml
wifi_ssid: "ff4.not"           # NoT VLAN — no internet access
wifi_password: "your-password"
fallback_password: "your-fallback-password"
api_encryption_key: "your-base64-key"
ota_password: "your-ota-password"
```

> **Network note:** Devices live on the NoT VLAN (10.0.30.0/24) with no internet access.
> Time syncs from Home Assistant over the API (no NTP needed).
> Ensure your firewall allows HA → 10.0.30.0/24 on port **6053** (API) and NAS → 10.0.30.0/24 on port **8266** (OTA).

### 3. Flash the firmware

For each device:
1. In the ESPHome dashboard, click the device → **Install** → **Manual download** → **OTA format**
2. Open `http://<device-ip>` in your browser
3. Upload the `.bin` file via the **OTA Update** section at the bottom of the page
4. After reboot, the device connects to the NoT WiFi and gets a new IP on 10.0.30.x

### 4. Updating all 10 devices

Edit `fancoil-base.yaml` in this repo, commit and push. Then in the ESPHome dashboard click **"Update All"** — each device fetches the new base from GitHub and updates itself over OTA.

```bash
git add fancoil-base.yaml
git commit -m "describe your change"
git push
```

---

## Home Assistant Setup

### Step 1 — Install Versatile Thermostat

Install via [HACS](https://hacs.xyz):
**HACS → Integrations → search "Versatile Thermostat" → Install**

Full documentation: [github.com/jmcollin78/versatile_thermostat](https://github.com/jmcollin78/versatile_thermostat)

### Step 2 — Configure Versatile Thermostat (per room)

Create one VT instance per room in **Settings → Devices & Services → Add Integration → Versatile Thermostat**:

- **Type:** `Over Switch` — point it at `switch.fancoil_0x_fancoil` *(or any switch; VT uses this for its TPI cycling)*
- **Room temperature sensor:** your room thermometer entity
- **Outdoor temperature sensor:** use the Open-Meteo weather integration (free, built into HA)
- **Enable Auto-TPI:** yes — this enables self-learning of the thermal coefficients for outdoor temperature compensation

> The TPI formula is:
> `on_percent = coef_int × (target − room_temp) + coef_ext × (target − outdoor_temp)`
> Auto-TPI learns `coef_int` and `coef_ext` over ~48 hours and keeps refining them.

Suggested entity naming:
- `climate.fancoil_01` (OpenSpace)
- `climate.fancoil_02` (OpenSpace)
- `climate.fancoil_03` (OpenSpace)
- `climate.fancoil_04` (MeetingRoom)
- `climate.fancoil_05` (MeetingRoom)
- `climate.fancoil_06` (CustomerService)
- `climate.fancoil_07` (CustomerService)
- `climate.fancoil_08` (Tania)
- `climate.fancoil_09` (Tania)
- `climate.fancoil_10` (Entrance)

### Step 3 — Add the speed control automation

This single automation handles all 10 fancoils. It passes VT's `on_percent` demand signal (0–100%) directly to the ESPHome fan entity as a percentage. ESPHome's `speed_count: 3` automatically maps this to the correct relay:

| VT on_percent | Fan speed | Relay |
|---------------|-----------|-------|
| 0% | Off | All off + valve closes |
| 1–33% | Speed 1 | Relay 1 |
| 34–66% | Speed 2 | Relay 2 |
| 67–100% | Speed 3 | Relay 3 |

Copy `fancoil_speed_control.yaml` to `/config/automations/` on your HA instance, then reload automations, or paste its contents into the HA automation editor.

```yaml
# fancoil_speed_control.yaml — excerpt
variables:
  fan_entity: "fan.{{ trigger.entity_id | replace('climate.', '') }}_fancoil"
  on_pct: "{{ trigger.to_state.attributes.on_percent | float(0) }}"

action:
  - if:
      - condition: template
        value_template: "{{ vt_mode == 'off' or on_pct <= 0 }}"
    then:
      - service: fan.turn_off
        target:
          entity_id: "{{ fan_entity }}"
    else:
      - service: fan.turn_on
        target:
          entity_id: "{{ fan_entity }}"
        data:
          percentage: "{{ on_pct | int }}"
```

The automation derives the fan entity name from the VT entity name automatically — no per-device configuration needed.

---

## Device Summary

| Device | Room | VLAN | Network |
|--------|------|------|---------|
| fancoil-01 | OpenSpace | NoT (30) | 10.0.30.x |
| fancoil-02 | OpenSpace | NoT (30) | 10.0.30.x |
| fancoil-03 | OpenSpace | NoT (30) | 10.0.30.x |
| fancoil-04 | MeetingRoom | NoT (30) | 10.0.30.x |
| fancoil-05 | MeetingRoom | NoT (30) | 10.0.30.x |
| fancoil-06 | CustomerService | NoT (30) | 10.0.30.x |
| fancoil-07 | CustomerService | NoT (30) | 10.0.30.x |
| fancoil-08 | Tania | NoT (30) | 10.0.30.x |
| fancoil-09 | Tania | NoT (30) | 10.0.30.x |
| fancoil-10 | Entrance | NoT (30) | 10.0.30.x |

---

## Useful Links

- [Athom 4CH Relay Board](https://www.athom.tech/blank-1/4ch-inching-self-lock-relay-for-esphome)
- [ESPHome Fan Component](https://esphome.io/components/fan/)
- [ESPHome Remote Packages](https://esphome.io/components/packages.html)
- [Versatile Thermostat](https://github.com/jmcollin78/versatile_thermostat)
- [Versatile Thermostat — Auto-TPI](https://github.com/jmcollin78/versatile_thermostat/blob/main/documentation/en/feature-autotpi.md)
- [Versatile Thermostat — Algorithms](https://github.com/jmcollin78/versatile_thermostat/blob/main/documentation/en/algorithms.md)
- [Open-Meteo weather integration (HA)](https://www.home-assistant.io/integrations/open_meteo/)
- [HACS](https://hacs.xyz)

---

*Maintained by [daggy72](https://github.com/daggy72) · Sales4.IT*
