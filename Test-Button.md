The test button is in the middle of the panel, marked with a black dot. No phone or Wi-Fi needed.

| Press | Result |
|---|---|
| Tap | A test page, or a cable test when the printer isn't ready |
| Tap while something prints | Stops it |
| Hold 8 seconds | Factory reset |
| Hold while plugging in | Factory reset, back to the last firmware that printed |

## Test page

Tap the button for a test page on the printer on port 1, or on port 2 if port 1 has none. With no printer on either, it prints on the first Ready printer under **Printers** that has **Share over AirPrint** on, such as a LaserWriter on AppleTalk.

To test another printer, press **Print Test Page** on that printer's page under **Printers** on the [settings page](Settings-and-Updates). For what's on the page, see [Test pages](Printers#test-pages).

The panel plays the print head pattern while the page prints.

## Stop a print

Tap the button while anything prints to stop it: a test page, or a job from a phone, a Mac or a vintage Mac. The print head stops and fades. You can also press **Cancel** under **Print Jobs** on the [settings page](Settings-and-Updates#print-jobs).

<img src="images/lights/cancelled.gif" width="120" alt="The print head stops and fades">

A sheet the printer has already started still comes out. A tap while it finishes flashes two orange rings around the test button and does nothing else.

A tap while AirWriter looks for printers flashes the same rings after 3 seconds. Try again in half a minute. A tap during an update stops the update and prints a test page.

## Test a cable

An ImageWriter, a StyleWriter, a Personal LaserWriter 300 or LS, or a LaserWriter Select 300 needs a [crossover cable](Troubleshooting#crossover-cable), and many cables sold for them are wired straight through. To check one:

1. Unplug the cable from the printer, and anything else from AirWriter's ports.
2. Plug one end into port 1 and the other into port 2.
3. Tap the test button.

| | Panel | Cable |
|---|---|---|
| <img src="images/lights/cable-pass.gif" width="120" alt="Green along the top: a crossover"> | Green sweep along the top, then a green glow | Crossover. Ready to use. |
| <img src="images/lights/cable-fail.gif" width="120" alt="Red along the top: not a crossover"> | Red sweep along the top, then two red blinks | Straight-through, broken or not fully plugged in. |
| <img src="images/lights/cable-no-chip.gif" width="120" alt="Two red blinks at the top middle: no cable tested"> | Two red blinks at the top middle, no sweep | No result. Press **Test Cable…** on the settings page, which shows why. |

**Test Cable…** on the printer's page under **Printers** on the [settings page](Settings-and-Updates) runs the same test.

AirWriter LC has one port, so check the cable with a multimeter. See [Crossover cable](Troubleshooting#crossover-cable).

## Factory reset

A factory reset erases your Wi-Fi network, printers and settings, and starts setup again. See [Setup](Setup).

**While AirWriter is running**

1. Hold the test button. An orange sweep fills the panel and turns red.
2. To cancel, let go before it's full.
3. At about 8 seconds the panel flashes white and red. Your settings are erased.
4. Let go. AirWriter restarts into setup, with a blue double blink.

<img src="images/lights/reset-cancel.gif" width="120" alt="Hold, then let go: the sweep winds back"> <img src="images/lights/reset.gif" width="120" alt="Hold to the end: erased, restart, setup">

**When AirWriter won't start**

1. Unplug the USB-C cable.
2. Hold the test button.
3. Plug the cable back in, keep holding for about 6 seconds until the panel lights up, then let go.

AirWriter starts in setup, on the last firmware version that finished a print. Updates never overwrite that version.

<img src="images/lights/reset-power-up.gif" width="120" alt="Dark while held, rainbow wave, red flash and drain, two white blinks, setup">

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
