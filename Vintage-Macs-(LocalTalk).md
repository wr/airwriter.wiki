# Vintage Macs (LocalTalk)

AirWriter can also be a LocalTalk printer, so an old Mac with a printer port can print to your ImageWriter through it. **This part is new.**

## Where it stands

| | Status |
|---|---|
| The Mac finds the AirWriter in the Chooser | **Works.** It appears as an AppleTalk ImageWriter, under the printer name you chose (the default is "ImageWriter II"). |
| The Mac opens a connection and sends a page | **Works.** AirWriter accepts the page. |
| The page prints | **Works, newly.** AirWriter sends the page straight on to the ImageWriter, using the printer's own commands, so it comes out as the Mac drew it. |

AirPrint from your iPhone and Mac keeps working alongside it. The printer takes one job at a time: if a phone's page is printing, the Mac waits until it's done, and the other way round.

This has been tried on a Mac OS 8.1 machine (a Mac SE/30) with Apple's AppleTalk ImageWriter driver, version 7.0.1. Other setups may work. They just haven't been tested.

## What you need

- A Mac with a **printer port** (the round 8-pin serial port) running Mac OS 7 or 8.
- A LocalTalk connection from the Mac to the AirWriter's **LOCALTALK** port. On the bench, the Mac's printer port is joined to the AirWriter with the same kind of Apple 8-pin cable used for the printer. (See [Setup](Setup) for that cable.)
- Apple's **AppleTalk ImageWriter** driver, version 7.0.1. See below.
- **TashTalk on the AirWriter's LocalTalk chip.** An assembled AirWriter comes with it. If you built yours, see [LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk)).

## Turn LocalTalk on

1. Slide **DIP switch 2** ON and leave **switch 1** OFF. See [DIP Switches](DIP-Switches).
2. The LocalTalk side starts straight away. To turn it off again, set the switch back and restart the AirWriter by unplugging its USB-C cable for a few seconds.

AirWriter stays on your Wi-Fi the whole time. AirPrint keeps working.

## Install the Mac driver

The Mac needs Apple's **AppleTalk ImageWriter** driver. It's the Chooser driver for ImageWriters that were connected through LocalTalk.

**Don't use the plain "ImageWriter" driver.** That one is for a printer plugged directly into the Mac's serial port, and it will never find the AirWriter.

Mac OS 8.1 didn't include the AppleTalk ImageWriter driver on the test machine. If yours doesn't have it, install it:

1. Download Apple's **AppleTalk ImageWriter 7.0.1** installer. It was a file named `AppleTalk_ImageWriter_7.0.1.sea.bin` on Apple's old download site. Copies are kept on the Internet Archive. The AirWriter project doesn't host it, because it belongs to Apple.
2. Expand it with StuffIt Expander (a `.sea.bin` file is MacBinary plus a self-extracting archive). If you downloaded it on a modern computer, copy it to the old Mac on a disk or over the network.
3. Double-click the `.sea` file. It unpacks a file called **AppleTalk ImageWriter**.
4. Drag **AppleTalk ImageWriter** onto the closed System Folder (the Mac files it in Extensions), then restart.

## Find the AirWriter in the Chooser

1. Make sure AppleTalk is on and connected through the **printer port**:
   - Mac OS 8: open the **AppleTalk** control panel and set **Connect via** to **Printer Port**.
   - Mac OS 7.5 and later: open the **Network** control panel and choose **Printer Port** (LocalTalk).
2. Open the **Chooser** from the Apple menu.
3. Click the **AppleTalk ImageWriter** icon on the left.
4. Make sure **AppleTalk** is **Active** (bottom right).
5. Your printer name (by default "ImageWriter II") should appear in the list on the right. Click it.

If the name doesn't appear, check that DIP switch 2 is ON, the cable is firmly plugged in at both ends, and AppleTalk is set to the printer port. If you built your AirWriter, check that you flashed TashTalk onto its LocalTalk chip (see [LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk))).

Then print as usual from any application. Pages take a couple of minutes each on an older Mac; the Mac shows its usual printing progress while it sends.

## Thanks to Tashtari

The LocalTalk port runs on [TashTalk](https://github.com/lampmerchant/tashtalk), written by Tashtari. It fits a whole LocalTalk interface into one tiny chip, and without it AirWriter couldn't talk to an old Mac over LocalTalk at all. TashTalk is free software, and you can support Tashtari's work on [Ko-fi](https://ko-fi.com/tashtari).

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
