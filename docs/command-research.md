# Command research

Is there more to get out of the GSM port than status, clock and phone number? Reviewed on 2026-12-30. Short answer: not for a log
stove without fans. Nothing in this review was sent to the stove. The one test of `?+` was done before.

## What we looked at

| Source | How | Result |
|---|---|---|
| RIKA GSM manual for the Rikatronic4 (Z36554) | English chapters on operation and messages read, other languages compared in places | the documented command set, replies and fault messages |
| RIKA Rikatronic4 manual (Z36518, V1.02) | fault messages only | display codes; lists `Fo4`, which the GSM manual does not |
| RIKA WarmApp GSM for Android (`at.rika.gan.warmapp_beta`) | decompiled, not run | what RIKA's own app sends to a Rikatronic4, see below |
| RIKA WarmApp for Android, older (`at.rika.warmapp`) | strings in the code only | nothing beyond the newer app |
| [fritzzetik/rika-serial-homeassistant](https://github.com/fritzzetik/rika-serial-homeassistant) | read the command and modem notes | pellet stove; origin of `?+`, and the hint that `code error` can also follow a badly read message |
| [n-serrette/esphome_rika_gsm](https://github.com/n-serrette/esphome_rika_gsm) | searched code and issues | pellet stoves, no new commands |
| [YannickF/Rika-REVO-GSM-modem-emulator](https://github.com/YannickF/Rika-REVO-GSM-modem-emulator) | searched for command strings | pellet: `ON`, `OFF`, `heat`, `room`, `auto`, `TEL` |
| [mistretta/psame](https://github.com/mistretta/psame) | searched for command strings | pellet, no new commands |
| GitHub search for `rikatronic`, `rika stove`, `"INSERT SPLIT LOG"` | repositories and code | no other project that talks to a Rikatronic4 over GSM |
| Web search, German and English | search results only, forum threads not read | no other command list, nothing on the USB or DB9 port |

The apps came from the APKPure mirror, not from Google Play. SHA-256 of the files:

```
4f0480784355ca4f29e04076beee6968878d7d829c4b46231edd37c890926668  at.rika.gan.warmapp_beta.APK
88c4f4e3c1a4b82073aca2a797d73501825ceaf38772529170798e4673abf99b  at.rika.warmapp.APK
```

## What RIKA's app sends to a Rikatronic4

The app names `RIKATRONIC4: V1.02` as the required version and has separate screens for it (`IgnitionR4`, `ExtraR4`).

| Text after the code | Effect | In this project |
|---|---|---|
| `?` | status | used |
| `T<hhmm>` | set the clock | used |
| `TEL` | store the number, from the general settings | used |
| `AOFF` | cancel the ignition time | not used. Cannot ignite, but deletes a time set at the stove |
| `ON`, `A<hhmm>` | ignite, set an ignition time | left out on purpose |
| `F1` / `F2` + `AUTO` / `OFF` | fans, shown only for the model IDEA | not used. The manual also lists levels `1` to `5` |

The Rikatronic4 screens contain no request for the air flap position, run hours, ignition count or `STATE`.

## Other commands in the app

| Command | Meaning | On a Rikatronic4 |
|---|---|---|
| `?+` | settings sync. The app expects exactly 78 characters: mode, heating power, target and room temperature, heating times, fans, frost protection | not used by its screens. On our cold stove it answers like `?` |
| `M` `A<nn>` `C` `CT` `h` `r` | operating modes with power or temperature | general mode screens, do not try |
| `+1`, `+2` | prefixes for heating times | general screens, do not try |
| `MA1...`, `MA2...` | MultiAir fans | general screens, do not try |
| `FON`, `FOFF` | frost protection | general screen, do not try |
| `TEL0`, `TELDEL` | in the code, but we found no place that sends them. Probably remove the number (guess) | do not try, fault messages could stop |

## What changed in the firmware because of this

- **Wrong code:** after three `code error` replies in a row the firmware stops sending and turns on "SMS code rejected". The manual
  says that repeated wrong codes make the stove reset the modem; the Italian text says after five. A single error does not stop it,
  because it may be a reading error. `query_now` or a restart allows a new try.
- **Faults:** any `F0x` or `Fox` code, in a message or in the status, turns on "Fault". This includes `Fo4`.
- **Status extra:** the text after the temperature was thrown away before. The manual says that warnings on the display are returned
  by SMS. Whether they appear there is unknown.

All three were tested on a PC with simulated replies. The new firmware also runs on the cold stove since 2026-12-30: status polling
works as before, "Status extra" is empty and there was no false alarm. A real fault, a rejected code and extra text in the status
have **not been seen on the stove yet**.
