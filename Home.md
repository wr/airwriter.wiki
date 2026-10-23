# AirWriter

AirWriter is a small dongle that lets you print to an Apple ImageWriter II from your iPhone, iPad or Mac.

It plugs into the printer's serial port and joins your Wi-Fi. Your devices then see an ordinary AirPrint printer. There is nothing to install, and no computer sits in the middle.

For vintage Macs, AirWriter also speaks LocalTalk, thanks to Tashtari's [TashTalk](https://github.com/lampmerchant/tashtalk), so an old Mac can print to the same ImageWriter. See [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)).

## What you need

- **An Apple ImageWriter II.** It's the printer AirWriter is built and tested on. The original ImageWriter and the ImageWriter LQ understand the same commands, so they should work too, but nobody has tried one yet. An LQ with a colour ribbon should print in colour as well. AirWriter asks the printer which ribbon is in before each job and understands the LQ's answer, though that answer comes from the GSport emulator and hasn't been checked on a real LQ. The original ImageWriter has a 25-pin port, so it needs the Mac cable made for that instead of the one below.
- **An 8-pin mini-DIN crossover printer cable.** This is the kind of cable that originally connected a Mac to an ImageWriter II, such as Apple part number 590-0552 (sometimes listed as "System/Peripheral-8"). Any cable wired the same way works. Many "ImageWriter" cables sold today are wired straight through, and those do not work. See [Troubleshooting](Troubleshooting) for a quick meter check.
- **USB-C power.** A normal 5 V phone charger and a USB-C cable are fine. A computer's USB port works too.
- **A 2.4 GHz Wi-Fi network** that your phone or Mac is also on.
- **Paper and a ribbon** in the printer, like always.

## What to expect

- Pages print in black and white, or in colour if Apple's colour ribbon is in. Photos and grays are turned into dots.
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
| [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)) | Printing from an old Mac, and the driver you need |
| [LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk)) | The chip behind the LocalTalk port, and how to flash it |

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
