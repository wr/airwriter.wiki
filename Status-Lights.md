# Status Lights

The front of the AirWriter is a grid of dots. Behind them are small lights that show what the AirWriter is doing, so you can tell from across the room without opening anything.

Almost every pattern spreads out from the gold dot marked **test**, near the middle of the panel.

The lights are kept dim on purpose. In bright daylight they can be hard to see.

## The patterns

| What you see | What it means | What to do |
|---|---|---|
| **Rainbow spin.** Colors whirl around the test dot, then collapse into it. About 3 seconds. | Starting up. Happens every time power is applied. | Nothing. |
| **Blue sweep.** A blue arm turns around the test dot, once every couple of seconds. | **Setup.** AirWriter has no Wi-Fi to join, or it couldn't join the one it has. It is running its own setup network. | Join the `AirWriter-xxxx` network from your phone. See [Setup](Setup). |
| **Steady blue shimmer.** Same blues, no sweep. | **Setup, phone connected.** Something has joined the setup network. | Finish setup on the page that opened. |
| **Blue rings** pulsing outward from the test dot. | **Joining Wi-Fi.** At power-up, or after the Wi-Fi dropped. | Wait. It keeps trying and reconnects by itself. If it was just powered on and can't join, it goes to the blue sweep after about a minute. |
| **Green ripple** that then fades into white. About 3 seconds. | **Wi-Fi connected.** Shown each time AirWriter gets onto your Wi-Fi. | Nothing. |
| **Soft white breathing.** Each dot a little warm or cool, rising and falling slowly. | **Ready.** On Wi-Fi, and the printer is on and selected. | Print! |
| **Dim orange embers.** Warm, slow, glowing and fading. | **Printer offline.** AirWriter can't talk to the printer. It is off, unplugged, deselected, or out of paper. | Check the printer: power, cable, paper, and press **SELECT**. See [Troubleshooting](Troubleshooting). |
| **Print head.** A bright white dot sweeps along a row, leaving warm orange behind it. The next row goes the other way. | **Printing.** A page is on its way to the printer. | Wait. The ImageWriter is slow. |
| **Amber double ripple.** Two wide amber rings leave the test dot every two seconds. It's brighter than the other patterns. | **Needs attention.** A job is waiting on the printer: out of paper, a jam, or SELECT is off. | Fix the printer and press **SELECT**. The job carries on by itself. If it waits ten minutes, it fails. |
| **Red flashes**, three quick ones, then a slow red pulse. | **Job failed.** The page did not finish. | Check the printer, then print again. The red clears after a minute, or when the next job starts. |
| **Green sweep**, left to right and back, then a green ring out of the test dot. About 2 seconds. | **Cable test: it's a crossover.** The cable works with the ImageWriter II. | Plug it back into the printer. See [Test Button](Test-Button#test-a-cable). |
| **Red sweep**, left to right and back, then two red blinks around the test dot. | **Cable test: no good.** Straight through, broken, or not plugged into both ports. Also what you see if you tap test with the printer off. | See [Test Button](Test-Button#test-a-cable). |
| **One dim dot** breathing slowly, just to the right of the test dot. | **Asleep.** Nothing has happened for five minutes. | Nothing. It wakes the moment you print. |

## A few details

**Offline and Needs attention.** These are not the same. *Printer offline* is for a quiet AirWriter with no job. *Needs attention* is for when a job is waiting on the printer. If you tap Print while the printer is off, you'll see amber within a few seconds. AirWriter can't tell "off", "unplugged", "deselected" and "out of paper" apart, so it uses what you were doing to guess.

**Job failed.** This means the page didn't make it out. Common causes: your phone lost Wi-Fi while sending, the page couldn't be read, or the printer stayed stuck for ten minutes.

**Only two patterns sleep.** Ready and Printer offline fade after five minutes of quiet. Setup, Joining, Printing, Needs attention and Job failed stay lit for as long as they apply.

## Factory reset

- **Orange sweep turning red**, clockwise from the top: you're holding the test dot. Let go to cancel.
- **White and red flash, red draining into the test dot, two white blinks:** settings are being
  erased. AirWriter then restarts into setup mode. See [Test Button](Test-Button#factory-reset).

## Sleep

After five minutes with nothing going on, the Ready and Printer offline patterns fade away over ten seconds. One dim dot stays, breathing slowly. About every half minute, another dot twinkles once.

The panel wakes up right away when:

- a print job arrives (you tap Print),
- you press the [Test Button](Test-Button),
- you change a [DIP switch](DIP-Switches), or
- the state changes (for example, the printer is switched off).

## Gamer mode

Slide **DIP switch 7** to ON. The white Ready breathing becomes a slow rainbow drift, and so does the sleeping dot. Everything else looks the same. It's just for fun.

Turn DIP 7 off to go back to white. It takes effect right away.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
