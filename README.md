# iPad Air 2 (A1566) DIY touchscreen monitor

Take the screen out of a battery-dead iPad Air 2 (A1566), fit it into a monitor case designed for it, and turn it back into a usable touchscreen monitor.

![monitor exterior](photos/photo-ipad-air2-monitor-exterior-01.jpg)

![screen showing retro game](photos/photo-ipad-air2-display-judy-hopps-horizontal-01.jpg)

## About the screen

The Air 2 was the first iPad with a fully laminated display. It came out about 12 years ago, and many units have been retired because of battery failures — while the screen itself is usually still fine.

- **1536 × 2048 resolution, 4:3 aspect ratio**: widescreen videos get black bars, but retro software and old games fit this shape surprisingly well.
- **Touch**: single tap, double tap and long press all work; multi-touch scrolling and pinch-to-zoom are supported too (exact behavior depends on the app).
- **Brightness**: dimmable with the side button, the front HOME button, or from the PC.
- **Extras**: a USB expansion port takes a mouse or a USB drive; two small phone speakers are built in for casual listening.
- **Power draw**: about 6.4 W at 100% brightness, 4 W at 50%, 1.5 W at minimum (without the speakers). Use a 5V/2A or better power supply.

## What you need

This repository holds the Air 2 specific parts. The shared boards live in separate repositories:

| Part | What it does | Where |
| :--- | :--- | :--- |
| Display adapter board | Adapts the Air 2 panel connector to the mainboard; reverse-polarity protection and a large alloy inductor to keep heat down | This repo, `lcd-adapter/` (VER251122) |
| Touch adapter board | A Goodix chip turns the touch matrix into I2C for the touch controller | This repo, `touch-adapter/` (VER260111) |
| Case, support and interface panel | 3D printed parts; supports several mainboard variants, with a battery spot reserved (not enabled for safety for now) | This repo, `enclosure-model/` |
| Screws, flex cables and wires | M1.6/M3 screws, 0.5 mm pitch 40-pin flex cables, 1.25 mm wires | This repo, `accessories/` |
| Mainboard (DP direct drive) | The video build uses the enhanced version: dual USB power, USB audio, sleep and dimming helper program, battery header reserved | [MakeCycle-lab/mainboard-dptoipad-pro](https://github.com/MakeCycle-lab/mainboard-dptoipad-pro) |
| Touch controller | The open-source CH554 touch design that turns touch data into standard USB HID input | [MakeCycle-lab/touch-controllers](https://github.com/MakeCycle-lab/touch-controllers) |

For other device models and shared boards, see the map repository [MakeCycle-lab/edp-monitor-diy](https://github.com/MakeCycle-lab/edp-monitor-diy).

## How it goes together

The short version — the video shows every step in detail:

1. **Free the panel.** The screen is glued in tightly and takes some care to remove. When lifting the flex cables: two connectors = touch flex, one connector = display flex.
2. **Display side.** Fit the display flex (0.5 mm pitch, 40 pins, 20 cm, same direction) into the display adapter board, then into the mainboard's display connector.
3. **Touch side.** Fit the touch flex into the touch adapter board, connect it to the touch controller, then to a 4-pin socket on the mainboard; wire the HOME button per the KB / GND silkscreen. The touch socket is fragile — align with the silkscreen and press until you feel it click.
4. **Mount into the case.** Fix the speakers, USB expansion board, touch driver board, display adapter and mainboard in order. Tighten the four mainboard screws to 80% first, align the board, then lock them down. The touch board sits further forward than on the original iPad, so fold the touch flex into an S shape to leave it some slack.
5. **Test before gluing.** Connect DP, USB and power, then press HOME or the mainboard button to boot. If the picture is rotated, fix it in your system's display settings. Check touch with a test tool, and confirm left/right audio through the USB audio test — if the speakers are swapped, just trade their plugs.
6. When everything checks out, glue the screen in. Done.

## More info

You can watch the [YouTube video](YOUTUBE_LINK) to learn more.
