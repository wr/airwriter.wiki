The dots on top of AirWriter light up to show its state. Most patterns spread out from the test button in the middle. The lights are dim on purpose, so they can be hard to see in bright daylight.

## States

| | Pattern | Meaning | Action |
|---|---|---|---|
| <img src="images/lights/boot-wave.gif" width="120" alt="Rainbow wave"> | **Rainbow wave** sweeping from the top-left corner to the bottom-right | Starting up, for a few seconds | None |
| <img src="images/lights/setup.gif" width="120" alt="Blue double blink"> | **Blue double blink**: a dim blue glow, with every dot flashing twice every couple of seconds | Setup | Join the `AirWriter-xxxx` network on your phone. See [Setup](Setup). |
| <img src="images/lights/setup-phone.gif" width="120" alt="Steady blue shimmer"> | **Steady blue shimmer** | Setup, with a phone connected | Finish setup on your phone |
| <img src="images/lights/joining.gif" width="120" alt="Blue rings"> | **Blue rings** pulsing out from the test button | Joining Wi-Fi | Wait. After about a minute without Wi-Fi at startup, setup starts again. |
| <img src="images/lights/wifi-connected.gif" width="120" alt="Green ripple into white"> | **Green ripple** fading into white | Connected to Wi-Fi, after setup or a dropout | None |
| <img src="images/lights/ready.gif" width="120" alt="Soft white breathing"> | **Soft white breathing** | Ready | Print! |
| <img src="images/lights/offline.gif" width="120" alt="Dim orange embers"> | **Dim orange embers** | Offline: off, unplugged, deselected or out of paper | Check the printer. See [Troubleshooting](Troubleshooting#offline). |
| <img src="images/lights/printing.gif" width="120" alt="Print head"> | **Print head**: a white dot sweeping row by row, trailing orange | Printing | Wait |
| <img src="images/lights/printing-localtalk.gif" width="120" alt="Print head in stripes"> | **Print head in stripes**, in the old Apple logo's green, yellow, orange and blue | Printing from a vintage Mac | Wait |
| <img src="images/lights/attention.gif" width="120" alt="Amber double ripple"> | **Amber double ripple**, brighter than the rest | Needs attention: a page is waiting on the printer | Fix the printer, and the page carries on. See [Needs attention](Troubleshooting#needs-attention). |
| <img src="images/lights/failed.gif" width="120" alt="Red flashes, then a red pulse"> | **Three red flashes**, then a slow red pulse | The last job failed | Check the printer and print again |
| <img src="images/lights/cable-pass.gif" width="120" alt="Green sweep and glow along the top"> | **Green sweep** along the top, then a glow | Cable test: crossover | Plug the cable back into the printer |
| <img src="images/lights/cable-fail.gif" width="120" alt="Red sweep and blinks along the top"> | **Red sweep** along the top, then two blinks | Cable test: not a crossover | See [Test a cable](Test-Button#test-a-cable) |
| <img src="images/lights/cable-no-chip.gif" width="120" alt="Two red blinks at the top middle"> | **Two red blinks** by the AppleTalk port | Cable test: no LocalTalk chip, or no TashTalk on it | See [Without the LocalTalk chip](Test-Button#without-the-localtalk-chip) |
| <img src="images/lights/asleep.gif" width="120" alt="A few dots breathing, each in a new spot"> | **A few dots breathing**, each in a new spot, like fireflies | Asleep after five quiet minutes | None. Printing wakes it. |

## Events

Short patterns that play over the current state.

| | Pattern | Meaning |
|---|---|---|
| <img src="images/lights/printer-gone.gif" width="120" alt="White draining to the top right"> | **White drains away** to the top right | Printer switched off, unplugged or deselected |
| <img src="images/lights/printer-back.gif" width="120" alt="Green wave from the top right"> | **Green wave** from the top right | Printer back on. A paused page carries on. |
| <img src="images/lights/page-out.gif" width="120" alt="Page sliding up"> | **Page slides up** off the top | Job finished |
| <img src="images/lights/cancelled.gif" width="120" alt="Print head stopping"> | **Print head stops** and fades | Job canceled |
| <img src="images/lights/join-failed.gif" width="120" alt="Two red pulses, then the blue double blink"> | **Two red pulses**, then the blue double blink | Couldn't join Wi-Fi at startup, back to setup |
| <img src="images/lights/update-installing.gif" width="120" alt="Pink filling up"> | **Pink fills up** from the bottom | Installing a firmware update |
| <img src="images/lights/update-installed.gif" width="120" alt="Green rising through the pink"> | **Green rises** through the pink | Update installed, restarting |
| <img src="images/lights/localtalk-on.gif" width="120" alt="Rainbow stripes coming down"> | **Rainbow stripes** coming down from the top middle | AppleTalk port on |
| <img src="images/lights/mac-found.gif" width="120" alt="Rainbow arc"> | **Rainbow arc** from the top middle | A vintage Mac's Chooser is open |
| <img src="images/lights/tashtalk-ok.gif" width="120" alt="White bar over rainbow stripes, then green"> | **White bar** over rainbow stripes, then green | TashTalk flashed. See [LocalTalk Chip (TashTalk)](LocalTalk-Chip-(TashTalk)). |
| <img src="images/lights/tashtalk-failed.gif" width="120" alt="White bar over rainbow stripes, then red flashes"> | **White bar** over rainbow stripes, then red | TashTalk flash failed |
| <img src="images/lights/busy.gif" width="120" alt="Two orange rings"> | **Two orange rings** around the test button | Test button pressed while busy, such as during an update |
| <img src="images/lights/saved.gif" width="120" alt="White ring closing"> | **White ring** closing into the test button | Settings saved |

## Several printers

The panel shows one state for all your printers. It stays white while any shared printer is ready, and turns orange only when no shared printer is ready. While the ImageWriter prints, the panel follows the ImageWriter.

## Factory reset

| | Pattern | Meaning |
|---|---|---|
| <img src="images/lights/reset-cancel.gif" width="120" alt="Orange sweep turning red, then winding back"> | **Orange sweep** turning red | Test dot held. Let go to cancel. |
| <img src="images/lights/reset.gif" width="120" alt="Sweep fills, white and red flash, red drains, two white blinks, then setup"> | **White and red flash**, then two white blinks | Settings erased, restarting into setup. See [Factory reset](Test-Button#factory-reset). |

## Sleep

After five quiet minutes, Ready and Offline fade to a few dots breathing slowly, each in a new spot, like fireflies. The panel wakes when you print, press the test button, or the printer changes state.

<img src="images/lights/falling-asleep.gif" width="160" alt="Ready fading to a few breathing dots">

## Rainbow status lights

Turn on **Rainbow status lights** under **About** in the settings for a slow rainbow drift in place of white. Just for fun.

<img src="images/lights/gamer.gif" width="160" alt="Slow rainbow drift">

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
