# Glossary

**AIM** — Avionics Integration Module. The name for the Invictus Cockpit Systems cockpit networking platform. Covers the boards, the manager software, and the protocol that connects them.

**AIM Ghost Joystick** — A virtual HID joystick device created by the AIM driver. Required for BMS input; not used by DCS or the panel boards themselves. Up to three are created for a full F-16C setup.

**Atlas** → see **Phoenix**

**Board** — A Sidewinder or Phoenix panel board. Connects to your cockpit network via PoE Ethernet and hosts GPIO pins, SPI/I²C buses, and (on Sidewinder) potentiometer channels for your cockpit panel hardware.

**BMS** — Falcon BMS. A community-developed F-16 flight simulator.

**Callback** — BMS's name for a bindable cockpit function. The manager's keyfile maps cockpit controls to BMS callbacks.

**Caution panel** — The warning light array on the F-16C lower instrument panel. Driven by a TLC59281 LED shift register over SPI.

**DCS** — DCS World. A combat flight simulator made by Eagle Dynamics.

**DeviceSorting.txt** — A BMS configuration file that fixes the order of HID joystick devices. The manager writes this during keyfile export so BMS always sees the AIM Ghost Joysticks at the correct device indices.

**EHSI** — Electronic Horizontal Situation Indicator. A secondary instrument display in the F-16C.

**GPIO** — General Purpose Input/Output. A digital pin on the board that can read a switch (input) or drive an indicator lamp (output).

**HCMS-2973** — The Avago/Broadcom dot-matrix display IC used for the CMDS counter display. Driven over SPI.

**HID** — Human Interface Device. The USB device class that covers keyboards, mice, and game controllers. BMS reads cockpit inputs via HID.

**I²C** — A two-wire serial bus (SDA + SCL) used to connect external components like Phoenix boards to Sidewinder expansion channels.

**Janus** → see **Sidewinder**

**JST PH** — The connector family used on all AIM board signal headers. 2mm pitch. All signal connections (switches, encoders, pots) use JST PH except backlighting channels.

**Keyfile** — A BMS `.key` file that maps cockpit controls to BMS callbacks. The manager generates `Invictus AIM F-16.key` during BMS setup.

**MAX7219** — The Maxim LED driver IC used for the UHF 7-segment display. Driven over SPI; requires 5V supply for the F-16C UHF digit type.

**Micro MATE-N-LOK** — The TE Connectivity connector used on AIM board backlighting channels (TE 2-1445093-2 board header, 1445022-2 wire-side housing). 3mm pitch, 2-position.

**MonitorSetup.lua** — A DCS configuration file that defines which desktop pixel regions DCS uses for secondary display viewports. The manager generates `AIM_MFDs.lua` in your DCS Saved Games folder.

**MCP23017** — A 16-bit I²C GPIO expander. Used on AIM boards to provide GPIO pin expansion for switches and indicator outputs.

**OTA** — Over-the-Air. The method used to flash firmware to panel boards over the cockpit network, without USB.

**Phoenix** — The AIM panel board with 16 GPIO pins and 8 I²C channels. No potentiometer/ADC channels. Formerly called Tethys.

**PoE** — Power over Ethernet. AIM boards are powered by **IEEE 802.3at** (PoE+) switches. 802.3af (standard PoE) does not provide enough power.

**Pot / Potentiometer** — An analog rotary sensor with three terminals. Used for volume knobs, trim wheels, BARO knobs, and other continuously-variable controls. Sidewinder boards have 8 potentiometer channels (P1–P8); Phoenix has none.

**P1–P8** — The eight analog potentiometer channels on a Sidewinder board. Numbered separately from GPIO pins.

**RTTRemote** — A BMS tool package located at `[BMS install]\Tools\RTTRemote\`. Contains `RTTClient.ini` (the display configuration) and `RTTClient64.exe` (see **RTTClient**). The manager writes the INI and enables texture export automatically via **Apply BMS Displays**.

**RTTClient** — The application (`RTTClient64.exe`) within the RTTRemote package. Runs separately alongside BMS, reads the cockpit display textures BMS exports in real time, and renders them into positioned windows on secondary monitors. Must be running for cockpit displays to appear.

**Sidewinder** — The AIM panel board with 46 GPIO pins, 8 potentiometer channels (P1–P8), 2 I²C channels, and 2 SPI channels. Formerly called Janus.

**SPI** — Serial Peripheral Interface. A four-wire bus (CLK, MOSI, MISO, CS) used to connect display and LED shift-register ICs to the board. Each SPI channel can carry multiple devices via separate CS lines.

**Tethys** → see **Phoenix**

**TLC59281** — A Texas Instruments 16-channel constant-current LED sink shift register. Used for the F-16C caution panel. Two are daisy-chained to drive 32 lamps.

**74AHCT125** — A quad bus buffer/level shifter. Required on the UHF MAX7219 SPI lines to convert from the board's 3.3V logic to the 5V logic the MAX7219 expects.

**VFT5** — Viper Force Transducer Gen 5. The Invictus USB side-stick controller. Connects directly over USB; does not use the AIM cockpit network.

---

**See also:** [[What You Need]], [[FAQ]]
