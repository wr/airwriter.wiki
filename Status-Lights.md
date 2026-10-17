# Status Lights

The front of the AirWriter is a grid of dots. Behind them are small lights that show what the AirWriter is doing, so you can tell from across the room without opening anything.

Almost every pattern spreads out from the gold dot marked **test**, near the middle of the panel.

The lights are kept dim on purpose. In bright daylight they can be hard to see.

## The patterns

| | What you see | What it means | What to do |
|---|---|---|---|
| <img src="images/lights/spin.gif" width="120" alt="Rainbow spin"> | **Rainbow spin.** Colors whirl around the test dot, then collapse into it. | Starting up. It keeps spinning until AirWriter is on your Wi-Fi and has checked the printer, usually a few seconds and never more than 30, then goes straight to what's true: Ready, Printer offline, or setup. | Nothing. |
| <img src="images/lights/setup.gif" width="120" alt="Blue double blink"> | **Blue double blink.** A dim blue glow, and every couple of seconds all the dots flash twice, like a gadget waiting to pair. | **Setup.** AirWriter has no Wi-Fi to join, or it couldn't join the one it has. It is running its own setup network. | Join the `AirWriter-xxxx` network from your phone. See [Setup](Setup). |
| <img src="images/lights/setup-phone.gif" width="120" alt="Steady blue shimmer"> | **Steady blue shimmer.** Same blue, no blinking. | **Setup, phone connected.** Something has joined the setup network. | Finish setup on the page that opened. |
| <img src="images/lights/joining.gif" width="120" alt="Blue rings"> | **Blue rings** pulsing outward from the test dot. | **Joining Wi-Fi.** At power-up, or after the Wi-Fi dropped. | Wait. It keeps trying and reconnects by itself. If it was just powered on and can't join, it goes to the blue double blink after about a minute. |
| <img src="images/lights/wifi-connected.gif" width="120" alt="Green ripple into white"> | **Green ripple** that then fades into white. About 3 seconds. | **Wi-Fi connected.** Shown when AirWriter gets back onto your Wi-Fi after losing it, and the first time it joins after you set it up. A normal start-up skips it. | Nothing. |
| <img src="images/lights/ready.gif" width="120" alt="Soft white breathing"> | **Soft white breathing.** Each dot a little warm or cool, rising and falling slowly. | **Ready.** On Wi-Fi, and the printer is on and selected. | Print! |
| <img src="images/lights/offline.gif" width="120" alt="Dim orange embers"> | **Dim orange embers.** Warm, slow, glowing and fading. | **Printer offline.** AirWriter can't talk to the printer. It is off, unplugged, deselected, or out of paper. | Check the printer: power, cable, paper, and press **SELECT**. See [Troubleshooting](Troubleshooting). |
| <img src="images/lights/printing.gif" width="120" alt="Print head"> | **Print head.** A bright white dot sweeps along a row, leaving warm orange behind it. The next row goes the other way. | **Printing.** A page is on its way to the printer. | Wait. The ImageWriter is slow. |
| <img src="images/lights/printing-localtalk.gif" width="120" alt="Print head in stripes"> | **Print head in stripes.** The same head, but the ink is stripes from the old Apple logo: green, yellow, orange and blue, top to bottom. Its red and purple are left out, because red means an error on this panel and purple shows up as the update's pink. | **Printing from a Mac over LocalTalk.** | Wait. |
| <img src="images/lights/attention.gif" width="120" alt="Amber double ripple"> | **Amber double ripple.** Two wide amber rings leave the test dot every two seconds. It's brighter than the other patterns. | **Needs attention.** A job is waiting on the printer: out of paper, a jam, or SELECT is off. | Fix the printer and press **SELECT**. The job carries on by itself. If it waits ten minutes, it fails. |
| <img src="images/lights/failed.gif" width="120" alt="Red flashes, then a red pulse"> | **Red flashes**, three quick ones, then a slow red pulse. | **Job failed.** The page did not finish. | Check the printer, then print again. The red clears after a minute, or when the next job starts. |
| <img src="images/lights/cable-pass.gif" width="120" alt="Green sweep and glow along the bottom"> | **Green sweep** along the bottom, between the printer and LocalTalk ports and back, then a green glow there. About 2 seconds. | **Cable test: it's a crossover.** The cable works with the ImageWriter II. | Plug it back into the printer. See [Test Button](Test-Button#test-a-cable). |
| <img src="images/lights/cable-fail.gif" width="120" alt="Red sweep and blinks along the bottom"> | **Red sweep** along the bottom, between the two ports and back, then two red blinks there. | **Cable test: no good.** Straight through, broken, or not plugged into both ports. Also what you see if you tap test with the printer off. | See [Test Button](Test-Button#test-a-cable). |
| <img src="images/lights/cable-no-chip.gif" width="120" alt="Two red blinks at the bottom middle"> | **Two red blinks at the bottom middle**, by the LocalTalk port, with no sweep. About a second. | **Cable test: no cable tested.** The test needs the LocalTalk chip, and it's missing or doesn't have TashTalk on it. | The settings page says which. See [Test Button](Test-Button#without-the-localtalk-chip). |
| <img src="images/lights/asleep.gif" width="120" alt="One dot breathing, a different dot each time"> | **One dot breathing** slowly, a different dot each breath. | **Asleep.** Nothing has happened for five minutes. | Nothing. It wakes the moment you print. |

## Things it's doing

These are short. They play over whatever the panel was showing, then it goes back to that. The printer and LocalTalk sockets are along the bottom edge, so anything about a cable starts from its socket: the printer's at the bottom left, LocalTalk's at the bottom middle.

| | What you see | What it means |
|---|---|---|
| <img src="images/lights/printer-gone.gif" width="120" alt="White draining to the bottom left"> | **The white drains away** toward the bottom left, then the embers come up. | The printer was switched off, unplugged or deselected. |
| <img src="images/lights/printer-back.gif" width="120" alt="Green wave from the bottom left"> | **A green wave** rolls out from the bottom left. | The printer is back: switched on, plugged in, or SELECT pressed. During a paused job, it carries on. |
| <img src="images/lights/page-out.gif" width="120" alt="Page sliding up"> | **The page slides up** off the top of the panel. | A job finished. |
| <img src="images/lights/cancelled.gif" width="120" alt="Print head stopping"> | **The print head stops** where it is and fades out. | A job was cancelled, from your phone or by tapping test again. |
| <img src="images/lights/join-failed.gif" width="120" alt="Two red pulses, then the blue double blink"> | **Two red pulses**, then the blue double blink. | AirWriter couldn't join your Wi-Fi when it started, so it's gone into setup. |
| <img src="images/lights/update-installing.gif" width="120" alt="Pink filling up"> | **Pink filling up** from the bottom, with a lavender shimmer running up through it. Then a quick pink pulse. | A firmware update is installing, then being checked. |
| <img src="images/lights/update-installed.gif" width="120" alt="Green rising through the pink"> | **Green rising through the pink**, then dark. | The update is installed. AirWriter restarts with the rainbow spin. |
| <img src="images/lights/localtalk-on.gif" width="120" alt="Rainbow stripes rising"> | **Rainbow stripes rising** from the bottom middle. | LocalTalk is on (DIP switches 1–2 set to LocalTalk). |
| <img src="images/lights/mac-found.gif" width="120" alt="Rainbow arc"> | **A rainbow arc** from the bottom middle. | A Mac found AirWriter, usually because the Chooser is open. While the Chooser stays open you'll see it every few seconds. |
| <img src="images/lights/tashtalk-ok.gif" width="120" alt="White bar over rainbow stripes, then green"> | **A white bar sweeping** across rainbow stripes, then a green ripple. | TashTalk was flashed onto the LocalTalk chip and it worked. See [LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk)). |
| <img src="images/lights/tashtalk-failed.gif" width="120" alt="White bar over rainbow stripes, then red flashes"> | **The same white bar** over the stripes, then red flashes and a red pulse. | Flashing TashTalk didn't work. The settings page says why. See [LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk)). |
| <img src="images/lights/busy.gif" width="120" alt="Two orange rings"> | **Two orange rings** around the test dot. | You tapped test while a job was printing. Nothing happens. |
| <img src="images/lights/saved.gif" width="120" alt="White ring closing"> | **A white ring closing** into the test dot. | Settings saved from the web page. |

## A few details

**Offline and Needs attention.** These are not the same. *Printer offline* is for a quiet AirWriter with no job. *Needs attention* is for when a job is waiting on the printer. If you tap Print while the printer is off, you'll see amber within a few seconds. AirWriter can't tell "off", "unplugged", "deselected" and "out of paper" apart, so it uses what you were doing to guess.

**Job failed.** This means the page didn't make it out. Common causes: your phone lost Wi-Fi while sending, the page couldn't be read, or the printer stayed stuck for ten minutes.

**Only two patterns sleep.** Ready and Printer offline fade after five minutes of quiet. Setup, Joining, Printing, Needs attention and Job failed stay lit for as long as they apply.

## Factory reset

| | What you see | What it means |
|---|---|---|
| <img src="images/lights/reset-cancel.gif" width="120" alt="Orange sweep turning red, then winding back"> | **Orange sweep turning red**, clockwise from the top. | You're holding the test dot. Let go to cancel, and the sweep winds back. |
| <img src="images/lights/reset.gif" width="120" alt="Sweep fills, white and red flash, red drains, two white blinks, then setup"> | **White and red flash, red draining into the test dot, two white blinks.** | Settings are being erased. AirWriter then restarts into setup mode. See [Test Button](Test-Button#factory-reset). |

## Sleep

After five minutes with nothing going on, the Ready and Printer offline patterns fade away over ten seconds. One dot stays, breathing in and out like the sleep light on an old Mac laptop, about twelve times a minute. Each breath comes up somewhere new on the panel.

<img src="images/lights/falling-asleep.gif" width="160" alt="Ready fading to one breathing dot">

The panel wakes up right away when:

- a print job arrives (you tap Print),
- you press the [Test Button](Test-Button),
- you change a [DIP switch](DIP-Switches), or
- the state changes (for example, the printer is switched off).

## Gamer mode

Slide **DIP switch 7** to ON. The white Ready breathing becomes a slow rainbow drift, and so does the sleeping dot. Everything else looks the same. It's just for fun.

<img src="images/lights/gamer.gif" width="160" alt="Slow rainbow drift">

Turn DIP 7 off to go back to white. It takes effect right away.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
