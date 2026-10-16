# AirWriter

AirWriter is a small dongle that lets you print to an Apple ImageWriter II from your iPhone, iPad or Mac.

It plugs into the printer's serial port and joins your Wi-Fi. Your devices then see an ordinary AirPrint printer. There is nothing to install, and no computer sits in the middle.

For vintage Macs, AirWriter also speaks LocalTalk. That part is still in development. See [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)).

## What you need

- **An Apple ImageWriter II.** It is the only printer AirWriter supports.
- **An Apple 8-pin mini-DIN crossover printer cable.** This is the cable that originally connected a Mac to an ImageWriter II: Apple part number 590-0552 (sometimes listed as "System/Peripheral-8"). Many "ImageWriter" cables sold today are wired straight through, and those do not work. See [Troubleshooting](Troubleshooting) for a quick meter check.
- **USB-C power.** A normal 5 V phone charger and a USB-C cable are fine. A computer's USB port works too.
- **A 2.4 GHz Wi-Fi network** that your phone or Mac is also on.
- **Paper and a ribbon** in the printer, like always.

## What to expect

- Pages print in black and white. Photos and grays are turned into dots.
- The paper size is US Letter, one side.
- The printer cannot print right to the edge of the paper. AirWriter tells your device to leave about a quarter inch at the sides and half an inch at the top and bottom.
- The ImageWriter is slow. A full page of graphics takes a couple of minutes or more.
- The lights on the front tell you what AirWriter is doing. See [Status Lights](Status-Lights).

## Start here

1. [Setup](Setup): plug it in, join your Wi-Fi, add the printer on your iPhone, iPad or Mac.
2. [Status Lights](Status-Lights): what each light pattern means.
3. [Troubleshooting](Troubleshooting): when something doesn't print.

## All pages

| Page | What is in it |
|---|---|
| [Setup](Setup) | Cables, power, Wi-Fi setup, adding the printer |
| [Status Lights](Status-Lights) | Every light pattern, in plain words |
| [DIP Switches](DIP-Switches) | The row of eight small switches on the side |
| [Test Button](Test-Button) | Print a test page without a phone |
| [Settings and Updates](Settings-and-Updates) | The settings web page and firmware updates |
| [Troubleshooting](Troubleshooting) | Offline, needs attention, failed jobs, cables, Wi-Fi |
| [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)) | Where LocalTalk stands, and the Mac driver you need |

## Coming soon

- **Printing from a vintage Mac over LocalTalk.** The Mac can find AirWriter today, but the page does not print yet.
- **Factory reset.** There is no reset button for your settings yet.
- **Signed firmware updates from GitHub.** For now you update by uploading a file on the settings page.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
