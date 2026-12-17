Each of AirWriter's ports has a LocalTalk chip of its own. The program on it is **TashTalk**, written by Tashtari ([lampmerchant/tashtalk](https://github.com/lampmerchant/tashtalk)). LocalTalk's signal is fast and has to be timed exactly. TashTalk takes care of that and hands the rest of AirWriter plain data.

The chips are for a [vintage Mac](Vintage-Macs-(LocalTalk)) or a [LaserWriter](LaserWriters) on a LocalTalk cable, and for [testing a cable](Test-Button#test-a-cable). AirWriter installs TashTalk on both by itself when it starts. AirWriter LC has no LocalTalk.

## If a chip isn't ready

The **LocalTalk** card under **Printer Sharing** on the [settings page](Settings-and-Updates#open-the-page) shows one of these:

| Message | What to do |
|---|---|
| **The LocalTalk chip needs TashTalk.** | Press **Flash TashTalk**. See [Flash TashTalk](#flash-tashtalk). |
| **The LocalTalk chip isn’t responding.** | Unplug AirWriter for a few seconds and plug it back in. |
| **No LocalTalk chip.** | Unplug AirWriter for a few seconds and plug it back in. If the message comes back, open a [GitHub issue](https://github.com/wr/airwriter/issues). |

A printer on a [crossover cable](Troubleshooting#crossover-cable) prints without the chips.

## Flash TashTalk

1. Unplug the LocalTalk cable.
2. Wait until nothing is printing.
3. Press **Flash TashTalk** on the **LocalTalk** card. It takes about two seconds, and the panel finishes with a green ripple.
4. Plug the LocalTalk cable back in.

Your settings and Wi-Fi stay as they are.

| The page says | What to do |
|---|---|
| **TashTalk is already installed.** | Nothing. |
| **The printer is busy. Try again when it’s done.** | Wait for the page to finish, then try again. |
| **Still looking for printers. Try again in half a minute.** | AirWriter just started, or you pressed **Look for Printers**. Wait, then try again. |
| **TashTalk didn’t install correctly. Try again.** | Try again. A failed flash never locks the chip. |
| **Can’t reach the LocalTalk chip.** | Unplug AirWriter for a few seconds, plug it back in and try again. If it still fails, open a [GitHub issue](https://github.com/wr/airwriter/issues). |
| **Can’t reach AirWriter.** | Check you're on the same Wi-Fi, reload the page and try again. |

## About TashTalk

TashTalk is free software, under the GPL-3.0. AirWriter writes TashTalk 2.1.3 exactly as it was released, with one change: it leaves low-voltage programming switched on, so that AirWriter can write the chip again later. The release file and its source are in the AirWriter repository, in [firmware/components/pic_prog](https://github.com/wr/airwriter/tree/main/firmware/components/pic_prog).

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
