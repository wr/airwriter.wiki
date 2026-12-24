Vintage Macs can print to your ImageWriters, StyleWriters and LaserWriters over AppleTalk, alongside AirPrint. Each printer appears in the Chooser under its own name. Pages print exactly as they look on the Mac.

## Connections

Turn on each connection you use under **Printer Sharing** on the [settings page](Settings-and-Updates).

| Connection | For |
|---|---|
| **LocalTalk** | A Mac on a LocalTalk cable |
| **EtherTalk** | Macs on your network, with Ethernet or a BlueSCSI Wi-Fi adapter, and Macs in Basilisk II |
| **Infinite Mac** | Macs in a web browser, at infinitemac.org |

Infinite Mac is off by default. The others are on.

Each card shows how many computers are connected. Their names are under [Computers](Settings-and-Updates#computers). The **LocalTalk** card shows the port the cable is in.

**Basilisk II.** In Basilisk II's **Ports** settings, turn on **Tunnel Mac OS networking over UDP** and **Tunnel AppleTalk only**. Then choose EtherTalk in the Mac's Network control panel. The Mac shows up under **EtherTalk**.

**Tunnel AppleTalk only** keeps the Mac on the internet. Older versions of Basilisk II don't have it, and the Mac loses the internet while the tunnel is on.

**Infinite Mac.** **Set Up…** on the card shows a zone name. Anyone with that name can print to your printers, so keep it private. To use a zone you already have, type its name.

1. Press **Set Up…** and pick a **Timeout**. Infinite Mac switches off that long after you switch it on, 1 hour unless you pick another.
2. Press **Enable and Open Infinite Mac**. It opens in a new tab.
3. Install your printer's driver on the Mac there. See [What you need](#what-you-need).

SheepShaver and Mini vMac aren't supported.

## What you need

- **A Mac.** Any Mac with a printer port, or on your network.
- **For LocalTalk, a cable** from the Mac's printer port to AirWriter's port 1 or port 2. The same Apple 8-pin cable as for the ImageWriter works.
- **For an ImageWriter, Apple's AppleTalk ImageWriter driver.**
- **For a StyleWriter, Apple's Color SW 2500 driver** (Color StyleWriter 2200, 2400 and 2500) **or Color SW 1500 driver** (StyleWriter, StyleWriter II, StyleWriter 1200 and Color StyleWriter 1500). Both are linked from [Supported Printers](Supported-Printers).
- **For a LaserWriter, Apple's LaserWriter driver**, included with Mac OS.

AirWriter LC has no LocalTalk. Use EtherTalk or Infinite Mac.

## Installing the ImageWriter driver

Use **AppleTalk ImageWriter**, not the plain **ImageWriter** driver. The plain one only works with a printer plugged straight into the Mac.

If the driver is missing:

1. Download **Printing_Software.zip** from Apple's [older software downloads archive](https://www.macintoshrepository.org/6877-apple-older-software-downloads-archive) on Macintosh Repository, and unzip it.
2. Copy `AppleTalk_ImageWriter_7.0.1.sea.bin` to the Mac and open it with StuffIt Expander.
3. Double-click the `.sea` file to unpack **AppleTalk ImageWriter**.
4. Drag **AppleTalk ImageWriter** onto the System Folder, then restart.

## Choosing the printer

1. Set up AppleTalk for your connection:
   - **LocalTalk.** In the **AppleTalk** control panel, set **Connect via** to **Printer Port**. On older systems, choose **Printer Port** in the **Network** control panel.
   - **Network or emulator.** Choose **EtherTalk**.
2. Open the **Chooser** from the Apple menu.
3. Click **AppleTalk ImageWriter**, **LaserWriter**, or **Color SW 2500** or **Color SW 1500** for a StyleWriter.
4. Set **AppleTalk** to **Active**.
5. Click your printer's name.

Then print as usual. Each page takes a couple of minutes. While AirWriter prints something else, the Mac waits and tries again.

Printer not in the Chooser? Check that the printer is under **Printers** on the settings page, and that the Mac's connection is on under **Printer Sharing**. Infinite Mac switches off when its timeout ends. See [Troubleshooting](Troubleshooting#vintage-macs).

## Thanks to Tashtari

LocalTalk runs on [TashTalk](https://github.com/lampmerchant/tashtalk) by Tashtari, a whole LocalTalk interface in one tiny chip. You can support Tashtari's work on [Ko-fi](https://ko-fi.com/tashtari).

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
