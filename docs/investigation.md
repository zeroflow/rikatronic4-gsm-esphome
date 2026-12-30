# Investigation

How a 4-pin header without documentation turned into a status sensor. Most of it happened on 2026-12-30, with a
multimeter, a logic analyzer and an ESP32 board.

## Goal

Know when to add wood. The Rikatronic4 shows it with a red blinking display, which is of no use in another room.

## Starting point

RIKA sells a GSM kit that reports the stove's state by SMS. Its manual describes the messages, among them
`INSERT SPLIT LOG`, and mentions a 4-pole plug on the main board. It gives no pinout, level or baud rate, and a web
search found none either.

The SETUP menu had a `GSM` item, so the firmware supports the kit. If something answers like the modem, the stove
should talk.

Existing projects do this for RIKA **pellet** stoves over a 15-pin connector. They disagree on RS-232 or 5 V levels,
and one user needed an inverted UART. That detail turned out to matter.

## Dead end: the DB9

The board has a DB9 socket at its edge, so it came first.

| Step | Result |
|---|---|
| Continuity | pin 5 is GND and earthed |
| Resistance | pin 2 6.3 kΩ, typical for an RS-232 input. Pin 3 about 100 kΩ |
| Voltage | 0 V on pins 2 and 3, with GSM OFF and ON |
| USB serial adapter plugged in | nothing received |

The last test proves nothing: adapter and stove probably have the same pinout, so it connected TX to TX. The port may
also use a driver that sleeps until it sees a valid level. The DB9 is **not ruled out**, just parked.

## J3

The empty header next to the display connector was the other candidate.

- Unpowered: pin 2 is GND, the rest is open.
- Powered: pin 1 carries 24.6 V. A modem supply next to ground was the first strong hint.
- Pins 3 and 4: 0 V, even with GSM ON.

0 V looks like a dead port. It also fits an inverted 5 V UART that idles low, which a multimeter cannot tell apart.

## Reading the first bytes

A logic analyzer on pin 3 showed pulses to 5 V as soon as GSM was switched on. The shortest was 8.7 µs, so 115200 baud.

The decoder printed `_U\x1E` over and over. Decoding `AT<CR>` with the wrong polarity gives exactly those three bytes:

| Sent | `A` 0x41 | `T` 0x54 | CR 0x0D |
|---|---|---|---|
| Decoded with the wrong polarity | 0x5F `_` | 0x55 `U` | 0x1E |

With the polarity flipped, the capture read `AT`, six times, then `AT+IPR=115200`. See
[the trace](traces/no-modem.txt).

## Answering

An ESP32 board with a 5 V tolerant input buffer and an open-drain output was at hand. The output only lacked a pull-up,
so it borrowed an unused 10k resistor on the same board with one wire. A loopback test confirmed both directions before
the stove was connected.

The first version answered everything with `OK`. The stove accepted `AT`, `AT&F` and `ATE0`, then asked `AT+GMI` and
started over. It wants to know the manufacturer. With `Cinterion` and `BGS2-W` it went through the whole
initialisation and began to poll for messages.

The first status request came back 12 seconds later:

```
STANDBY - FLAME: 20C - PLEASE SAVE TEL NUMBER
```

## Cold tests

- Opening the door changes the status to `CHECK` within about 20 s, the interval of the test queries. After closing it, `CHECK` stays for about 10 minutes.
- `T<hhmm>` sets the clock. Reading it back with `T?` or `T` fails with `FAILURE: text error`.
- `TEL` stored the dummy number, and the reminder disappeared from the status.

## Still open

- `BURN`, `ECO`, `INSERT SPLIT LOG` and the fault messages have to be seen during a real burn. Until then the main goal is
  likely, but not proven.
- How warm the electronics get during a burn.
- What the DB9 and the USB port are for.
- Whether other stoves with the same board behave the same.
