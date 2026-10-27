# rf-bridge — runbook

ESP32-C3 + CC1101 bridging 433.92 MHz Claro Whisper DC ceiling fans into Home
Assistant via ESPHome. This captures the hardware bring-up state and the gotchas
that cost time, so a fresh session (or a future me) can resume without re-learning
them. Decode details: [`PROTOCOL.md`](PROTOCOL.md). Raw codes: [`captures/BUTTONS.md`](captures/BUTTONS.md).

## What's here

| File | What it is |
|------|------------|
| `esphome/rf-bridge.yaml` | **Authoritative, hardware-verified fan config.** Flash this. |
| `esphome/claro-fans.yaml` | Older name. A parallel session's Xiaomi-lightbar (nRF24) work is layered on it, **uncommitted**. Superseded for fans; see "Open items". |
| `esphome/secrets.yaml` | WiFi creds. **gitignored** — recreate it (see Flashing). |
| `PROTOCOL.md`, `captures/` | Decoded protocol + captured button codes. |
| GitHub issues #1–#8 | The wayfinder map — the whole decision trail (all closed). |

## Hardware

- Board: **ESP32-C3 SuperMini**. Device name `rf-bridge`, last seen at DHCP **192.168.1.117** (may change).
- Radio: **CC1101** 433 MHz with SMA antenna.
- Two fans, individually addressed: **Office = `0x3123`**, **Spare = `0x9221`**.

### Wiring — CC1101 → ESP32-C3 (VERIFIED)

| CC1101 | ESP32-C3 | |
|--------|----------|--|
| VCC    | **3V3**  | 3.3 V only — 5 V kills it |
| GND    | GND      | |
| SCK    | GPIO4    | |
| **MISO** | **GPIO6** | ⚠️ swapped vs the first diagram — see gotcha #1 |
| **MOSI** | **GPIO5** | ⚠️ |
| CSN    | GPIO7    | |
| GDO0   | GPIO3    | TX data |
| GDO2   | GPIO10   | RX data |

## Current status (honest)

- ✅ Flash + boot: fine.
- ✅ CC1101 responds over SPI **after the MISO/MOSI fix** (was `Chip ID: 0x0000`).
- ✅ Transmit path up: no more "Failed to enter TX state".
- ⚠️ **Physical fan control not yet confirmed by a human.** Last session ended waiting
  on a HA button-press test. First thing to verify on resume.
- ❌ **RX / state-sync not working.** Chip ID reads an odd `0x9333` and the log repeats
  "Failed to enter RX state". Both point to a **marginal MISO contact** (writes/TX fine,
  reads garbled). Reseat or solder the MISO (GPIO6) line — see gotcha #2.
- HA: device joined WiFi and was added. Sub-devices **Office** / **Spare** —
  reload the ESPHome integration in HA to see them split out.

## Flashing

Needs the `esphome` CLI (`pip install esphome` / `brew`) and `esphome/secrets.yaml`:

```yaml
# esphome/secrets.yaml  (gitignored)
wifi_ssid: "YourSSID"
wifi_password: "YourPassword"
```

```bash
cd esphome
esphome run rf-bridge.yaml --device /dev/cu.usbmodem2101   # USB (first flash)
esphome run rf-bridge.yaml --device 192.168.1.117          # OTA (after it's on WiFi)
```

Verify on boot: a non-`0x0000` Chip ID and **no** "Failed to enter TX state". Then
press **Office → Fan** (a speed) or **Office → Light** in HA and watch the fan.

## Bring-up gotchas (the expensive lessons)

1. **`Chip ID: 0x0000` = MISO/MOSI swapped (or no power).** The first diagram had the
   pair backwards. Correct is `mosi_pin: GPIO5`, `miso_pin: GPIO6`. If still zero after
   swapping, check VCC is actually 3.3 V at the module (unpowered reads `0x0000` too).
2. **Odd Chip ID (`0x9333`) + "Failed to enter RX state" while TX works = marginal MISO.**
   TX doesn't use the read-back line; the Chip-ID read and RX-state confirmation do. A
   loose dupont on MISO gives exactly this. Reseat; if it persists, solder a short
   solid-core (Cat5) MISO lead and/or drop the SPI clock.
3. **Do NOT set `gdo0_pin:` on the `cc1101:` block.** With dual-pin wiring it triggers
   ESPHome issue #16876 (TX emits no RF). The config leaves it off deliberately.
4. **Inline-flow `- script.execute: { id: ..., ... }` breaks ESPHome's YAML parser.**
   Use block style (`- script.execute:` then indented keys).
5. **Power split for the second radio:** a bare nRF24 wants 3.3 V + decoupling caps;
   the **YL-105 adapter wants 5 V** (its AMS1117 regulator drops ~1.1 V).

## Open items / next steps

1. **Confirm physical fan control** from HA (the one unverified link).
2. **Fix the marginal MISO** to unlock RX state-sync (HA tracking the physical remotes).
3. **Xiaomi lightbar (nRF24) is a separate, uncommitted WIP:** `esphome/components/xiaomi_lightbar/`
   + `LIGHTBAR-PROTOCOL.md`, integrated into `claro-fans.yaml` (not `rf-bridge.yaml`).
   nRF shares the SPI bus (MOSI GPIO5, MISO GPIO6); its config uses CE `GPIO0`, which is a
   C3 boot-strapping pin — prefer **GPIO21**. Reconcile the two fan configs and fold the
   lightbar into `rf-bridge.yaml` once its hardware is verified.
