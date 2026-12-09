A printer that isn't on [Supported Printers](Supported-Printers) can still work with AirWriter, in one of two ways:

| The printer | What to do |
|---|---|
| **Prints PostScript over AppleTalk** | Connect it. It shows up in **Printers** by itself. See [AppleTalk printers](#appletalk-printers). |
| **Has a serial port and an ImageWriter mode** | Add it with **Other Printer…**. See [Serial printers](#serial-printers). |

A printer with only a parallel, USB or SCSI port doesn't connect to AirWriter.

## AppleTalk printers

If Macs printed to it over AppleTalk with Apple's LaserWriter driver, it works with AirWriter.

1. In the printer's own settings, turn on AppleTalk (some call it EtherTalk) and PostScript.
2. Connect it. With a LocalTalk port, run LocalTalk cabling to AirWriter's port 1 or port 2. With Ethernet, put it on the same network as AirWriter.
3. Switch it on and let it warm up.

It shows up in **Printers** and on AirPrint. If it doesn't, press **Look for Printers**.

Pages print in black and white at 300 dpi. A color printer prints in shades of gray.

AirWriter LC has no LocalTalk. Use the printer's Ethernet port, or a LocalTalk-to-Ethernet bridge such as an AsantéTalk.

## Serial printers

### What it needs

Look in the printer's manual for an ImageWriter mode, sometimes called ImageWriter emulation. Then set the printer's switches or menu to:

| Setting | Set to |
|---|---|
| **Mode** | ImageWriter |
| **Speed** | 9600 baud |
| **Data** | 8 data bits, no parity, 1 stop bit |
| **Handshake** | Hardware (DTR), not XON/XOFF |
| **Automatic line feed** | Off |

Epson, IBM and HP modes don't work. Neither does a C. Itoh 8510 or ProWriter: the ImageWriter is based on it, but its graphics commands are different.

### Cable

Use the cable the printer's manual lists for a Macintosh Plus or later. AirWriter's ports are wired like that Mac's. If the printer has a round 8-pin port like an ImageWriter II's, that's a [crossover cable](Troubleshooting#crossover-cable).

### Add it

1. Switch the printer off and connect it to port 1 or port 2.
2. Load paper, switch the printer on and put it online.
3. Look in **Printers** on the [settings page](Settings-and-Updates). If it's there as an **ImageWriter II**, it's ready, and you can skip to step 5.
4. Press **Add a Printer…**, choose **Other Printer…**, type a name and press **Add**.
5. Open the printer and press **Print Test Page**.

Stay near the printer for the first page. If it prints rows of letters and symbols, switch it off.

A printer added this way prints in black. You can add one, and not together with an original ImageWriter.

### If the test page looks wrong

| What you see | What to do |
|---|---|
| **Offline** in **Printers** | Put the printer online. Then check the cable, and that the handshake is set to hardware. |
| Rows of letters and symbols | Turn on ImageWriter mode. |
| A few random characters, or nothing | Set the speed to 9600 baud. |
| White gaps between strips of the picture | Turn off automatic line feed. |
| Parts of the page missing | Set the handshake to hardware. |
| A page that's too wide, or cut off at the right | The printer's ImageWriter mode has no 144 dpi graphics, so it doesn't work with AirWriter. |

## Tell us how it went

[Report][report] the printer's make and model, and whether it printed. It helps the next person, and it can get the printer onto the list.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

[report]: https://github.com/wr/airwriter/issues/new?title=Printer%20report%3A%20&body=Printer%3A%0AConnection%20%28port%201%2C%20port%202%20or%20Ethernet%29%3A%0APrinted%20from%20%28phone%2C%20computer%20or%20vintage%20Mac%29%3A%0ADid%20it%20print%3F%0A
