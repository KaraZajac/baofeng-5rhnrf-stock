# Baofeng's firmware V0.22, for a UV-5RM that says `5RHNRF`

The factory firmware of the Baofeng UV-5RM, so that a radio with [Beowulf](https://github.com/KaraZajac/Beowulf) on it can go back to what it came with.

**This is Baofeng's work, not ours, and it isn't free software.** It's here because Baofeng doesn't publish it, and without it there would be no way back. It's kept apart from Beowulf, which contains nothing of it.
If you're from Baofeng and want to talk about that, please [open an issue](https://github.com/KaraZajac/baofeng-5rhnrf-stock/issues).

## Only for this radio

Turn the radio off, hold **8**, and turn it on. The first line has to say `5RHNRF`, **without a B.** Its radio chip is an FD6818. A radio that says `5RHNRFB`, `5RHBK` or anything else has another chip inside, and this
firmware doesn't fit it.

## How to put it on

The radio has Beowulf, the programming cable is plugged in, and the battery is full. Your channels and the calibration stay.

- **With the browser,** Chrome, Edge or Firefox on a computer: [beowulf.karazajac.io/installer/#back](https://beowulf.karazajac.io/installer/#back)
- **With Python:** `python3 beowulf.py stock`, from a [release of Beowulf](https://github.com/KaraZajac/Beowulf/releases/latest)

Both get the two files from here, check them, and do the rest. If the power goes or the cable comes out, start it again.

## What's here

| File | Bytes | What it is | SHA-256 |
|---|---|---|---|
| `Baofeng_UV-5RM_5RHNRF_V0.22.BF` | 65,552 | The firmware and its block of data, in the format that the radio's bootloader takes | `628d194c66d4ba94fca012968664dfbe09331d48d0d2552140d134de35663eac` |
| `Baofeng_UV-5RM_5RHNRF_V0.22_letters.bin` | 495,616 | What belongs into the radio's memory chip from `0x010000` on: the letters that this firmware writes with. Beowulf has its lists there | `11a11141cbf6f4e79c2c4e795b1cf58b1f35fbf7ad6825a340c253cb916cb3a7` |

Both were read out of two radios on 2026-12-27, each of which gave the part that the other one couldn't ([how](https://github.com/KaraZajac/Beowulf/blob/main/docs/STOCK-DUMP.md)). They're the same in both radios, and nothing
in them is from an owner: no channels, no settings, no calibration. V0.22 went back on one of the two radios afterwards, and it runs.

There's no warranty. What you put on your radio is at your own risk.
