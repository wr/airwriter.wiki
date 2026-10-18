# Settings and Updates

AirWriter has a small settings page you open in a web browser. Use it to change Wi-Fi, pick how pictures are printed, rename the printer and update the firmware.

## Open the page

On a phone or computer that is on the same Wi-Fi as the AirWriter, go to:

**`http://imagewriter-xxxx.local/`**

The `xxxx` is the same four characters you saw in the setup network name (`AirWriter-xxxx`). If you rename the hostname (see below), use the new name.

If the page doesn't open:

- Make sure you typed `http://`, not `https://`.
- Some devices can't find `.local` names. Look for `imagewriter-xxxx` in your router's list of connected devices and use the address it shows.
- Check that your phone isn't on a guest network.

**There is no password on this page.** Anyone on your Wi-Fi can open it. Only use AirWriter on a network you trust.

## What is on the page

Every section works the same way: its name, what it shows, and along the bottom a line of text on the left and its keys on the right. The text says what to do next, or how the last press went.

**The lamps at the top.** There are three pairs. Hold the pointer over one for a second to see what it says.

| Lamp | Left light | Right light |
|---|---|---|
| error / pwr | Red when the printer needs attention or the last job failed | Green when powered |
| network | Green when it is on a Wi-Fi network | Blinks each time the page checks in |
| printer / job | Green when the printer is connected and ready | Amber while printing |

**The ribbon.** Next to the printer's name under "AirWriter": *colour ribbon* or *black ribbon*, whichever the printer last said it had. Colour pages print in colour only with the colour ribbon in; on a black ribbon they print in gray.

**Last job.** Under the lamps, the name of the most recent job, or "No job yet".

**wi-fi.** The networks nearby. The one you're on has a tick and shows its address.

- Press **scan** to look again. Scanning interrupts the Wi-Fi radio for a moment.
- Tap a network, type its password, and press **join**. AirWriter restarts and joins it. This takes about half a minute.
- Tap **Other...** for a hidden network.
- If your network's password changed, tap your network, type the new password and press **join**.
- If the new network can't be joined, AirWriter goes back to its setup network after about a minute. See [Setup](Setup).

**halftone.** How AirWriter turns grays and photos into dots. Pick one with the keys under the sheet. The sheet shows the same page printed that way, drawn as ink on paper rather than as a bitmap, and with the colour ribbon in it shows the page in colour. On paper the first three look much the same; pick by eye.

| Choice | Best for |
|---|---|
| **Atkinson** | Most pages. Keeps small text readable. This is the default. |
| **Floyd-Steinberg** | Photographs. The smoothest gradients. |
| **Blue noise** | Photographs and flat tints. Even grain with no pattern in it, and text stays exactly where it was drawn. |
| **Ordered** | Small text. You can see a fine weave in flat gray areas. |
| **Threshold** | Line art and logos. Everything is plain black or white. |

A halftone you tap is used from the next page you print. Nothing to restart.

**printer.** Three settings, the printer's address, and two keys:

- **model** and **name**: the name your iPhone and Mac show in their print lists. The default is "ImageWriter II". It's just a label and doesn't change how AirWriter prints. Choose **Other...** to type any name (up to 31 characters).
- **hostname**: the address of this page and the printer. Use only letters, numbers and hyphens, and no spaces. Picking a model also fills in a matching hostname, which you can change.
- **address**: the printer's full address, for adding it by hand on a Mac (see [Setup](Setup)). You can't type in it; it follows the hostname. Click **copy**, at its right end, to copy it.

Press **save** to save the model and hostname.

**firmware.** A checkbox to install new releases automatically, the version running and whether there's a newer one, and an **update** key. See [Firmware updates](#firmware-updates) below.

**cable.** The **test** key tests a printer cable plugged into both the SERIAL and LocalTalk ports and says whether it's a crossover; see [Test a cable](Test-Button#test-a-cable). If the test finds the LocalTalk chip without TashTalk on it, a **flash** key appears beside **test**; see [LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk)). This section only shows on an AirWriter with a LocalTalk port.

**The footer.** Who made AirWriter, a link to the project on GitHub with its star count (when your phone or computer can reach the internet), and a link to donate.

## Saving changes

The halftone takes effect right away. The printer settings (name and hostname) are saved the moment you press **save**, but they take effect **the next time the AirWriter restarts**, and the page says so. To restart it, unplug the USB-C cable for a few seconds and plug it back in. Changing Wi-Fi restarts it by itself.

After you change the name or hostname, your phone or Mac may keep showing the old name for a while (up to about an hour). On a Mac, if the old entry stops working, remove it and add the printer again. See [Troubleshooting](Troubleshooting).

## Firmware updates

New firmware comes out as releases on the project's [GitHub page](https://github.com/wr/airwriter/releases). AirWriter can fetch them itself, and it only installs firmware I've signed. A file that has been changed, or that someone else built, is refused.

The **firmware** section of the settings page shows the version running and what it found:

- **update** looks for a new release. The page also looks by itself when you open it, at most once an hour. When there's a newer one, the page says so and **update** lights up: press it again and AirWriter downloads the release, checks its signature, and restarts into it. That takes about a minute. Don't unplug it meanwhile.
- **Install new releases automatically** lets AirWriter update itself. With it ticked, AirWriter looks for a new release once a day and installs it once nothing has printed for 10 minutes. Unticked, which is how it comes, it never contacts GitHub unless you open the page or press update.
- **install a release from a file** installs one you downloaded. See [Updating from a file](#updating-from-a-file).

An update never starts while something is printing. If a job arrives while a release is downloading, the download stops and the job prints; with auto on, AirWriter tries again later. Your Wi-Fi and settings are kept when you update.

### Updating from a file

You can also install a release by hand, for example to go back to an older one.

1. Download `airwriter-esp32s3.bin` from the release you want on the [Releases page](https://github.com/wr/airwriter/releases).
2. Open the settings page and click **install a release from a file** in the **firmware** section.
3. Choose the file.
4. The page says **Installing** and counts down. AirWriter restarts by itself when it's done.
5. Check the version in the **firmware** section.

If the file isn't signed with my key, has been changed, or the upload is cut off, the page says "Rejected" and AirWriter keeps running the version it had. If something is printing, it says so; try again when the job is done.

### If an update goes wrong

If a new version installs but doesn't come up properly (it can't get onto your Wi-Fi or start the printer service), AirWriter goes back to the version it had before at its next restart. Auto-update won't install that version again, though you can still install it by hand. And if it ever won't start at all, the [power-up factory reset](Test-Button#factory-reset) brings back the last version that finished a print job. AirWriter keeps that version aside, and updates never write over it.

### If you build your own firmware

The build signs the firmware with a key of your own, and tells you how to make one the first time. Once your build is on an AirWriter, that AirWriter only takes firmware signed with your key, and it won't install my releases. The settings page says so. To go back, flash a release over USB:

```
esptool.py --chip esp32s3 erase_region 0xf000 0x2000
esptool.py --chip esp32s3 erase_region 0x12000 0x2000
esptool.py --chip esp32s3 write_flash 0x20000 airwriter-esp32s3.bin
```

To check that a release you downloaded is mine, verify it against the public key in the repository:

```
espsecure.py verify_signature --version 2 --keyfile firmware/keys/airwriter-release.pub.pem airwriter-esp32s3.bin
```

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
