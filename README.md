# QMX Virtual U3S Builder

A browser editor for the **Virtual U3S** beacon feature in **QRP Labs QMX** firmware 1_04_008 and later. You set up the main configuration, the 16-slot transmit schedule and the 12 messages on one screen, check them for errors, and write only the changed values back to the radio over CAT.

Using the radio's own menus, this is a long job with a few buttons. This tool lays everything out in tables and checks it before anything is sent.

**▶ Launch it:** https://sparks72.github.io/QMX-Virtual-U3S-Builder/

Or download `index.html` and open it in Chrome or Edge. It is a single file with nothing to install.

---

## Requirements

- A QRP Labs **QMX** with firmware **1_04_008 or later** (the first version with Virtual U3S), connected by USB
- **Chrome or Edge on a desktop computer**. The tool uses Web Serial, which Firefox and Safari do not support.
- Close WSJT-X or any other program that is using the QMX's serial port

## How to use it

1. Click **Connect**. The tool opens the port at 115200 8N1 and checks for CAT mode. If the radio is in terminal mode, it takes it out automatically.
2. Click **⭯ Read from radio**. It finds the *Virtual U3S* and *Messages* menus by name, reads the radio's **Band config.** table, then loads every setting.
3. Edit the settings on the three tabs:
   - **Main Config**: Enable, PA voltage, callsign, locator, Extended WSPR, FSK shift, Frame, Start, Cal. time
   - **Schedule**: 16 TX slots, each with enable, frequency, mode, power/speed and message number. *Quick…* fills in standard WSPR and Opera frequencies, and the RX dial frequency.
   - **Messages**: 12 free-text messages, with buttons that insert the tags `#CS #M4 #M6 #LT #LN #AT #GV`
4. Check the **Validation** box at the top, then click **⬆ Write to radio**. Only the values you changed are sent, and each one is read back to confirm it was stored.

**Save JSON** and **Load JSON** let you keep several beacon setups and swap between them.

## Validation

The tool runs the same checks the firmware does (manual §3.3) and shows any problems before you write. For example:

- U3S is enabled but no slots are enabled
- A frequency is zero, or isn't inside any band in your radio's **Band config.** table (the radio would show *U3S error: Frequency*)
- A slot uses a band whose Transmit setting is DISABLED
- WSPR power is not one of 0, 3, 7 … 60 dBm, or a speed is zero
- The callsign doesn't fit the WSPR, Opera or CW‑ID rules (with Extended WSPR prefix and suffix support)
- The locator is missing or not in AA00AA form, for WSPR and PI4
- The Frame doesn't suit the mode (WSPR needs a multiple of 2, WSPR15 a multiple of 15, JT9_n a multiple of n)
- A slot points to an empty message

## Supported modes

WSPR, WSPR15, CW, CW‑ID, FSK, FSKCW, QRSS, DFCW, Slow Hell, Hell, DX Hell, Opera (05, 1, 2, 4, 8, 32, 65, 2H), PI4, JT9 (1, 2, 5, 10, 30), ISCAT A/B, JT65 A/B/C, RTTY and RX.

## Notes

- **Set time is read-only.** It shows the radio's live clock, and the radio ignores CAT writes to it (tested on real hardware). Set the time on the radio's own display, or connect a GPS.
- If the menus can't be found by name on your firmware, you can enter the paths by hand under **Advanced: menu paths**.
- The **Log** tab shows every CAT command and reply, and has a box for sending commands by hand.
- Dark and light themes, and a text size setting from 100% to 200%.

## Author

Paul Harrison, G4ADF / DJ0CU

Use at your own risk. Only transmit on frequencies you are licensed to use.

---

## ☕ Support

If this tool has been useful to you, you're welcome to buy me a coffee: **[paypal.me/PaulHarrison810](https://paypal.me/PaulHarrison810)**

More of my free browser tools: **[sparks72.github.io](https://sparks72.github.io/)**
