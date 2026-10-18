# Test Button

The test button prints a test page, tests a printer cable, and holding it down resets AirWriter to factory settings. You don't need a phone, a Mac or even a Wi-Fi connection for any of them.

## Where it is

On the front panel, near the middle, there is a gold dot marked **test**. The button is in the middle of that dot. Press it once, firmly, with a fingertip or the tip of a pen.

## Tap: print a test page

A quick tap (under a second) prints one test page when you let go. Holding the button longer does
something else, described under [Factory reset](#factory-reset) below.

The page is a strip about one inch tall and the full eight-inch width of the printer:

- Seven rows of small black and white checkerboard squares. Each row is shifted by one square from the row above it.
- A bar along the bottom that fades from black on the left to white on the right.

It is printed by the same path as a real job from your phone, with the same halftone setting you picked on the [settings page](Settings-and-Updates). The printer then feeds to the top of the next page.

While it prints, the panel shows the **print head** pattern, just like a real job. If the AirWriter is still in setup or joining Wi-Fi, the panel keeps showing that pattern instead, but the page still prints.

Changed your mind? Tap again while it prints and the test page stops where it is. The print head pattern freezes and fades out.

<img src="images/lights/cancelled.gif" width="120" alt="The print head stops and fades">

## What it's good for

- Checking that the cable, the printer and the AirWriter all work together, before you blame your Wi-Fi or your phone.
- Checking that the printer's ribbon and head are still printing clean dots. The squares should have sharp edges, and the bar should fade smoothly.

## When pressing does nothing

- **A job is already printing.** The press is ignored rather than queued, and two orange rings flash around the test dot to say so. Wait until the printer has finished, then press again.
- **A test page is printing.** Then a tap cancels it (see above).

If the printer is off, deselected, out of paper or not plugged in when you tap, there is nothing to print to, so the tap tests a cable instead and the panel answers red (or, on an AirWriter with no LocalTalk chip, blinks red by the LocalTalk port). Fix the printer, press **SELECT**, and tap again. See [Test a cable](#test-a-cable).

## Test a cable

The AirWriter can tell you whether a cable will work with the ImageWriter II. Only a crossover does (see [Troubleshooting](Troubleshooting#the-cable-must-be-a-crossover)), and plenty of cables sold for the ImageWriter are wired straight through.

1. Unplug the cable from the printer.
2. Plug one end into the AirWriter's **SERIAL** port and the other end into its **LocalTalk** port.
3. Tap the test dot.

The panel answers in about two seconds, along the bottom between the two ports:

- **Green** sweeps from the LocalTalk port to the printer port and back, then glows there: it's a crossover, and it will work.
- **Red** sweeps the same way, then blinks there twice: it's straight through or broken, or one end isn't plugged in all the way. It won't work.

- **Red by the LocalTalk port**, blinking twice with no sweep first: no cable was tested, because the test needs the LocalTalk chip and it isn't there or doesn't have TashTalk on it. See [below](#without-the-localtalk-chip).

<img src="images/lights/cable-pass.gif" width="120" alt="Green along the bottom: a crossover"> <img src="images/lights/cable-fail.gif" width="120" alt="Red along the bottom: not a crossover"> <img src="images/lights/cable-no-chip.gif" width="120" alt="Two red blinks at the bottom middle: no cable tested">

The test can't check pins 1 and 2, the printer's ready signal. A cable crossed on every other pin but straight on those two would pass and still not work. That's rare, but if a green cable gives you orange embers with the printer on and selected, check pins 1 and 2 with a multimeter as described in [Troubleshooting](Troubleshooting#the-cable-must-be-a-crossover).

There's also a **test** key on the [settings page](Settings-and-Updates), under cable, which runs the same test and says the answer in words.

### Without the LocalTalk chip

The test runs through the LocalTalk chip, so an AirWriter without one can't test cables. Instead of blaming the cable, it blinks red twice by the LocalTalk port, and the settings page says why:

- **AirWriter can't find a LocalTalk chip.** The socket is empty, or the chip isn't pushed all the way in or is in backwards.
- **The LocalTalk chip isn't running TashTalk.** A new chip comes blank. A **flash** key appears beside **test** on the settings page: unplug the cable, press **flash**, then plug it back in and test again.
- **The LocalTalk chip isn't answering.** LocalTalk mode is on, and AirWriter can't check the chip while it is. Slide DIP switch 2 OFF, restart, and test again to find out which of the two above it is.

[LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk)) covers fitting and flashing the chip. AirPrint doesn't need it.

## Factory reset

A factory reset erases your Wi-Fi network, the printer name, the hostname and every setting, and
starts AirWriter in setup mode as if it were new. Afterwards, set it up again from [Setup](Setup).

**Hold the button while AirWriter is running:**

1. Press and hold the test dot. After a second, an orange sweep starts clockwise from the top of
   the panel and slowly turns red as it fills.
2. **Changed your mind? Let go.** The sweep winds back and nothing happens.
3. Keep holding for about 8 seconds. The panel flashes white and red: this is the point of no
   return, and your settings are erased. The red drains into the test dot and blinks white twice.
4. Let go. AirWriter restarts (rainbow spin) and comes up in setup mode (blue double blink).

<img src="images/lights/reset-cancel.gif" width="120" alt="Hold, then let go: the sweep winds back"> <img src="images/lights/reset.gif" width="120" alt="Hold to the end: erased, restart, setup">

**If AirWriter won't start properly** (stuck, dark, or misbehaving after an update), use the
reset that works even when the firmware doesn't:

1. Unplug the USB-C cable.
2. Press and hold the test dot.
3. Keep holding while you plug the cable back in, and for about 6 more seconds, until the panel
   lights up. Then let go.
4. The panel stays dark while you hold, then shows the rainbow spin, the red flash and drain, and
   the two white blinks. AirWriter starts in setup mode, running the last version of the firmware
   that worked: the newest one it has finished a print job with.

AirWriter keeps that version aside, and updates never write over it, so this reset always has
something to go back to. If it was kept current, a reset doesn't take it back to an old version.

<img src="images/lights/reset-power-up.gif" width="120" alt="Dark while held, spin, red flash and drain, two white blinks, setup">

## Print one every time it powers up

[DIP switch 4](DIP-Switches) prints a test page each time AirWriter starts and has joined your Wi-Fi.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
