# DIP Switches

On one side of the case there is a row of eight tiny slide switches. You can reach them with a fingernail or the tip of a pen.

Each switch is numbered **1 to 8** on the switch itself. This page uses those printed numbers. **ON** means the key is pushed toward the side of the switch marked ON.

For everyday use, leave all eight OFF. AirWriter checks the switches all the time, so you don't need to restart after changing one. The exceptions are noted below.

## What each switch does

| Switch | Name | When ON | Does anything today? |
|---|---|---|---|
| **1** | Mode (with switch 2) | See the mode table below. | See below |
| **2** | Mode (with switch 1) | See the mode table below. | See below |
| **3** | Developer mode | Reserved for development. | No. Leave it off. |
| **4** | Test page when switched on | Prints a [test page](Test-Button) every time AirWriter starts. | Yes. Applies the next time it starts. |
| **5** | Halftone override (with switch 6) | Reserved. | No. Pick the halftone on the [settings page](Settings-and-Updates) instead. |
| **6** | Halftone override (with switch 5) | Reserved. | No. |
| **7** | Gamer mode | The white Ready breathing becomes a slow rainbow drift. See [Status Lights](Status-Lights). | Yes. Right away. |
| **8** | Spare | Nothing. | No. |

## Mode (switches 1 and 2)

Switches 1 and 2 work as a pair.

| Switch 1 | Switch 2 | Mode | What happens |
|---|---|---|---|
| OFF | OFF | **AirPrint** (the normal setting) | AirPrint only. |
| ON | OFF | EtherTalk | Not built yet. AirPrint keeps working, nothing else changes. |
| OFF | **ON** | **LocalTalk** | AirPrint, plus the AppleTalk port for vintage Macs. See [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)). |
| ON | ON | Reserved | Same as AirPrint only. |

AirPrint always works, whatever the mode.

Turning LocalTalk **on** starts it right away. Turning it **off** again only takes effect after a restart. Unplug the USB-C cable for a few seconds and plug it back in.

## Notes

- **Switch 4** needs a Wi-Fi connection. If the AirWriter is in setup mode, it doesn't print the page. Changing switch 4 while the AirWriter is running does nothing until the next power-up.
- **Changing any switch wakes up the panel** if it was asleep.
- Switches 3, 5, 6 and 8 are saved for future use. Setting them has no effect for now, so there is no harm in leaving them alone.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
