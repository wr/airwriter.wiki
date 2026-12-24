## Open the page

On a phone or computer on the same Wi-Fi as AirWriter, go to **`http://airwriter-xxxx.local/`**, with the four characters from the setup network's name.

If the page doesn't open:

- Type `http://`, not `https://`.
- Look up AirWriter's address in your router's list of devices, and use that.
- Check that your phone isn't on a guest network.

The page has no password, so anyone on your Wi-Fi can open it.

## Settings

Changes save immediately.

| Item | Settings |
|---|---|
| **Printers** | Your printers and their settings, and each printer's address for adding it by hand on a Mac. See [Printers](Printers). |
| **Computers** | Vintage computers that have connected. See [Computers](#computers). |
| **Print Jobs** | What's printing now and the last 20 jobs. See [Print jobs](#print-jobs). |
| **Printer Sharing** | AirPrint on or off for all printers, and connections for vintage Macs. See [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)). |
| **Wi-Fi** | Network, IP address and host name |
| **About** | Firmware version and updates, Appearance, Rainbow status lights, statistics, log, erase and restart |

### Computers

Each vintage computer that connects over AppleTalk is listed, with its picture, name and model. A green light means it's connected. Not every computer has a light.

Open a computer for its address and when it was last active. If it has no name or model, set them there.

**Remove Computer…** takes it off the list. A computer that's still connected comes back.

### Print jobs

- **Cancel.** Stops the job that's printing. A sheet the printer has already started still comes out.
- **Clear.** Empties the list of past jobs. Restarting AirWriter empties it too.

Each job shows its name, where it came from, its printer and how it ended. Jobs from vintage Macs show as **Untitled**, because their names never reach AirWriter.

AirWriter prints one job at a time. Others wait on the phone or computer that sent them, so they aren't listed until they start.

### Wi-Fi

- **Wi-Fi network.** Press **Change…**, pick a network, type its password and press **Join**. AirWriter restarts on the new network in about half a minute. If it can't connect, setup starts again after about a minute.
- **Host name.** The name in AirWriter's address, without `.local`. Letters, numbers and hyphens only. A new name takes effect after a restart. Press **Restart…** under it, and the page opens at the new address.

After a rename, the old name may stay on AirPrint for up to an hour.

### About

- **Version.** The current firmware, with **Check Now**.
- **Update automatically.** Installs new firmware once a day, when nothing is printing. Off by default.
- **Install from a file.** See [Updating from a file](#updating-from-a-file).
- **Appearance.** The settings page's colors: **Platinum**, **Snow White**, **Brittle and Yellow** or **Bondi**.
- **Rainbow status lights.** A slow rainbow drift on the panel in place of white. See [Status Lights](Status-Lights#rainbow-status-lights).
- **Share anonymous statistics.** Printer models and page counts, sent about once a day with nothing that identifies you. On by default.
- **Log.** Recent activity and errors. See [Reporting a problem](Troubleshooting#reporting-a-problem).
- **Erase All Settings…** Erases Wi-Fi, printers and settings, and starts setup again.
- **Restart…** Restarts AirWriter after the current page.

## Firmware updates

New firmware is published on the project's [Releases page](https://github.com/wr/airwriter/releases). Only firmware I've signed installs.

Press **Check Now** under **About**, then **Install** when an update is available. Installing takes about a minute; keep AirWriter plugged in. Your settings stay as they are.

Updates wait for printing to finish.

### Updating from a file

1. Download `airwriter-2026.11.bin` from the [Releases page](https://github.com/wr/airwriter/releases).
2. On the settings page, open **About** and press **Choose File…** next to **Install from a file**.
3. Choose the file. AirWriter restarts when it's done.

### Recovery

If an update doesn't start properly, AirWriter goes back to the previous version at the next restart. If AirWriter won't start at all, use the [power-up factory reset](Test-Button#factory-reset).

### Custom firmware

A custom build signs firmware with your own key, and the first build shows how to make one. An AirWriter running your build only installs firmware signed with your key. To go back to my releases, flash one over USB:

```
esptool.py --chip esp32s3 erase_region 0xf000 0x2000
esptool.py --chip esp32s3 erase_region 0x12000 0x2000
esptool.py --chip esp32s3 write_flash 0x20000 airwriter-2026.11.bin
```

To verify a release against the public key in the repository:

```
espsecure.py verify_signature --version 2 --keyfile firmware/keys/airwriter-release.pub.pem airwriter-2026.11.bin
```

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
