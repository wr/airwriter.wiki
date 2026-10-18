# Troubleshooting

Start with the panel on the front of the AirWriter. It tells you which of these to read. The full list of patterns is on [Status Lights](Status-Lights).

| | Panel | Name | Jump to |
|---|---|---|---|
| <img src="images/lights/offline.gif" width="90" alt="Dim orange embers"> | Dim orange embers | Printer offline | [Printer offline](#printer-offline-orange-embers) |
| <img src="images/lights/attention.gif" width="90" alt="Amber double ripple"> | Amber double ripple | Needs attention | [Needs attention](#needs-attention-amber-ripples) |
| <img src="images/lights/failed.gif" width="90" alt="Red flashes, then red pulse"> | Red flashes, then red pulse | Job failed | [Job failed](#job-failed-red) |
| <img src="images/lights/setup.gif" width="90" alt="Blue double blink"> <img src="images/lights/joining.gif" width="90" alt="Blue rings"> | Blue double blink or blue rings that won't stop | Not on Wi-Fi | [Wi-Fi problems](#wi-fi-problems) |
| <img src="images/lights/ready.gif" width="90" alt="White breathing"> | White breathing, but nothing prints | Ready | [My phone or Mac can't print](#my-phone-or-mac-cant-find-or-print-to-it) |

**Quick test:** press the [Test Button](Test-Button). If the test page prints, the AirWriter, cable and printer are fine, and the trouble is on the Wi-Fi or phone side. If it doesn't print, start with the printer and cable.

## Printer offline (orange embers)

This is shown when nothing is being printed and AirWriter can't reach the printer. It can't tell the causes apart, because to the AirWriter they all look the same. Check these, in order:

1. **Is the printer on?** Is its power light lit?
2. **Is it selected?** The SELECT light must be on. If it's off, press **SELECT**.
3. **Is there paper?** When the paper runs out, the printer turns on its error light and deselects itself. Load paper, then press **SELECT**.
4. **Is the cable pushed in at both ends?** Is it plugged into the **SERIAL** port, not the LocalTalk one?
5. **Is it the right cable?** See [The cable must be a crossover](#the-cable-must-be-a-crossover).

Once the printer is ready, the panel returns to white within a few seconds.

If the printer won't come back after you replug the cable or switch it on, it may be holding on to a half-received line. After five seconds the AirWriter sends it a "cancel line" code, and again every minute while it stays stuck. That usually clears it. If it doesn't, switch SELECT off and on, or switch the printer off and on.

## Needs attention (amber ripples)

A job is waiting on the printer. It has not been lost.

Check for:

- **Out of paper**, or paper not loaded properly.
- **A paper jam.**
- **SELECT is off.** Press it.
- **The ribbon**, if the printer stopped for another reason.

Then press **SELECT** so its light is on. The job carries on from where it paused, and the panel goes back to the print head pattern.

Your phone may show **Needs attention: check paper and SELECT** while it waits.

The AirWriter waits **ten minutes**. After that the job fails (see below).

If you tap Print while the printer is off or deselected, you'll see amber after a few seconds.

On a Mac, the print queue may say **printer is offline** a few seconds into an out-of-paper pause. Fix the paper and press SELECT. If the job is still in the queue, resume it. If it's gone, print again.

## Job failed (red)

The page did not finish printing. The red clears by itself after a minute, or when the next job starts. Likely reasons:

- **Your phone lost Wi-Fi, or you closed the app, while the page was still being sent.** Print again from a place with a better signal.
- **The printer was stuck for ten minutes.** Fix the printer ([Needs attention](#needs-attention-amber-ripples)), then print again.
- **The page couldn't be read.** Try printing something else, or choose a different halftone on the [settings page](Settings-and-Updates).

A failed job can leave a half-printed page. At the start of the next job, the AirWriter clears out whatever the printer was in the middle of, so the next page starts cleanly.

## The cable must be a crossover

The AirWriter needs a cable wired like the one that connected an Apple Macintosh to an ImageWriter: a crossover, such as Apple part number **590-0552** (also 590-0552-A, "System/Peripheral-8"). Any cable wired the same way works. Many cables sold as "ImageWriter II cables" are wired straight through. With one of those, the AirWriter thinks the printer is never ready. You see orange embers even though the printer is on, and a job turns amber a few seconds after you print.

The quickest check is the AirWriter itself: plug the cable into its **SERIAL** and **LocalTalk** ports and tap the test dot. Green means crossover, red means it won't work. See [Test a cable](Test-Button#test-a-cable).

To test any cable with a multimeter in continuity (beep) mode, which also checks pins 1 and 2:

1. Touch one probe to **pin 1** on one plug.
2. Touch the other probe to **pin 2** on the other plug.
3. **A beep means it's a crossover (good).** If you only get a beep from pin 1 to pin 1, it's a straight cable, and it won't work.

A true crossover connects:

| One end | Other end |
|---|---|
| 1 | 2 |
| 2 | 1 |
| 3 | 5 |
| 5 | 3 |
| 6 | 8 |
| 8 | 6 |
| 4 | 4 |
| 7 | 7 |

Mini-DIN-8 pins are numbered 1 to 8, but they're small. If you can't read the numbers on the plug, look up a Mini-DIN-8 pinout diagram first. Avoid mini-DIN-8 cables sold for S-Video or music gear. Some of them leave out wires.

## My phone or Mac can't find or print to it

**Both devices must be on the same Wi-Fi network.** Guest networks, and networks with "client isolation" turned on, stop devices from seeing each other.

**Two "ImageWriter II" entries on the iPhone.** Phones remember printers. After the AirWriter is restarted, updated or renamed, an old entry can stick around for up to about an hour. A job sent to the stale one sits at **Waiting** and never prints.

To fix it:

1. Cancel the waiting job.
2. Turn the phone's **Wi-Fi off, wait a few seconds, and turn it back on**.
3. Open the print sheet again and pick the printer.

The extra entry also goes away by itself after a while.

**On a Mac,** if the printer stops working after a rename or update, remove it in **Printers & Scanners** and add it again. See [Setup](Setup).

**The printer is not listed at all.** Check that the panel is showing white breathing or orange embers, not blue. Blue means it hasn't joined your Wi-Fi.

## Wi-Fi problems

**2.4 GHz only.** The AirWriter can't use a 5 GHz-only network.

**Mesh Wi-Fi.** When the AirWriter starts, it looks at all the channels and joins the strongest access point. Then it stays there and doesn't hop between mesh nodes. If you move the AirWriter, or change your mesh, unplug it and plug it back in so it can choose again.

**A weak signal** makes everything slow. Pages take a long time to send, or the phone sits at "Waiting". If you can, move the AirWriter or the nearest mesh node so they are closer.

**Your router restarted or Wi-Fi dropped while the AirWriter was running.** The panel shows blue rings and the AirWriter keeps retrying. It reconnects by itself when Wi-Fi returns. You don't need to do anything.

**Wi-Fi wasn't back yet when the AirWriter was powered up** (after a power cut, for example). It gives up after about a minute and shows the blue double blink. Your Wi-Fi settings are still saved. Wait until your Wi-Fi is working, then unplug the AirWriter and plug it back in.

**You changed your Wi-Fi password or router.** Join the AirWriter's setup network again (see [Setup](Setup)) and enter the new details.

## Printing is slow or looks stuck

- **The ImageWriter is slow.** Serial is slow. A full page of graphics takes a couple of minutes or more. The printer also stops and starts as it catches up. That's normal.
- **Jobs print one at a time.** A second job waits for the first.
- **The test button does nothing while a job is printing.**
- **The panel is amber.** See [Needs attention](#needs-attention-amber-ripples).
- **A job has been stuck for ten minutes.** It fails by itself and clears. Check the printer and try again.
- **The test page prints but phone jobs don't.** The problem is probably Wi-Fi, a stale printer entry or the signal. See above.
- **The phone says "Waiting" for a long time.** See the stale entries above.

## Start over: factory reset

If settings have got into a muddle, or AirWriter won't start properly, a factory reset erases every
setting so you can set it up again: hold the test dot for about 8 seconds, or hold it while
plugging in the power. The second one also goes back to the last firmware that printed for you.
Both are described on the [Test Button](Test-Button#factory-reset) page.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
