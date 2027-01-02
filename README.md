# Baofeng's firmware for a UV-5RM that says `5RHNRF` or `5RHNRF B`

The factory firmware of the Baofeng UV-5RM, so that a radio with [Beowulf](https://github.com/KaraZajac/Beowulf) on it can go back to what it came with.

**This is Baofeng's work, not ours, and it isn't free software.** It's here because Baofeng doesn't publish it, and without it there would be no way back. It's kept apart from Beowulf, which contains nothing of it.
If you're from Baofeng and want to talk about that, please [open an issue](https://github.com/KaraZajac/baofeng-5rhnrf-stock/issues).

## Which one is for your radio?

Turn the radio off, hold **8**, and turn it on. The first line says it:

| The radio says | Its radio chip | Its firmware |
|---|---|---|
| `5RHNRF` | FD6818 | **V0.22** |
| `5RHNRF B`, also without the space or with something behind it: `5RHNRFB`, `5RHNRFB-YP07` | FD6818B | **V0.07** |
| anything else, such as `5RHBK` | another one | none of these |

**The two can't be swapped:** each one is made for its own radio chip.

## How to put it on

The radio has Beowulf, the programming cable is plugged in, and the battery is full. Your channels and the calibration stay. If the power goes or the cable comes out, start it again.

**V0.22, without a B:**

- **With the browser,** Chrome, Edge or Firefox on a computer: [beowulf.karazajac.io/installer/#back](https://beowulf.karazajac.io/installer/#back)
- **With Python:** `python3 beowulf.py stock`, from a [release of Beowulf](https://github.com/KaraZajac/Beowulf/releases/latest)

Both get what they need from here, check it, and do the rest.

**V0.07, with a B:** those two don't know this one yet, and refuse such a radio. Until they do, there's a tool in [Beowulf's source](https://github.com/KaraZajac/Beowulf), and it has worked on a real radio:

```sh
python3 dumper/dump.py stock Baofeng_UV-5RM_5RHNRF-B_V0.07.BF
```

It also puts back the radio's memory chip, from the copy that was made when Beowulf went on. So it needs the computer where that copy is, in the folder `beowulf-backup`.

## What's here

| File | Bytes | What it is | SHA-256 |
|---|---|---|---|
| `Baofeng_UV-5RM_5RHNRF_V0.22.BF` | 65,552 | The firmware for `5RHNRF` and its block of data, in the format that the radio's bootloader takes | `628d194c66d4ba94fca012968664dfbe09331d48d0d2552140d134de35663eac` |
| `Baofeng_UV-5RM_5RHNRF-B_V0.07.BF` | 65,552 | The same for `5RHNRF B` | `d43aced4d07867ffcb65e264da992183257f2b76d040880ed760180cc6cdd893` |
| `Baofeng_UV-5RM_5RHNRF_V0.22_letters.bin` | 495,616 | What belongs into the radio's memory chip from `0x010000` on: the letters that both of them write with. Beowulf has its lists there | `11a11141cbf6f4e79c2c4e795b1cf58b1f35fbf7ad6825a340c253cb916cb3a7` |
| `Baofeng_UV-5RM_5RHNRF_V0.22_voices.bin` | 573,440 | The same from `0x0C0000` on: the picture that both start with and the voice that says what the keys do. From version 0.9.0 on Beowulf has police, fire and towns there | `8380fc0c3d777344cd26486b3fdf4b70e306d51de8c9f0725997e7ce394161be` |
| `Baofeng_UV-5RM_5RHNRF_V0.22_memory-chip.bin` | 2,097,152 | The whole memory chip of a radio that says `5RHNRF`, as it was before Beowulf | `ec28c2936aef3002d8b66d3cabdf36d5363c9fc201eb1f838f3c45ae728bd848` |
| `Baofeng_UV-5RM_5RHNRF-B_V0.07_memory-chip.bin` | 2,097,152 | The same of a radio that says `5RHNRF B` | `adc20e3f8c7eb5ef6e72e04da6a574b7bc7eb105add7f0d6aa4ddab0ed3eaa77` |

Each firmware was read out of two radios, each of which gave the part that the other one couldn't ([how](https://github.com/KaraZajac/Beowulf/blob/main/docs/STOCK-DUMP.md)). Nothing in these files is from an owner. The 22 channels
in the memory chips are the factory's, and the same in all three radios we've seen.

**For the way back nobody needs the two whole memory chips:** the letters and the voice are the only parts that Beowulf writes over, and they're the same on both boards. The chips are here for everybody who wants to know what's in such a radio. Please don't write a whole one
into a radio: from `0x00F000` to `0x00FFFF` there's the factory's calibration, and the two boards don't have the same one.

- **V0.22** is from our own two radios, on 2026-12-27. It went back on one of them afterwards, and it runs.
- **V0.07** is a gift from sheehanisageek, on 2027-01-01 ([the story](https://github.com/KaraZajac/Beowulf/issues/2)). It went back on one of those two radios, and it runs. It also starts on our simulated radio. The letters, the picture
  and the voice in that radio's memory chip are the same as in the files here, byte for byte.

Both memory chips were copied right after Beowulf had started for the first time. The note of 128 bytes that it writes then, at `0x14C000`, is taken out again. Nothing else is changed.

There's no warranty. What you put on your radio is at your own risk.
