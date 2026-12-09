# OBD-II Bluetooth (ELM327) for Home Assistant

[![hacs][hacs-badge]][hacs-url] [![Buy me a coffee][bmc-badge]][bmc-url]

Read live engine data from a **Bluetooth Classic ELM327-compatible OBD-II adapter** (OBDLink MX, Vgate, Veepeak and others) directly through Home Assistant's own Bluetooth radio. You don't need an extra bridge, add-on, MQTT or phone app.

Home Assistant's Bluetooth system (BlueZ) opens the adapter's serial (SPP/RFCOMM) link and hands it to the integration, so it works on Home Assistant OS, including on a Raspberry Pi.

> Unofficial. Not affiliated with or endorsed by OBD Solutions, LLC, ELM Electronics or any adapter maker. OBDLink is a trademark of OBD Solutions, LLC.

## How this differs

Most other ways to get OBD-II data into Home Assistant need something in between:

| Approach | What it needs |
|---|---|
| BLE integrations | A Bluetooth LE adapter, often plus an ESPHome Bluetooth proxy |
| Phone app bridges (Torque and similar) | A phone left in the vehicle running the app |
| Hardware bridges (WiCAN, ESP32 firmware) | A dedicated Wi-Fi/MQTT dongle or board |

This integration talks to **Bluetooth Classic** adapters (the OBDLink MX and LX, and most low-cost ELM327 adapters) directly from the Home Assistant host's own Bluetooth. No proxy, phone, MQTT broker or extra hardware.

## What you get

| Entity | Notes |
|---|---|
| Starter battery voltage | The adapter's own reading (`ATRV`). Works whenever the adapter is awake, even if the engine computer isn't answering. |
| Engine running | On when RPM > 0. Goes **unavailable** (not off) when the adapter can't be reached, so a dropped link never reads as "engine off". |
| Check engine light, stored trouble codes | From mode 01 PID 01. |
| Engine RPM, vehicle speed, engine load, throttle | |
| Coolant, oil, intake air and ambient temperature | |
| Fuel level, fuel rate | |
| Intake manifold and barometric pressure, mass air flow | |
| ECU voltage, run time since start | |
| Odometer | |
| Adapter connected | Diagnostic. |

The integration asks the vehicle which readings it supports and only polls those. On vehicles with several control modules (engine and transmission), it merges every module's answer. Readings your vehicle doesn't report stay unavailable; disable them if you like.

## Requirements

- Home Assistant OS or Supervised on Linux with BlueZ, and a working local Bluetooth adapter. The built-in Raspberry Pi Bluetooth works.
- A **Bluetooth Classic** (SPP) ELM327-compatible adapter. BLE-only and Wi-Fi adapters are not supported.
- The host's Bluetooth stack must support RFCOMM. The setup flow checks this and tells you if it doesn't.
- The adapter must be within Bluetooth range of the Home Assistant host itself. This integration was built for Home Assistant running in the vehicle (an RV or camper van, for example), where the host is always a few feet from the OBD-II port. It can also work with a vehicle parked close to your house, but range depends on walls, the vehicle's body and your Bluetooth hardware.

### ESPHome Bluetooth proxies are not supported

ESPHome Bluetooth proxies only relay Bluetooth LE. The adapters this integration supports (OBDLink MX and similar) use Bluetooth Classic serial (SPP/RFCOMM), which a proxy can't carry. That holds whether or not the adapter is paired. The integration always talks to the adapter through the Home Assistant host's own Bluetooth.

If your vehicle parks out of range, you can put a USB Bluetooth adapter on an extension cable closer to it, or use a Wi-Fi OBD-II bridge with a different integration.

## Install

### HACS

1. In HACS, search for **OBD-II Bluetooth (ELM327)**.
2. Install it and restart Home Assistant.

### Manual

Copy `custom_components/obd2_bluetooth/` to `/config/custom_components/obd2_bluetooth/` and restart Home Assistant.

## Set up

1. Turn the vehicle's ignition **on** so the adapter wakes up.
2. If your adapter has a pairing button, press it.
3. Go to **Settings → Devices & services → Add integration → OBD-II Bluetooth (ELM327)** and submit. Home Assistant scans for about 12 seconds.
4. Pick your adapter and submit. Home Assistant pairs with it, opens the serial link and checks that it answers.

You only pair once. After that, Home Assistant reconnects whenever the adapter wakes up.

## Behavior

- **Poll interval**: 5 s by default. Change it under the integration's **Configure** option (2–60 s).
- **Adapter asleep**: reconnect attempts back off from 15 s up to 5 min. Each failed attempt ties up the radio for about 5 s, which would otherwise disrupt Bluetooth LE scanning for your other devices.
- **One connection at a time**: while Home Assistant holds the link, phone apps can't connect to the adapter. Disable the integration entry to free it.

## Security

- **Read-only.** The integration only reads Mode 01 live data and the adapter voltage. It never clears codes, writes to the ECU or sends commands that change the vehicle.
- **Nothing secret is stored.** The config entry holds the adapter's Bluetooth address and model only. No passwords, tokens or cloud accounts.
- **Cheap ELM327 clones are open to anyone nearby.** Many stay discoverable and use a fixed PIN such as `1234` or `0000`, so anyone in Bluetooth range can connect while the ignition is on. Unplug the adapter when the vehicle is parked somewhere public, or use one that only pairs after a button press (the OBDLink MX and MX+ do this).

## Troubleshooting

| Setup error | Meaning |
|---|---|
| Can't open serial (RFCOMM) links | The host's kernel or BlueZ lacks RFCOMM. A direct connection isn't possible on that install. |
| Pairing failed | The adapter's pairing window closed. Put it back in pairing mode and try again. |
| Paired, link didn't open | The adapter is asleep. Turn the ignition on and retry. |

For more detail, add this to `configuration.yaml`, restart, and check the log:

```yaml
logger:
  logs:
    custom_components.obd2_bluetooth: debug
```

## Support

If this is useful to you, you can [buy me a coffee][bmc-url]. Bug reports and pull requests are welcome.

## License

MIT

[hacs-badge]: https://img.shields.io/badge/HACS-Custom-41BDF5.svg
[hacs-url]: https://hacs.xyz
[bmc-badge]: https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black
[bmc-url]: https://www.buymeacoffee.com/shelhart
