# MMSimIDE

A live simulator and IDE for MMBasic programs on the Raspberry Pi Pico (RP2040)
and RP2350, running the PicoMite / WebMite firmware on your Windows PC.

Write, run and debug your `.bas` programs on the PC, then load them onto a real
Pico unchanged. MMSimIDE is a development aid: everything it runs is meant to
work the same on real hardware.

## Download

Get the latest version from the **[Releases](../../releases)** page.

Each release has:
- `MMSimIDE_DraftNNN.zip` - the program and its Help pages
- `Examples_DraftNNN.zip` - example programs
- `Tests_DraftNNN.zip` - test programs

Also available from https://labelx.net/MMSimIDE/

## Install

1. Unzip `MMSimIDE_DraftNNN.zip` into a folder of your choice.
2. Unzip the Examples and Tests zips into the same folder.
3. Run `MMSimIDE.exe`.

To update, unzip the new release over your existing folder.

## Features

- The real MMBasic firmware core for PicoMite, WebMite, VGA, HDMI and USB
  builds, on RP2040 and RP2350
- Simulated LCD panels, touch, buttons, LEDs, serial terminal (text or hex),
  WS2812, ADC, PWM, I2C devices and more
- Breakpoints, stepping and a live Variables pane
- Simulated flash drive A: and SD card B:
- CSUBs run on a real Pico over USB, with pin state synced back to the sim
  (work in progress)

## Settings

Settings are stored in `C:\ProgramData\MMSimIDE\MMSimIDE.ini` (plain text),
and the simulated flash in `C:\ProgramData\MMSimIDE\Flash`.
Delete that folder for a completely fresh start.

## Feedback

Comments and bug reports are welcome on The Back Shed forum:
https://www.thebackshed.com/forum/ViewTopic.php?FID=16&TID=19425

## Credits

MMBasic is by Geoff Graham. The PicoMite firmware is by Peter Mather.
Neither endorses MMSimIDE.
