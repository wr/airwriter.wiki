# Setup

Setup takes about five minutes. You plug in the cable, give AirWriter your Wi-Fi password from your phone, and add the printer.

## 1. Cable and power

1. Switch the printer **off**.
2. Plug one end of the Apple crossover cable into the port marked **SERIAL** on the AirWriter. Plug the other end into the serial port on the back of the ImageWriter II.
3. Plug a USB-C cable into the AirWriter's **USB-C** port, and the other end into a 5 V charger.
4. Switch the printer on. Load paper and press **SELECT** so the SELECT light is on.

Use the Apple crossover cable, not a straight-through one. If you are not sure which you have, see [Troubleshooting](Troubleshooting).

When power arrives, the panel on the front plays a short rainbow spin. It lasts about three seconds. A tiny flicker at the very first instant is normal.

A brand new AirWriter then has no Wi-Fi to join, so it starts its own setup network. You will see a **blue double blink**: a dim blue glow, and every couple of seconds all the dots flash twice.

<img src="images/lights/spin.gif" width="120" alt="Rainbow spin"> <img src="images/lights/setup.gif" width="120" alt="Blue double blink">

## 2. Join your Wi-Fi

You do this once, from your phone or laptop.

1. Open your phone's Wi-Fi settings.
2. Join the network called **AirWriter-xxxx**. The last four characters are digits and the letters a to f, and they are different on every AirWriter. For example, `AirWriter-a1b2`. This network has **no password**.
3. The setup page should open by itself. If it doesn't, open your browser and go to `http://192.168.4.1/`. Type the `http://` part.
4. Your phone may say the network has "no internet". That's expected. Stay connected.
5. The page lists the Wi-Fi networks nearby. If the list is empty, press **scan**.
6. Tap your network, type its password, and press **join**.
   - For a hidden network, tap **Other...** and type the network name and password.
7. AirWriter restarts and joins your network. It takes about half a minute. The setup network disappears, and your phone will go back to your usual Wi-Fi.

While this happens, the panel shows:

1. The rainbow spin.
2. **Blue rings** spreading outward: it is joining your Wi-Fi.
3. A **green ripple**: it is on your Wi-Fi.
4. Slow, soft **white breathing**: it is ready.

<img src="images/lights/wifi-connected.gif" width="120" alt="Blue rings, green ripple, white">

If the printer is switched off at this point, you skip the green and go straight to the dim orange embers. That means "printer offline". Switch the printer on and select it, and the panel turns white.

### Good to know

- **2.4 GHz only.** AirWriter can't join a 5 GHz-only network. If your router uses one name for both bands, that's fine.
- **Ordinary Wi-Fi only.** Networks that ask for a login page or a work or school username can't be used.
- **The setup network is open.** Anyone nearby could join it while you're doing setup, so do this at home. It goes away as soon as AirWriter joins your Wi-Fi.
- **If the password was wrong**, the blue rings run for about a minute. Then the blue double blink comes back and the setup network returns. Join it again and re-enter the password.
- **If the setup network doesn't show up** in your phone's list, wait for the blue double blink first. Then look again.

## 3. Add the printer

Your iPhone, iPad or Mac must be on the same Wi-Fi as the AirWriter. Guest networks that keep devices apart from each other will not work.

### iPhone and iPad

1. Open what you want to print (a photo, a web page, a PDF).
2. Tap the **Share** button, then **Print**.
3. Tap **Select Printer**, then pick **ImageWriter II**.
4. Tap **Print**.

There's nothing to install. If you don't see the printer, check [Troubleshooting](Troubleshooting).

### Mac

1. Open **System Settings** and go to **Printers & Scanners**.
2. Click **Add Printer, Scanner or Fax...** (in older macOS, the **+** button).
3. Pick **ImageWriter II** in the list. macOS should choose **AirPrint** by itself.
4. Click **Add**.

If the printer isn't in the list:

1. Open the AirWriter's settings page (see [Settings and Updates](Settings-and-Updates)) and click **copy printer address** at the bottom.
2. In the Add Printer window, click the **IP** tab (the globe icon).
3. Paste the address into the **Address** box. It looks like `ipp://imagewriter-xxxx.local:631/ipp/print`.
4. Click **Add**.

Choose **US Letter** as the paper size when you print. It's the only size AirWriter offers.

## 4. Print something

Try a small page first. The panel switches to the **print head** pattern while it prints. The ImageWriter is slow, so give it time.

No phone handy? Press the [Test Button](Test-Button) to print a test page.

---

*This documentation is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
