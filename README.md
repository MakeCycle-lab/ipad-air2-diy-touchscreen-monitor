# iPad Air 2 DIY Touchscreen Monitor

![iPad Air 2 touchscreen monitor](photos/ipad-air2-diy-touchscreen-monitor.jpg)

## What's in this repo

Everything you need to turn an iPad Air 2 screen into a Retina touchscreen monitor. Here's how the folders are laid out:

- `photos/` — just photos of the finished monitor.
- `lcd-adapter/` is the stuff for making the LCD adapter board. VERXXXXXX is the version date. Inside you'll find:
  - `bom/` — parts list (Excel)
  - `gerber/` — zipped Gerber files, ready to send off for PCBs
  - `photos/` — real photos of the board
  - `schematic-pdf/` — schematic PDF
- `touch-adapter/` is the stuff for making the touch adapter board. VERXXXXXX is the version date. Inside you'll find:
  - `bom/` — parts list (Excel)
  - `firmware/` — firmware for the touch chip (HEX file)
  - `gerber/` — zipped Gerber files, ready to send off for PCBs
  - `photos/` — real photos of the board
  - `schematic-pdf/` — schematic PDF
- `enclosure-model/` — 3D print files for the case, stands and port panel (3MF / STEP).
- `accessories/` is the little bits you need for assembly. Inside you'll find:
  - `flat-head-screws/` — flat-head screw sizes
  - `fpc-cable-0.5mm-pitch/` — 0.5 mm pitch FPC ribbon cable diagrams
  - `wire-1.25mm-pitch/` — 1.25 mm pitch wire diagrams

## LCD adapter board

Here's the version we have right now:

- [lcd-adapter-VER251122](lcd-adapter/VER251122/) — looks like this:

![lcd-adapter-VER251122](lcd-adapter/VER251122/photos/photo-lcd-ipad-air2-a1566-ver251122-01.JPG)

This one takes a 40-pin FPC connector, so you hook it up to the mainboard with a 40-pin, 0.5 mm pitch, same-direction FPC cable.

On the board there's an SY7203 backlight driver plus a 2N7002 + AO3401 switch. The switch feeds power to the SY7203: once the mainboard sends a high BLEN signal, the SY7203 turns on, and the PWM signal from the mainboard sets the backlight boost voltage.

The silkscreen marks G for HOME button GND and K for HOME button KEYB. Grab a 2-pin cable (or just two wires), solder them to the G and K pads, then plug into the 2-pin socket on the mainboard or solder straight onto the matching pads. Check the compatible mainboards below to see where that socket or those pads are.

Mainboards that work with lcd-adapter-VER251122:

- dptoipad-lite-VER260108
- [dptoipad-pro-VER260723](https://github.com/MakeCycle-lab/mainboard-dptoipad-pro)

No firmware for the LCD adapter — it's all hardware.

## Touch adapter board

Here's the version we have right now:

- [touch-adapter-VER260111](touch-adapter/VER260111/) — looks like this:

![touch-adapter-VER260111](touch-adapter/VER260111/photos/photo-touch-ipad-air2-a1566-ver260111-01.JPG)

Controllers that work with touch-adapter-VER260111:

- [touch-controller-ch554](https://github.com/MakeCycle-lab/touch-controller-ch554)

The GT9110 chip on the touch adapter needs firmware for your specific touchscreen. Here's the drill:

1. Find the firmware for your screen's touch adapter. It's under `touch-adapter/VERXXXXXX/firmware/` in the repo for your device — XXXXXX is the version date. For example, if you're using touch-adapter-VER260111, take the .hex file in `touch-adapter/VER260111/firmware/`.
2. The standalone touch controller that can flash the GT9110 is [touch-controller-ch554](https://github.com/MakeCycle-lab/touch-controller-ch554). Head over to the [touch-controller-ch554](https://github.com/MakeCycle-lab/touch-controller-ch554) repository to see how to flash the firmware from step 1 to the touch controller.

Since a bunch of touch adapters use the same GT9110 chip and the same flashing method, we don't repeat the tool and steps in every device repo.

## iPad Air 2 Monitor Compatibility

Whether the display works comes down to link negotiation between the source and the iPad panel. iPad screens have unusual resolutions and run in portrait, so the EDID is a bit special — some low-power hosts can't handle it and won't show a picture. The tables below show compatibility across different interfaces and hosts.

### DP

| Device | OS | Graphics | Port | lcd | Touch |
|---|---|---|---|---|---|
| Desktop PC A | win11 | rtx2070 | DP | Yes | Yes |
| Desktop PC B | win11 | gtx1060 | DP | Yes | Yes |
| Desktop PC C | win10 | gtx1050 | DP | Yes | Yes |
| Desktop PC C | win10 | hd6850 | DP | Yes | Yes |
| Desktop PC D | win11 | gtx1660s | DP | Yes | Yes |
| Skull Canyon | win11 | Iris Pro 580 | Mini DP to DP | Yes | Yes |
| Skull Canyon | win11 | Iris Pro 580 | USB-C to DP | Yes | Yes |
| Acer laptop | win11 | Iris Xe(i5‑1240P) | USB-C to DP | Yes | Yes |
| N3450 motherboard | win10 | Intel HD Graphics 500 | USB-C to DP | Yes | Yes |
| MacBook Air a2337 |  | Apple M1 GPU | USB-C to DP | No | No |

Want to see how it's built? Click [this link](https://youtu.be/7HXgTWzjPqc?si=Dk4WJJXsLH6AJOpF) for the iPad Air 2 touchscreen monitor video. If you hit a snag, check the comments under the video or ask there.
