# Hardware

## Measurements on J3

Multimeter against J3-2, board B17681. Pins counted from left to right as mounted.

| J3 | Unpowered, to housing | Powered, GSM OFF | Powered, GSM ON |
|---|---|---|---|
| 1 | open | 24.6 V | not measured |
| 2 | 0.7 Ω | 0 V | 0 V |
| 3 | open | 0 V | 0 V idle, pulses to 5 V (logic analyzer) |
| 4 | open | 0 V | 0 V |

A multimeter shows 0 V on the data pins even while the stove transmits, because the bursts are too short.

Connector: **JST EH, 2.5 mm pitch, 4 circuits (unconfirmed)**. Mating housing `EHR-4`, contact `SEH-001T-P0.6`.

This is based on the label of the display cable (`JST EHR4/EHR5`), which plugs into J2 next to it, and on J3 having the
same shape as J2. An EHR-4 has not been plugged into J3 yet. JST XH has the same pitch but a different housing.

## Interface

The tested circuit uses parts that were already on the board at hand:

```
J3-3 (stove TX) ---+---- SN74LV125A input, VCC 3.3 V ---- ESP RX
                   |
                  10k to 5 V

ESP TX ---- SN74LV07A (open drain) ---+---- J3-4 (stove RX)
                                      |
                                     10k to 5 V

J3-2 ---- GND
J3-1 ---- not connected, isolated
```

- **Receive:** the SN74LV125A accepts 5 V at its input while running from 3.3 V. The 10k pull-up on that side belongs to
  the board and is probably not needed.
- **Transmit:** the open-drain output pulls to 0 V, the resistor pulls to 5 V. At 115200 baud 10k was good enough with
  short wires.
- **Inversion** happens in the ESP's UART (`inverted: true` on both pins). A MAX3232 is not needed.

Not tested: a resistor divider on the receive side (for example 10k and 20k), or driving J3-4 directly with 3.3 V.

### Check before connecting

1. Idle level on the line to J3-4: about **0 V**. At 5 V the polarity is wrong or the firmware is not running.
2. Loopback: with J3 disconnected, join the J3-3 and J3-4 lines and send `AT`. It must come back unchanged. The package
   has no action for this, so use a small test config.
3. Remove the loopback. J3-1 must have no connection to your board.

## Power

The board ran from the stove's internal USB port with a charge-only cable (no data lines) while the stove was cold, for
about half an hour without a dropout. How much current the port can deliver is unknown. A USB charger is the safe choice.

J3-1 most likely exists to feed the modem and could power an ESP through a 5 V step-down converter rated for at least
30 V. That is untested.

## Other connectors on the board

![Board edge with the green terminal, DB9 and USB-A](images/board-edge-db9-usb.jpg)

| Connector | Finding |
|---|---|
| J2 | display cable, 4 wires, not examined |
| DB9 (female) | pin 5 GND, pin 2 6.3 kΩ to GND, pin 3 about 100 kΩ, all others open. 0 V with GSM ON and OFF. **Purpose unknown** |
| USB-A | supplies 5 V. Data lines not examined |
| Green 2-pole terminal | 0 V across the pins. Purpose unknown, do not bridge it |
