# FGG Madlions M3 Pro – Offline Driver

> **Warning – read before using.** The **Factory reset** button (command `0x0F`) and the **Sleep** write (command `0x07`) have **not been tested on a real mouse**. Start in **Preview mode**, do not press factory reset, and do not change sleep settings until they have been checked. Use **Restore original settings** to go back.

A single-page configurator for the M3 Pro mouse that works without the official web driver. No installation, no internet connection needed. The interface is in English and Turkish.

[Türkçe](README.tr.md)

![DPI tab with six colour-coded stages next to a drawing of the mouse](screenshot-en.png)

> Unofficial. Not affiliated with FGG or Madlions. Use at your own risk.

## Usage

1. Download `index.html` and open it in desktop Chrome or Edge. Firefox and Safari are not supported.
2. Click **Connect** and pick the mouse or its receiver.
3. Settings are read and, on the first connection, backed up automatically. The backup is stored in that browser.
4. Change what you need and press the **Write** button of that section. The page reads the setting back and tells you if the mouse did not save it.

If something goes wrong, use **Restore original settings**.

| Tab | What is in it |
|---|---|
| DPI | Up to six stages with colours, set by slider or number |
| Performance | Polling rate, lift-off distance, angle snapping, ripple, Motion Sync |
| Buttons | Mouse functions, or a keyboard key such as `M` or `Ctrl + M` |
| Sleep | Sleep time and wake behaviour |
| Advanced | Preview mode, backup, factory reset, light, log |

The drawing lights up in the colour of the active stage and is meant to follow the DPI button on the mouse. Click a button on the drawing to change its mapping.

**Preview mode** shows the packets in the log without writing anything to the mouse.

The language follows your browser. You can switch it at the top right, or with `?lang=en` / `?lang=tr`.

## Supported device

| Connection | ID |
|---|---|
| Cable | `248A:5D2E` |
| 2.4G receiver | `249A:5C2F` |

Other models are deliberately not listed: other mice share the same vendor IDs and may use a different protocol.

## What has been tested?

Tested on one M3 Pro over the 2.4G receiver, December 2026.

| Feature | Status |
|---|---|
| DPI | Works, effect measured |
| Polling rate | Works: ~129 reports/s measured at 125 Hz, ~756 at 1000 Hz |
| Button mapping | Works, tested by mapping a keyboard letter to a button |
| LOD, angle snapping, ripple | Saved by the mouse, effect not measured |
| Motion Sync | Turning it off was not accepted, it stayed on |
| Light | Saved by the mouse. The single LED shows status, so there may be no visible effect |
| Sleep time | Writing not tested |
| Factory reset | Not tested |
| Writing over cable | Not tested |
| Settings surviving a power cycle | Not tested separately |

There is no firmware update function; the page only sends settings commands. Macros are not supported.

## Troubleshooting

- **Settings could not be read:** the mouse may be asleep. Move it and click **Read from device**.
- **It does not connect:** close other driver tabs and programs that use the mouse.
- **Device does not open on Linux:** your user may need a udev rule for `/dev/hidraw*` access.
- **Reporting a problem:** include the text from **Copy log** in the Advanced tab.

## Protocol summary

32-byte HID reports, report ID 0, usage page `0xFF01`, usage `0x10`.

| Byte | Meaning |
|---|---|
| 0 | Command (the reply repeats it) |
| 1 | Status in replies: 0 = data, 1 = no data |
| 2 | 1 when writing |
| 3 | Data length |
| 4–30 | Data |
| 31 | Sum of bytes 4–30, `& 0xFF` |

| Section | Read | Write | Data |
|---|---|---|---|
| Info | `10` | – | |
| Buttons | `11` | `09` | 6 × (type, code1, code2) |
| Polling rate | `12` | `02` | 1 = 1000, 2 = 500, 4 = 250, 8 = 125 Hz |
| DPI | `13` | `03` | active stage `<< 4` \| count, then 6 × (X, Y), 16-bit LE |
| DPI colours | `14` | `04` | 6 × RGB |
| Light | `15` | `05` | mode, speed \| brightness `<< 4`, … |
| Sensor | `16` | `06` | LOD, angle snapping, ripple, Motion Sync |
| Sleep | `17` | `07` | time (10 s units), wake on move, light off on move, button response time |

DPI code: `DPI / 100` up to 16000, above that `(DPI - 16000) / 1000 + 160`.

The protocol was worked out by examining the code the official web driver sends to the browser. This repository contains no manufacturer code.

## License

[MIT](LICENSE)
