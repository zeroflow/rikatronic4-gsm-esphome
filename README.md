# Rikatronic4 GSM port with ESPHome

Read the status of a RIKA wood stove with the **Rikatronic4** controller in Home Assistant, locally and without a
SIM card. An ESP32 plugs into the internal GSM connector and pretends to be RIKA's optional GSM modem.

```
STANDBY - FLAME: 20C
```

That is the stove answering over Wi-Fi. This repository holds the ESPHome package and the notes on how the
undocumented connector was worked out.

> **Preview.** Tested on one cold stove so far. A real burn, and with it the "add wood" message, is still to come. The
> package compiles in this form, but the stove itself runs a board-specific version of the same code.

> Unofficial hobby project, not affiliated with or endorsed by RIKA. This is a solid fuel appliance with mains voltage
> inside. You work on it at your own risk, and it may affect your warranty. Read [Safety](#safety) first.

![Main board with the empty J3 header next to the display connector J2](docs/images/board-j3.jpg)

## What works

| | Status |
|---|---|
| Flame temperature, state `STANDBY` and `CHECK` | seen on the stove |
| Storing a number for fault messages (`TEL`) | seen on the stove |
| Setting the stove clock from NTP, by button | seen on the stove |
| Reconnecting and setting the clock after a power cut | tested |
| Setting the clock daily | built in, **not tested yet** |
| `BURN`, `ECO`, `IGNIT`, `INSERT SPLIT LOG` (time to add wood) | documented by RIKA, **not seen yet** |
| Fault messages `F03`, `F06`, `F07`, `F08` | documented by RIKA, **not seen yet** |
| Fault sensor, stop after a wrong code, status extra | runs on the cold stove, but only triggered with simulated replies so far |
| Igniting the stove | left out on purpose |

Tested on one stove: RIKA SOL R4, main board B17681, label `USB14 E1`, `BV1.00 / AV1.00`. RIKA's declaration of
conformity lists the same board for NEX, SWING and IDEA MULTIAIR. Those are untested.

Your stove needs a `GSM` item in its SETUP menu.

## The connector

J3 on the main board, a 4-pin header that is empty without the GSM kit. Counted from left to right as mounted in the
stove. Check pin 2 against ground before you trust the orientation.

| J3 | Signal | Level |
|---|---|---|
| 1 | Modem supply | **24.6 V, always on. Never connect it to the ESP** |
| 2 | GND | connected to the housing and mains earth |
| 3 | Stove TX | 0/5 V, 115200 8N1, **inverted** (idle is 0 V) |
| 4 | Stove RX | same format, driven with 0/5 V |

An ESP32 pin does not tolerate 5 V. See [docs/hardware.md](docs/hardware.md) for the interface circuit.

## Quick start

1. Build the interface from [docs/hardware.md](docs/hardware.md).
2. Copy `secrets.yaml.example` to `secrets.yaml` and fill it in.
3. Set the pins and your time zone in `example.yaml`, then run `esphome run example.yaml`.
4. Check the idle level before you connect the stove: the line to J3-4 must sit at about 0 V.
5. Switch off and unplug the stove, connect J3, power everything up again.
6. In SETUP, set `GSM` to `ON`. The display leaves `WAIT` once the modem is accepted. Enter your 4-digit code.

Within a minute `Flame temperature` and `State` appear.

**Fault messages:** the stove only sends them to a stored number. Call the action `register_tel` once. It stores the
dummy number from the package in the stove. Nothing is ever sent over a mobile network.

## Entities

| Entity | Meaning |
|---|---|
| Flame temperature | combustion chamber temperature in °C |
| State | first part of the status message, or `NO DATA` after 3 minutes without an answer |
| Reload wood | on while the state is `INSERT SPLIT LOG` |
| Status extra | what the stove adds after the temperature, such as fans or a reminder. Usually empty |
| Fault | on after a fault code such as `F06`. Stays on until you press "Clear fault" or the ESP restarts |
| Last fault | text of the last fault |
| SMS code rejected | the stove refused the code three times in a row. No more messages are sent |
| Last message | everything that is not a status, such as faults and confirmations |
| Stove link | the stove is polling the emulated modem |
| Set stove clock | button, sends the current time to the stove |
| Clear fault | button, only resets the sensor. Acknowledge the fault at the stove itself |

**Code rejected?** Correct `sms_code` and flash again, or correct the code at the stove and call the action `query_now`. It allows
one new try.

The clock is also set every day at 03:30 and after a power cut. If you use the stove's own ignition timer, it follows this
clock, so check the time zone.

## Safety

- Unplug the stove and let it cool down before you open it. The main board carries 230 V.
- Isolate J3-1. 24 V on a neighbouring pin can destroy the controller.
- Do not touch the igniter, air flaps, door switch or flame sensor wiring.
- Keep the ESP and its cables out of the hot zone, and do not use PLA for a case.
- The package has no ignition command. RIKA requires the operator to supervise automatic ignition when the chimney is
  shared, and nobody can see from Home Assistant what is in the combustion chamber.
- This is not a safety device. Do not rely on it for fire or smoke alarms.

## Documentation

- [Investigation](docs/investigation.md): how the connector was found, with the dead ends
- [Hardware](docs/hardware.md): levels, interface circuit, power
- [Protocol](docs/protocol.md): AT dialogue, messages, timing
- [Command research](docs/command-research.md): which commands exist, and where we looked
- [Traces](docs/traces): the recorded dialogue

## Related projects

These cover **pellet** stoves. Their connectors and commands differ, but the modem dialogue is similar and gave this
project its starting point.

- [n-serrette/esphome_rika_gsm](https://github.com/n-serrette/esphome_rika_gsm)
- [fritzzetik/rika-serial-homeassistant](https://github.com/fritzzetik/rika-serial-homeassistant)

## License

GPL-3.0, see [LICENSE](LICENSE). RIKA and Rikatronic are names of their respective owner. RIKA's manuals are not included.
