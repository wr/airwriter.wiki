## Open the page

On a phone or computer on the same Wi-Fi as AirWriter, go to **`http://airwriter-xxxx.local/`**, with the four characters from the setup network's name. An AirWriter set up before this version stays at **`http://imagewriter-xxxx.local/`**.

If the page doesn't open:

- Type `http://`, not `https://`.
- Look up AirWriter's address in your router's list of devices, and use that.
- Check that your phone isn't on a guest network.

The page has no password, so anyone on your Wi-Fi can open it.

## Settings

Changes save immediately.

| Item | Settings |
|---|---|
| **Printers** | Your printers and their settings. See [Printers](Printers). |
| **AirPrint** | AirPrint on or off for all printers, and each printer's address for adding it by hand on a Mac. See [Add a printer by address on a Mac](Troubleshooting#add-a-printer-by-address-on-a-mac). |
| **AppleTalk** | Connections for vintage Macs. See [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)). |
| **Wi-Fi** | Network, IP address and host name |
| **About** | Firmware version and updates, log, restart, erase, Appearance, statistics and Rainbow status lights |

### Wi-Fi

- **Wi-Fi network.** Press **Change…**, pick a network, type its password and press **Join**. AirWriter restarts on the new network in about half a minute. If it can't connect, setup starts again after about a minute.
- **Host name.** The name in AirWriter's address, without `.local`. Letters, numbers and hyphens only. A new name takes effect after a restart.

After a rename, the old name may stay on AirPrint for up to an hour.

### About

- **Version.** The current firmware, with **Check Now**.
- **Update automatically.** Installs new firmware once a day, when nothing is printing. Off by default.
- **Install from a file.** See [Updating from a file](#updating-from-a-file).
- **Log.** Recent activity and errors. See [Reporting a problem](Troubleshooting#reporting-a-problem).
- **Erase All Settings…** Erases Wi-Fi, printers and settings, and starts setup again.
- **Restart…** Restarts AirWriter after the current page.
- **Appearance.** The settings page's colors: **Platinum**, **Snow White**, **Brittle and Yellow** or **Bondi**.
- **Share anonymous statistics.** Printer models and page counts, sent about once a day with nothing that identifies you. On by default.
- **Rainbow status lights.** A slow rainbow drift on the panel in place of white. See [Status Lights](Status-Lights#rainbow-status-lights).

## Firmware updates

New firmware is published on the project's [Releases page](https://github.com/wr/airwriter/releases). Only firmware I've signed installs.

Press **Check Now** under **About**, then **Install** when an update is available. Installing takes about a minute; keep AirWriter plugged in. Your settings stay as they are.

Updates wait for printing to finish.

### Updating from a file

1. Download `airwriter-esp32s3.bin` from the [Releases page](https://github.com/wr/airwriter/releases).
2. On the settings page, open **About** and press **Choose File…** next to **Install from a file**.
3. Choose the file. AirWriter restarts when it's done.

### Recovery

If an update doesn't start properly, AirWriter goes back to the previous version at the next restart. If AirWriter won't start at all, use the [power-up factory reset](Test-Button#factory-reset).

### Custom firmware

A custom build signs firmware with your own key, and the first build shows how to make one. An AirWriter running your build only installs firmware signed with your key. To go back to my releases, flash one over USB:

```
esptool.py --chip esp32s3 erase_region 0xf000 0x2000
esptool.py --chip esp32s3 erase_region 0x12000 0x2000
esptool.py --chip esp32s3 write_flash 0x20000 airwriter-esp32s3.bin
```

To verify a release against the public key in the repository:

```
espsecure.py verify_signature --version 2 --keyfile firmware/keys/airwriter-release.pub.pem airwriter-esp32s3.bin
```

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
