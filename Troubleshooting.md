Start with the panel on top of AirWriter. Every pattern is on [Status Lights](Status-Lights).

| | Panel | Section |
|---|---|---|
| <img src="images/lights/offline.gif" width="90" alt="Dim orange embers"> | Dim orange embers | [Offline](#offline) |
| <img src="images/lights/attention.gif" width="90" alt="Amber double ripple"> | Amber double ripple | [Needs attention](#needs-attention) |
| <img src="images/lights/failed.gif" width="90" alt="Red flashes, then red pulse"> | Red flashes, then a red pulse | [The last job failed](#the-last-job-failed) |
| <img src="images/lights/setup.gif" width="90" alt="Blue double blink"> <img src="images/lights/joining.gif" width="90" alt="Blue rings"> | Blue blinks or rings that won't stop | [Wi-Fi](#wi-fi) |
| <img src="images/lights/ready.gif" width="90" alt="White breathing"> | White breathing, but nothing prints | [Not on AirPrint](#not-on-airprint) |

**Quick check:** press the [Test Button](Test-Button). If the test page prints, the printer and cable are fine, and the problem is Wi-Fi or your phone.

## Offline

Check, in order:

1. **Power.** The printer's power light is on.
2. **SELECT.** On an ImageWriter, the SELECT light is on. If not, press **SELECT**.
3. **Paper.** Loaded. Out of paper, an ImageWriter deselects itself.
4. **Cable.** Pushed in at both ends.
5. **Cable type.** A crossover. See [Crossover cable](#crossover-cable).

The panel turns white within a few seconds of the printer being ready.

Still offline with the printer on and selected? Switch the printer off and on. This helps most after AirWriter has lost power with the printer on.

**Several printers on one port?** Only the one plugged in is ready. The others show **Offline** until you plug them in. See [Several printers on one port](Printers#several-printers-on-one-port).

For a LaserWriter, check that it's on, warmed up and connected. It comes back online by itself.

## Needs attention

A page is waiting on the printer. See **Needs attention** on [ImageWriters](ImageWriters#needs-attention) or [StyleWriters](StyleWriters#needs-attention).

On a Mac, the queue may show **printer is offline** during the wait. Once the printer is ready, resume the job, or print again if the job is gone.

## The last job failed

The page didn't finish. Common causes:

- **Wi-Fi.** Your phone lost its connection, or the app closed, while sending. Print again from a spot with a better signal.
- **Ten minutes stuck.** Fix the printer, then print again.
- **The page itself.** Try another page, or another [halftone](Printers#halftone).
- **The printer's memory.** A page of very dense small type can be too much for a Personal LaserWriter 300 or LS, or a LaserWriter Select 300. The printer's page in **Printers** shows which page.

The red clears after a minute, or with the next job. The next page starts clean.

## Crossover cable

An ImageWriter, a StyleWriter, a Personal LaserWriter 300 or LS, or a LaserWriter Select 300 needs a crossover cable, wired like Apple's **590-0552** ("System/Peripheral-8"). Many cables sold as ImageWriter II cables are straight-through, and with one of those the printer always shows as offline.

To check a cable, plug it into port 1 and port 2 and tap the test button. Green means crossover. See [Test a cable](Test-Button#test-a-cable).

With a multimeter in continuity mode, probe **pin 1** on one plug and **pin 2** on the other. A beep means crossover. A crossover connects:

| End A | End B |
|---|---|
| 1 | 2 |
| 2 | 1 |
| 3 | 5 |
| 5 | 3 |
| 6 | 8 |
| 8 | 6 |
| 4 | 4 |
| 7 | 7 |

Avoid mini-DIN-8 cables made for S-Video or music gear. Some are missing wires.

## Not on AirPrint

Check, in order:

1. **Wi-Fi.** Your phone or computer is on the same network as AirWriter, not a guest network.
2. **Panel.** White or orange, not blue. Blue means AirWriter isn't on your Wi-Fi.
3. **Share over AirPrint.** On, in the printer's settings under **Printers** on the [settings page](Settings-and-Updates).
4. **AirPrint.** On, under **Printer Sharing**.
5. **6 printers or fewer.** See [Sharing](Printers#sharing).

**Duplicate printer on an iPhone.** After a restart, update or rename, an old entry can linger for up to an hour, and jobs sent to it wait forever. Cancel the job, turn the phone's Wi-Fi off and on, and pick the printer again.

**Mac.** If a printer stops working after a rename or update, remove it in **Printers & Scanners** and add it again.

### Add a printer by address on a Mac

If a printer doesn't appear in **Printers & Scanners**:

1. On the settings page, open the printer under **Printers** and press **Copy** next to its **Address**.
2. In **Printers & Scanners**, choose **Add Printer, Scanner or Fax…**, then the **IP** tab.
3. Paste the address into **Address** and click **Add**.

## Not in Printers

Check, in order:

1. **Power.** The printer is on. An ImageWriter also needs paper, with **SELECT** on.
2. **Look for Printers.** Press it under **Printers**.
3. **Add a Printer…** For an original ImageWriter or StyleWriter, or a printer that's switched off. Choose it from the list. If it isn't there, see [Other Printers](Other-Printers).
4. **LaserWriter.** On, warmed up and connected. For a LaserWriter on your network, turn on **EtherTalk** under **Printer Sharing**.
5. **Cable.** For an ImageWriter, a StyleWriter, a Personal LaserWriter 300 or LS, or a LaserWriter Select 300, a crossover. See [Crossover cable](#crossover-cable).

**LaserWriter not responding.** See [LaserWriters](LaserWriters#not-responding).

## Vintage Macs

- **Printer not in the Chooser.** Check that the printer is under **Printers** on the settings page, and that the Mac's connection is switched on under **Printer Sharing**. Infinite Mac switches off when its timeout ends.
- **Wrong driver.** An ImageWriter needs **AppleTalk ImageWriter**, and a LaserWriter needs **LaserWriter**. Set AppleTalk to **Active** in the Chooser.
- **The Mac says it can't communicate with the StyleWriter.** In the Chooser, click the printer's name, not **Printer Port**. If the name isn't listed, set the Mac's AppleTalk connection first. See [Choosing the printer](Vintage-Macs-(LocalTalk)#choosing-the-printer).
- **Printer busy.** Another page is printing. Wait for it to finish.

See [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)).

## Wi-Fi

- **2.4 GHz only.** 5 GHz-only networks won't work.
- **Mesh Wi-Fi.** After moving AirWriter or changing your mesh, unplug AirWriter and plug it back in.
- **Weak signal.** Pages send slowly, or the phone waits. Move AirWriter or a mesh node closer.
- **Router restart.** Blue rings while AirWriter reconnects on its own. Nothing to do.
- **Power cut.** If Wi-Fi was still down when AirWriter started, the blue double blink shows. Once Wi-Fi is back, unplug AirWriter and plug it back in.
- **New password or router.** Join the setup network again. See [Setup](Setup).

## Slow printing

Vintage printers are slow. See **Printing** on [ImageWriters](ImageWriters#printing), [StyleWriters](StyleWriters#printing) or [LaserWriters](LaserWriters#printing) for how long a page takes.

- **Weak signal.** Pages send slowly. See [Wi-Fi](#wi-fi).
- **Another job.** With more than one printer, a job waits while another printer is busy.

## High-pitched whine

A high-pitched whine near AirWriter comes from its USB-C charger. Some chargers whine with a light load. Plug AirWriter into a different charger.

## Reporting a problem

1. On the [settings page](Settings-and-Updates), open the printer under **Printers**.
2. Choose **Report a Problem…**, then **Download Log**.
3. Choose **Open Report…**. Say what you printed and what happened, then drag the log into the report.

For a problem that isn't about one printer, open **About**, then **Log**. Press **Download**, then **Report an issue**.

A log leaves out document names, your name, the names you give printers and your Wi-Fi network, so it's safe to post.

## Factory reset

To start over, hold the test button for 8 seconds. See [Factory reset](Test-Button#factory-reset).

## Still stuck?

Ask in the help forum on [Wells Workshop on Discord](https://discord.gg/gACNgfyB7k) and pick the AirWriter tag. Other owners can help too. For a bug, see [Reporting a problem](#reporting-a-problem).

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
