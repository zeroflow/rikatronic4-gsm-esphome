# Protocol

115200 baud, 8N1, inverted. The stove ends commands with CR only. The emulator answers with `CR LF text CR LF`.

## Finding the modem

After `GSM` is set to `ON`, the stove sends `AT` every 3 s. Without an answer it tries six times, then sends
`AT+IPR=115200` with 10 ms between characters, goes quiet and shows `FAILED`.

## Initialisation

About one command per second:

| Stove sends | Answer | Note |
|---|---|---|
| `AT` | `OK` | |
| `AT&F` | `OK` | |
| `ATE0` | `OK` | |
| `AT+GMI` | `Cinterion`, `OK` | **with only `OK` the stove starts over at `AT`** |
| `AT+GMM` | `BGS2-W`, `OK` | other names not tried |
| `AT+CMGF=1` | `OK` | text mode |
| `AT+CNMI=0,0,0,0,1` | `OK` | no push notifications |
| `AT+CMGD=1`, `2`, `3` | `OK` | clears the inbox |
| `AT+CMGF=1` | `OK` | |

## Polling

The stove then reads slot 1 with `AT+CMGR=1` every 6 s. A plain `OK` means empty.

To deliver a message, answer with:

```
+CMGR: "REC READ","+43000000000",,"26/12/30,12:00:00+04"
1234 ?

OK
```

The stove reads it twice, 2 s apart, deletes it with `AT+CMGD=1` and replies about a second later:

```
<- AT+CMGF=1
<- AT+CMGS="+43000000000"
-> >
<- STANDBY - FLAME: 20C<0x1A>
-> +CMGS: 1
-> OK
```

It uses the number from the `+CMGR` header. The timestamp did not matter. From request to answer it took about 12 s
in the first test, depending on when the stove polls next.

## Status

`<state> - FLAME: <temperature>C`

| State | Meaning | Seen |
|---|---|---|
| `STANDBY` | idle | yes |
| `CHECK` | checking for new wood after the door was used | yes |
| `IGNIT` | igniting | no |
| `BURN` | burning, full load | no |
| `ECO` | burning, partial load | no |
| `INSERT SPLIT LOG` | add wood now | no |

According to RIKA's manual, MultiAir models append the fan status. The package ignores that part.

Observed on a cold, empty stove:

- The status changes to `CHECK` while the door is **still open**. The display shows only the clock at that moment.
- With the door closed and no fire, `CHECK` lasts about 10 minutes, then the state returns to `STANDBY`.
- There is no separate door state.

## Commands

| Text after the code | Effect | Status |
|---|---|---|
| `?` | status | tested |
| `TEL` | stores the sender's number for fault messages, answers `MOBILE NUMBER: <number> - OK` | tested |
| `T<hhmm>` | sets the clock, for example `T1657`, answers `CLOCK SYNCHRONIZATION - OK` | tested |
| `?+` | settings sync of the pellet stoves. Same answer as `?` on a cold stove | tested once |
| `T?`, `T` | `FAILURE: text error`. No way to read the clock was found | tested once |

Until a number is stored, every status ends with ` - PLEASE SAVE TEL NUMBER`.

RIKA's GSM manual (Z36554) documents more commands: ignition, ignition timer and fans. They are not implemented here and
have not been tried. The same manual says that several messages with a wrong code make the stove reset the modem. The package
stops after three `code error` replies in a row.

`?+` comes from a command list that
[fritzzetik](https://github.com/fritzzetik/rika-serial-homeassistant/blob/main/docs/NOTES.md) found in RIKA's WarmApp.
[Command research](command-research.md) lists the commands in the app and the other sources we checked.

When you test commands, match replies to requests. A reply that arrives before the stove has read your message with
`AT+CMGR` belongs to the previous one.

## Fault messages

Sent by the stove without being asked, but only to a stored number. From the manual, none seen yet:

| Message | Meaning |
|---|---|
| `F03: not ignited` | ignition failed |
| `F04` | air flaps do not close. Only in the stove manual as `Fo4`, the SMS text is unknown |
| `F06: door open` | door open for more than 3 minutes while the stove is active |
| `F07: flame sensor defect` | implausible sensor data |
| `F08: airflaps defect` | air flaps do not reach their position |
| `FAILURE: powercut` | power was lost |

No message for the end of a fault is documented, so the package keeps "Fault" on until it is cleared by hand.
