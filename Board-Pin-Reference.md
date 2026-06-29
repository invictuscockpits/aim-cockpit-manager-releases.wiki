# Board Pin Reference

Quick reference for the physical connectors on Sidewinder and Phoenix panel boards. Use this when wiring panel hardware, planning your cable runs, or selecting components for LED driver and display circuits.

---

## Sidewinder

The Sidewinder has:
- **46 GPIO pins** — digital inputs/outputs for switches, encoders, and indicator LEDs
- **8 potentiometer channels** (P1–P8) — analog inputs for volume knobs, trim wheels, rotary sensors
- **2 I²C expansion channels** (I²C CH1, I²C CH2) — for connecting Phoenix boards or other I²C peripherals
- **2 SPI peripheral channels** (SPI CH1, SPI CH2) — for LED drivers and display ICs (TLC59281, MAX7219)
- **Backlight output** — single PWM-dimmed rail driving all six PJA3404 backlighting channels together

### GPIO pins

GPIO pins are assigned in the board wizard (Step 3). Each pin can be configured as:
- **Input** — switch, encoder leg, or push-button (internal pull-up enabled; wire to GND)
- **Output** — indicator LED anode (wire cathode to GND; current limited by the board)

Chip 3 pin GPB7 is reserved for the board's heartbeat LED — do not assign it.

### Potentiometer channels (P1–P8)

| Signal | Voltage |
|---|---|
| Supply (wiper high side) | **3.3V** — use the board's 3.3V pin, never 5V |
| Signal (wiper output) | 0–3.3V analog |
| Return (wiper low side) | GND |

> [!WARNING]
> Feeding 5V into a pot channel will damage the board. Always use 3.3V as the pot supply.

Hall-effect sensors (linear, ratiometric) wire the same way and calibrate identically.

### I²C expansion headers (I²C CH1, I²C CH2)

4-pin JST PH (2 mm pitch):

| Pin | Signal | Notes |
|---|---|---|
| 1 | 3.3V | Logic supply for the downstream board |
| 2 | SDA | |
| 3 | SCL | |
| 4 | GND | |

These channels connect Phoenix boards or the Sparrow relay accessory. Cable length limit: 1.5–2 m maximum from Sidewinder to the downstream device.

### SPI peripheral headers (SPI CH1, SPI CH2)

6-pin header:

| Pin | Signal | Notes |
|---|---|---|
| 1 | +5V | Peripheral supply — required for MAX7219 (UHF display) and TLC59281 (caution panel) |
| 2 | MOSI | Level-shifted to 5V by the on-board 74AHCT541 |
| 3 | SCK | Level-shifted to 5V |
| 4 | Latch | Channel-specific; level-shifted to 5V |
| 5 | CS | Channel-specific; level-shifted to 5V |
| 6 | GND | |

SPI channels are **write-only** (no MISO back to the board). Use them for shift-register chains, LED drivers, and 7-segment display controllers. Multiple devices on the same channel are daisy-chained on MOSI/SCK; each device uses the same Latch/CS.

> [!NOTE]
> The UHF MAX7219 display requires a 5V supply (LED Vf = 4.2V) and a 74AHCT125 level shifter on its SPI input lines. SPI CH1/CH2 already provide 5V power and level-shifted data lines — connect MAX7219 SPI inputs directly to these headers. See [[UHF and CMDS Displays]].

---

## Phoenix

The Phoenix has:
- **16 GPIO pins** — digital inputs/outputs
- **8 I²C expansion channels** (I²C CH1–CH8) — for connecting additional Phoenix boards or I²C peripherals

The Phoenix has no potentiometer channels and no SPI headers. For panels that need analog inputs or SPI-connected displays, use a Sidewinder instead.

### GPIO pins

Same electrical behavior as Sidewinder GPIO pins — pull-up enabled inputs or current-limited outputs. Assign in the board wizard (Step 3).

### I²C expansion headers (I²C CH1–CH8)

Same 4-pin JST PH pinout as Sidewinder I²C headers (3.3V / SDA / SCL / GND). Up to eight downstream devices can be connected across all eight channels. Each channel can host one downstream Phoenix, Sparrow, or other I²C device at a time.

---

## Connector types

All signal headers on both boards use **JST PH 2 mm pitch** connectors.

- **Board-side:** JST PH surface-mount housing
- **Wire-side:** JST PH wire crimp housing (TE equivalent: B2B-PH-K-S for 2-pin, BxB-PH-K-S for larger)

Backlight channels on the Sidewinder use a different connector: **Micro MATE-N-LOK** (TE 2-position, 3 mm pitch — board header TE 2-1445093-2, wire-side TE 1445022-2).

---

**See also:** [[Wiring Your Switches, Knobs, and Pots]], [[Indicator and Caution Lights]], [[UHF and CMDS Displays]], [[Glossary]]
