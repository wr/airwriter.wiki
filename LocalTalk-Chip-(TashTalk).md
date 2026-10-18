# LocalTalk Chip (TashTalk)

The **LOCALTALK** port has a small chip of its own: a PIC12F1840, in a socket on the AirWriter's board. The program inside it is **TashTalk**, written by Tashtari ([lampmerchant/tashtalk](https://github.com/lampmerchant/tashtalk)). LocalTalk's signal is fast and has to be timed exactly. TashTalk takes care of that and hands the rest of the AirWriter plain data.

AirPrint doesn't use the chip. You need it to print from a [vintage Mac](Vintage-Macs-(LocalTalk)) and to [test a cable](Test-Button#test-a-cable). Without it, the cable test tells you it can't run rather than failing the cable: the panel blinks red twice by the LocalTalk port, and the settings page says why (see [Without the LocalTalk chip](Test-Button#without-the-localtalk-chip)).

AirWriter carries a copy of TashTalk 2.1.3 and can write it into the chip itself, from the settings page. You don't need a chip programmer.

## Do you need to flash it?

| Your AirWriter | What to do |
|---|---|
| Came assembled | Nothing. The chip already has TashTalk on it. |
| You built it and fitted a new, blank chip | Flash it once. See [Fit a blank chip](#fit-a-blank-chip) and [Flash TashTalk](#flash-tashtalk). |

Flash it again if:

- you put in a different chip,
- LocalTalk has stopped working and the cable, DIP switches and Mac all check out. Run a [cable test](Test-Button#test-a-cable) with LocalTalk off: if the chip has lost TashTalk, the test says so and offers to flash it. A flash rewrites the whole chip and reads every word back, so it also tells you whether the chip is sound.
- a firmware release's notes tell you to. Firmware updates never change the chip by themselves.

Flashing again does no harm. It takes about two seconds and doesn't touch your settings or Wi-Fi.

## Fit a blank chip

This is for builders. An assembled AirWriter already has its chip.

<img src="images/tashtalk-fit.png" width="640" alt="The AirWriter board seen from above and in front, ports toward you. The LocalTalk chip, a PIC12F1840, hovers above its empty socket, with dashed lines from its legs down to the socket holes. The socket sits behind the LocalTalk port and beside the ESP32-S3 module. The chip's notch is at the end toward the module.">

- Get a **PIC12F1840-I/P**, the 8-pin through-hole version. The other versions won't fit the socket. Digi-Key and Mouser sell them.
- Use a new chip. New ones come blank, ready for AirWriter to write. A chip that has been programmed with TashTalk somewhere else usually has low-voltage programming switched off, and AirWriter can't write to it.
- Unplug the USB-C power before you put it in.
- The socket is above the LocalTalk port, beside the ESP32-S3 module (the big silver square), with **TASHTALK** printed under it. With the ports toward you, the socket's notch is at the right-hand end, toward the module. Put the chip in with its notch at that end too, and press it in evenly so all eight legs go in. If your socket's notch is at the other end, the socket was fitted the other way round; the chip's notch still goes toward the module. Check which way round it is before you plug the power back in. A chip in backwards can be ruined.
- **Never use a PIC programmer's high-voltage mode on the chip while it's in the AirWriter** (a PICkit, for example). The programming voltage would reach AirWriter's main chip. If you need to erase a chip with a programmer, take it out of the socket first.

## Flash TashTalk

1. **Turn LocalTalk off.** Slide DIP switch 2 OFF (see [DIP Switches](DIP-Switches)), then restart the AirWriter by unplugging the USB-C cable for a few seconds. AirWriter won't flash while LocalTalk is running, because LocalTalk uses the same wires to the chip. If you've never turned LocalTalk on, skip this.
2. **Unplug the LocalTalk cable.** While the chip is being written it isn't in charge of the port, and the port can send noise to whatever is on the other end.
3. **Wait until nothing is printing.**
4. Open the [settings page](Settings-and-Updates#open-the-page). Under **cable**, press **test**. The test finds the chip without TashTalk, says so, and a **flash** key appears beside **test**. Press **flash**. (The page offers it only when the chip needs it; to flash a chip that already runs TashTalk, use the command below.)
5. Wait about two seconds. The page says **TashTalk 2.1.3 written and verified**, with the chip's revision number, the **flash** key goes away, and the panel finishes with a green ripple (see below).
6. Plug the LocalTalk cable back in. If you use LocalTalk, slide DIP switch 2 back ON. It starts straight away.

From a script, this does the same and answers in JSON:

```
curl -X POST http://imagewriter-xxxx.local/api/localtalk/flash
```

## What the panel shows

| | What you see | What it means |
|---|---|---|
| <img src="images/lights/tashtalk-ok.gif" width="120" alt="White bar over rainbow stripes, then a green ripple"> | **Rainbow stripes with a white bar sweeping** across them, then a **green ripple** from the bottom middle. | Flashing, then it worked. |
| <img src="images/lights/tashtalk-failed.gif" width="120" alt="White bar over rainbow stripes, then red flashes"> | **The same stripes and bar**, then **red flashes** and a red pulse for three seconds. | Flashing, then it didn't work. The settings page says why. |

The stripes are four colors from the old Apple logo (green, yellow, orange and blue), as in the other LocalTalk patterns. The ripple starts from the LocalTalk port, at the bottom middle. If AirWriter refuses to start a flash, because LocalTalk is on or something is printing, the panel doesn't change. Every other pattern is on [Status Lights](Status-Lights).

## If it doesn't work

The line beside the **flash** key says what went wrong, and the key stays so you can try again.

| The page says | What it means | What to do |
|---|---|---|
| **LocalTalk is running: set DIP1-2 to another mode and restart, then flash.** | LocalTalk mode is on. | Slide DIP switch 2 OFF, restart the AirWriter, and try again. |
| **The printer port is busy; try again when the job is done.** | Something is printing, or a cable test is running. | Wait for it to finish, then try again. |
| **no PIC answered, or its LVP bit is off.** | AirWriter couldn't find the chip. It may be missing, not pushed all the way in, in backwards, or a chip that was programmed somewhere else. | Unplug the power and check the chip. If it came from somewhere else, use a new blank one. If it was in backwards, it may be damaged; try a new one. |
| **not a PIC12F1840**, with a device ID | There's a chip, but the wrong kind. | Use a PIC12F1840-I/P. |
| **verify failed at** an address, with what it wanted and what it read | The chip was written but didn't read back right. | Try again. If it fails again, replace the chip. |
| **No answer from AirWriter.** | The page lost touch with the AirWriter. | Check you're on the same Wi-Fi, reload the page, and try again. |

In the first four cases AirWriter stops before it writes anything, so the chip is as it was. After **verify failed**, the chip doesn't hold a working copy of TashTalk, and LocalTalk won't work until a flash succeeds. A failed flash never locks the chip, so you can always try again.

## About TashTalk

TashTalk is free software, under the GPL-3.0. AirWriter writes TashTalk 2.1.3 exactly as it was released, with one change: it leaves low-voltage programming switched on, so that AirWriter can write the chip again later. That's also why a chip programmed with the stock release can't be rewritten in place. The release file and its source are in the AirWriter repository, in [firmware/components/pic_prog](https://github.com/wr/airwriter/tree/main/firmware/components/pic_prog).

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
