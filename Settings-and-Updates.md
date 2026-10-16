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

**The lamps at the top.** There are three pairs. Hold the pointer over one for a second to see what it says.

| Lamp | Left light | Right light |
|---|---|---|
| error / pwr | Red when the printer needs attention or the last job failed | Green when powered |
| network | Green when it is on a Wi-Fi network | Blinks each time the page checks in |
| printer / job | Green when the printer is connected and ready | Amber while printing |

**Last job.** Under the lamps, the name of the most recent job, or "No job yet".

**wi-fi.** The networks nearby. The one you're on has a tick and shows its address.

- Press **scan** to look again. Scanning interrupts the Wi-Fi radio for a moment.
- Tap a network, type its password, and press **join**. AirWriter restarts and joins it. This takes about half a minute.
- Tap **Other...** for a hidden network.
- On your current network, tap **change password** if the password changed.
- If the new network can't be joined, AirWriter goes back to its setup network after about a minute. See [Setup](Setup).

**halftone.** How AirWriter turns grays and photos into black dots. Tap one. The preview shows what it does.

| Choice | Best for |
|---|---|
| **Atkinson** | Most pages. Keeps small text readable. This is the default. |
| **Floyd-Steinberg** | Photographs. The smoothest gradients. |
| **Ordered** | Small text. You can see a fine weave in flat gray areas. |
| **Threshold** | Line art and logos. Everything is plain black or white. |

**printer.** Three settings, and a **save** key:

- **model** and **name**: the name your iPhone and Mac show in their print lists. The default is "ImageWriter II". It's just a label and doesn't change how AirWriter prints. Choose **Other...** to type any name (up to 31 characters).
- **hostname**: the address of this page and the printer. Use only letters, numbers and hyphens, and no spaces. Picking a model also fills in a matching hostname, which you can change.

**localtalk.** Only shown on dongles with the LocalTalk chip fitted. The **flash** key writes the LocalTalk software into that chip. You should not need it. If you do use it, unplug the LocalTalk cable first, and turn off LocalTalk mode on the [DIP switches](DIP-Switches) (and restart) beforehand. AirWriter refuses to flash while LocalTalk is running. The **cable** key tests a printer cable plugged into both the SERIAL and LocalTalk ports and says whether it's a crossover; see [Test a cable](Test-Button#test-a-cable).

**The footer.** **copy printer address** copies the printer's address for adding it by hand on a Mac (see [Setup](Setup)). **update firmware** is described below. The version number is on the right.

## Saving changes

The halftone and printer settings are saved the moment you tap or press **save**, but they take effect **the next time the AirWriter restarts**. To restart it, unplug the USB-C cable for a few seconds and plug it back in. Changing Wi-Fi restarts it by itself.

After you change the name or hostname, your phone or Mac may keep showing the old name for a while (up to about an hour). On a Mac, if the old entry stops working, remove it and add the printer again. See [Troubleshooting](Troubleshooting).

## Firmware updates

You update AirWriter today by uploading a firmware file in your browser.

1. Get the new firmware file, `airwriter.bin`. Ready-made downloads are coming soon; for now, build it from the source (see the README on the project page).
2. **Wait until nothing is printing.** An update restarts the AirWriter, which would cut a job in half. The panel should show Ready or Asleep.
3. Open the settings page and click **update firmware** at the bottom.
4. Choose the `airwriter.bin` file.
5. The page says **Installing** and counts down. Don't unplug anything. AirWriter restarts by itself when it's done.
6. Check the version number at the bottom of the page.

If the file isn't a valid firmware image, or the upload is cut off, the page says "Rejected" and AirWriter keeps running the version it already had. Your Wi-Fi and settings are kept when you update.

If a new version installs but doesn't come up properly (it can't get onto your Wi-Fi or start the printer service), AirWriter goes back to the version it had before at its next restart. And if it ever won't start at all, the [power-up factory reset](Test-Button#factory-reset) brings back the firmware it shipped with.

## Coming soon

- **Signed firmware updates from GitHub.** For now, upload the file as described above.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
