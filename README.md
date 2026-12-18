# iPad Air 2 (A1566) DIY touchscreen monitor

Take the screen out of a battery-dead iPad Air 2 (A1566), fit it into a case designed for it, and turn it back into a usable touchscreen monitor.

![monitor exterior](photos/photo-ipad-air2-monitor-exterior-01.jpg)

## The screen

The Air 2 was the first iPad with a fully laminated display. It came out about 12 years ago, and many units have been retired because of battery failures — while the screen itself is usually still fine. It is 1536 × 2048 at a 4:3 ratio: widescreen videos get black bars, but retro software fits the shape surprisingly well. Touch supports tap, double tap, long press and multi-touch scrolling and zooming (depends on the app). Brightness can be set with the side button, the HOME button, or from the PC.

The display adapter board (`lcd-adapter/`) and touch adapter board (`touch-adapter/`) from this repo:

![LCD adapter board](lcd-adapter/VER251122/photos/photo-lcd-ipad-air2-a1566-ver251122-01.JPG)

![touch adapter board](touch-adapter/VER260111/photos/photo-touch-ipad-air2-a1566-ver260111-01.JPG)

## How it goes together

With the panel freed: the display flex goes through this repo's display adapter board into the [DP direct-drive mainboard](https://github.com/MakeCycle-lab/mainboard-dptoipad-pro) (the video build uses the enhanced version); the touch flex goes through this repo's touch adapter board to the [CH554 touch controller](https://github.com/MakeCycle-lab/touch-controllers), then back to the mainboard. Fit everything into the case from this repo, connect DP, USB and a 5V/2A-or-better power supply, and press the button to boot. Test everything before gluing the screen in. For other device models and shared boards, see [MakeCycle-lab/edp-monitor-diy](https://github.com/MakeCycle-lab/edp-monitor-diy).

## More info

You can watch the [YouTube video](YOUTUBE_LINK) to learn more.
