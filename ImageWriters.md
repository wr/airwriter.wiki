An ImageWriter connects to AirWriter's port 1 or port 2 and prints over AirPrint like any other printer. AirWriter prints to the ImageWriter II, the ImageWriter LQ, and the original ImageWriter and ImageWriter 15. See [Supported Printers](Supported-Printers#imagewriters) for each model's ribbons and drivers. Vintage Macs can print to it too; see [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)).

## Connect

1. Switch the printer off.
2. Connect a [crossover cable](Troubleshooting#crossover-cable) from AirWriter's port 1 or port 2 to the printer's serial port.
3. Plug AirWriter into a USB-C charger.
4. Switch the printer on, load paper and press **SELECT**.

The printer shows up in **Printers** on the [settings page](Settings-and-Updates), and on AirPrint, ready to print.

**Original ImageWriter and ImageWriter 15.** These need the 25-pin Mac cable instead. Press **Add a Printer…** and choose **ImageWriter** or **ImageWriter 15**.

## Ribbon

Pages print in color with a color ribbon, and in gray with a black one. The printer's page under **Printers** shows the ribbon that's in, next to **Ribbon**.

On a Mac, the ribbon also appears under **Supply Levels** in the printer's **Options & Supplies**. The bar stays full while a ribbon is in, and doesn't show how much ink is left.

## Printing

An ImageWriter prints on US Letter, with a quarter inch of margin at the sides and half an inch at the top and bottom. Choose US Letter in the print dialog.

Text and thin lines print sharp, hairlines included.

A full page of graphics takes a couple of minutes with a black ribbon and about 6 with a color one, with pauses while the printer catches up.

The quality setting in the print dialog sets how the page prints:

| Quality | Prints |
|---|---|
| **Draft** | Lighter, in about half the time. |
| **Normal** | The everyday page. |
| **Best** | Smoother, with no lines between the print head's passes. Takes about twice as long. |

An iPhone starts on **Best** in Photos and on **Normal** in Mail.

## Darkness

For darker text and blacks, open the ImageWriter's page in **Printers** and set **Darkness** to **Dark**. It works with every quality and either ribbon, from the next page.

**Dark** takes up to twice as long, and about the same on **Best**. Pages from a vintage Mac's own ImageWriter driver print as usual.

## Needs attention

A page is waiting on the printer. Check:

- **Paper.** Out or misloaded.
- **A paper jam.**
- **The cover.** Open.
- **SELECT.** Off.

Fix it and press **SELECT**. The page carries on where it stopped. After ten minutes of waiting, the job fails.

## Test page

Press the [test button](Test-Button), or **Print Test Page** on the printer's page. The page has sample text, the colors (or a gray scale on a black ribbon), the halftones, a ruler and four one-inch squares.

What to check:

- **Squares.** One inch each, measured with a ruler.
- **Solid black.** No white line. A white line means a pin of the print head is out.
- **Gray block.** Even, with no bands. Bands mean uneven paper feed.

## ImageWriters with a LocalTalk card

An ImageWriter II or LQ with Apple's LocalTalk card can connect with LocalTalk cabling instead of a crossover cable. It prints over AirPrint like any other ImageWriter.

1. Switch the printer off.
2. Connect LocalTalk cabling from the card to AirWriter's port 1 or port 2.
3. Switch the printer on, load paper and press **SELECT**.

The printer shows up in **Printers** under the name on its card, and on AirPrint, ready to print. If it doesn't, check switch SW2-4 inside the printer: closed for the card, open for the serial port.

After a ribbon change, press **SELECT** and wait a few seconds before printing in color.

Vintage Macs can print to it too, with Apple's AppleTalk ImageWriter driver. See [Vintage Macs (LocalTalk)](Vintage-Macs-(LocalTalk)).

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
