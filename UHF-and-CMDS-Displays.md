# UHF and CMDS Displays

**What you'll do:** wire and configure physical 7-segment and dot-matrix display hardware so the UHF radio readout and CMDS counters show live data from the sim.

> [!NOTE]
> Physical display output requires **firmware v2.2.0 or newer**. Check your board's firmware version on the Firmware page before wiring.

---

## How it works

The UHF and CMDS panels each have a display driven over SPI:

| Panel | Display chip | Type | What it shows |
|---|---|---|---|
| UHF | MAX7219 | 7-segment | Channel number, frequency |
| CMDS | HCMS-2973 | Dot-matrix | Chaff/flare/other/jammer counts |

The sim exports display content as text strings. The manager receives these strings from DCS (or BMS shared memory) and forwards them to the board as display data. The board's firmware drives the SPI chip, which lights the correct segments or pixels. No configuration of individual digits is needed — the panel catalog defines the display layout, and data flows automatically.

---

## Setting up in the board wizard

Both panels are configured the same way:

**Step 2 — Panels:** Check the **UHF** or **CMDS** panel (or both if both are on this board). A slot dropdown appears — select which SPI channel the display hardware is wired to.

**Step 3 — Pin Assignments:** The panel's input controls (knobs, buttons, switches on the UHF or CMDS panel) appear here as normal. Assign their GPIO pins just like any other control. The display itself does not appear in Step 3 — it's handled by the SPI channel selected in Step 2.

---

## Wiring — UHF (MAX7219, 7-segment)

The UHF display uses **LSHD-7803** or equivalent common-cathode 7-segment LED digits driven by a MAX7219.

**Power:** The MAX7219 and display digits must be powered at **5V**. The LED forward voltage on these digits is ~4.2V, which requires a 5V supply. Do not run this circuit at 3.3V — the digits won't light at full brightness or may not light at all.

**Level shifting:** The Sidewinder board's SPI bus is 3.3V. You must level-shift the SPI signals (DIN, CLK, CS) from 3.3V to 5V before they reach the MAX7219. Use a **74AHCT125** quad buffer — connect the 3.3V SPI lines to the inputs and take the 5V-level outputs to the MAX7219.

**SPI connections (5V side):**

```
Board SPI CLK  → 74AHCT125 → MAX7219 CLK
Board SPI MOSI → 74AHCT125 → MAX7219 DIN
Board SPI CS   → 74AHCT125 → MAX7219 CS (active low)
5V supply      →              MAX7219 VCC
GND            →              MAX7219 GND
```

**ISET resistor:** The MAX7219 uses an external resistor between ISET and V+ to set segment current. Use a value appropriate for your digit type — typically 10–47 kΩ. Lower values increase segment brightness. See the MAX7219 datasheet for the ISET table.

---

## Wiring — CMDS (HCMS-2973, dot-matrix)

The CMDS display uses an **HCMS-2973** 4-character dot-matrix display array.

The HCMS-2973 runs at **3.3V** and is directly compatible with the Sidewinder's SPI bus — no level shifter is needed.

**SPI connections:**

```
Board SPI CLK  → HCMS-2973 CLK
Board SPI MOSI → HCMS-2973 DIN
Board SPI CS   → HCMS-2973 CS (active low)
3.3V supply    → HCMS-2973 VCC / VLED
GND            → HCMS-2973 GND
```

The HCMS-2973 supports daisy-chaining (DOUT → DIN of the next chip) for longer character displays. The catalog defines the length and offset of each display segment — you only need to wire them in order.

---

## Multiple displays on one SPI channel

If both UHF and CMDS panels are assigned to the same SPI channel, they share the bus. The firmware uses **chip select** lines to address each device independently. Each panel gets its own CS line from the board header.

Check your Sidewinder's SPI channel header pinout in [[Board Pin Reference]] for the available CLK, MOSI, and CS pin locations.

---

## Check it worked

Load into the F-16C in DCS. The UHF display should show the active channel number and frequency. The CMDS display should show chaff/flare counts from the loadout. Both update in real time as the sim state changes.

For BMS, the same displays update from shared memory — UHF channel/freq and CMDS counts are read from BMSLink without any extra configuration.

---

## If something's wrong

| Problem | Fix |
|---|---|
| UHF display shows nothing | Confirm 5V supply is connected. Check the 74AHCT125 level shifter — the SPI signals must be at 5V logic to reach the MAX7219. |
| UHF display shows garbled segments | Confirm the ISET resistor is the correct value and that CS is wiring correctly (active low). |
| CMDS display shows nothing | Verify the SPI channel in Step 2 matches the physical wiring. Check that CS is connected and the 3.3V supply is present. |
| Display doesn't update from sim | Confirm the DCS integration is installed and the sim is running. For BMS, confirm BMSLink is active (sim selector set to BMS). |
| Firmware page shows version older than 2.2.0 | Update board firmware before testing displays. See [[Update Board Firmware]]. |

---

**See also:** [[Indicator and Caution Lights]], [[Assign Controls to Pins]], [[Update Board Firmware]], [[Board Pin Reference]]
