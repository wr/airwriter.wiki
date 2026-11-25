A StyleWriter connects to AirWriter's printer port and prints over AirPrint like any other printer. AirWriter prints to the StyleWriter, StyleWriter II, StyleWriter 1200, and the Color StyleWriter 1500, 2200, 2400 and 2500. See [Supported Printers](Supported-Printers#stylewriters) for each model's cartridges and drivers.

## Connect

1. Switch the printer off.
2. Connect a [crossover cable](Troubleshooting#crossover-cable) from AirWriter's printer port (marked **serial**) to the port on the back of the printer.
3. Plug AirWriter into a USB-C charger.
4. Load paper and a cartridge, then switch the printer on.

Within a few seconds the printer appears in **Printers** on the [settings page](Settings-and-Updates), under its model's name, and on AirPrint. A StyleWriter has no SELECT button, so there's nothing more to press.

If it doesn't appear, press **Look for Printers**. The original StyleWriter isn't recognized automatically: press **Add a Printer…** and choose **StyleWriter**.

## Fit R9 on a rev A board

AirWriter's rev A board has an empty place for a 0 Ω resistor, **R9**. The Color StyleWriter 2500 prints without it. For the other StyleWriters, fit it before you connect one. It lets AirWriter drive the printer's handshake line, as a Mac's printer port does. An ImageWriter ignores that line, so R9 can stay fitted.

1. Unplug AirWriter from power and from the printer.
2. Open the case. The four screws are under the rubber feet. Take them out and lift off the top.
3. Find R9, with the ports toward you: two small unmarked pads on the top of the board, about an inch (25 mm) up from the ports and about half an inch (12 mm) in from the left edge. They're straight above the printer port, to the left of the chip marked **U3**.
4. Bridge the two pads. Solder a 0 Ω resistor (size 0603) across them, or a small blob of solder if you don't have one.
5. Put the case back together.

<!-- Photo needed: the top of the board with R9 circled, ports toward you. -->

If your StyleWriter prints without R9, [let us know][report].

## Cartridges

The original StyleWriter, StyleWriter II and StyleWriter 1200 take a black cartridge. The Color StyleWriters take a black or a color one. [Supported Printers](Supported-Printers#stylewriters) lists each model's cartridges.

The printer's page under **Printers** shows the one that's in, next to **Cartridge**: **Black** or **Color**. It updates when you switch the printer on or print. Color pages print in color with a color cartridge, and in gray with a black one.

On a Mac, each ink in the cartridge appears under **Supply Levels** in the printer's **Options & Supplies**. The bars stay full while a cartridge is in, and don't show how much ink is left.

## Printing

Choose the StyleWriter in your print dialog. It prints on US Letter, A4 or US Legal at 360 dpi. Where the dialog has a quality setting, Draft, Normal or Best sets the quality.

Pale tints and thin lines show. With a color cartridge, bright colors print in their own inks, and black ink goes only into grays and dark colors.

Photos take a while on a StyleWriter: several minutes for a full page, and ten or more in color.

The Color StyleWriter 2500 switches its light off about 5 minutes after it prints. It still shows **Ready**, and the next print wakes it.

The printer's **Halftone** list has one more choice than other printers: **Apple**, the screen Apple's own driver used. See [Halftone](Printers#halftone).

A vintage Mac can print to it too, with Apple's own StyleWriter driver. See [Vintage Macs](Vintage-Macs-(LocalTalk)).

## Needs attention

Your phone and the settings page name the fault, in these words.

| Message | What to do |
|---|---|
| Needs attention: check paper | Load paper. The page carries on where it stopped. |
| Needs attention: clear the paper jam | Clear the jam. The page carries on. |
| Needs attention: check the ink cartridge | Fit the cartridge, or seat it again. The page carries on. |
| Needs attention: replace the ink cartridge | Fit a new cartridge. The page carries on. |
| Needs attention: close the cover | Close the cover. The page carries on. |
| Needs attention: the waste ink pad is full | The printer needs a new waste ink pad. Print the page again once it has one. |
| Needs attention: check the printer | Look at the printer's lights, then switch it off and on. Print the page again. |
| Offline | Check that the printer is on and the cable is pushed in at both ends. Then press **Look for Printers**. See [Offline](Troubleshooting#offline). |

After ten minutes of waiting, the job fails. A printer that's switched off in the middle of a page loses the page. Print it again.

## Clean the print head

Press **Clean** next to **Print Head** on the printer's page under **Printers**. One press cleans once, and the printer's status is **Cleaning** until it's done. Cleaning uses ink, so use it when a page has streaks or gaps. The original StyleWriter has no cleaning.

## Test page

Press the [test button](Test-Button), or **Print Test Page** on the printer's page. The page has a letterhead, AirWriter's details, sample text, the inks and the colors they mix (or a gray scale on a black cartridge), the halftones side by side, a ruler and four one-inch squares. If the squares measure an inch, the printer prints true to size.

Printed on a StyleWriter? [Report it][report], whether it worked or not.

## Credits

The StyleWriter support builds on [lpstyl](https://github.com/Godzil/lpstyl), Monroe Williams's account of how StyleWriters are driven, and on FeralFirmware's [TailTalk](https://github.com/FeralFirmware/TailTalk) and InkTalk. Thanks to Monroe Williams and FeralFirmware for the driver work.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

[report]: https://github.com/wr/airwriter/issues/new?title=Printer%20report%3A%20&body=Printer%3A%0AConnection%20%28printer%20port%2C%20LocalTalk%20or%20Ethernet%29%3A%0APrinted%20from%20%28phone%2C%20computer%20or%20vintage%20Mac%29%3A%0ADid%20it%20print%3F%0A
