# Environmental Sensor Wiring Guide

This document is the practical build guide for the environmental sensor hardware implemented in this repository. It describes the wiring needed to reproduce the sensor stack and is intended to be used alongside the firmware in [../../firmware/sensor/sensor.ino](../../firmware/sensor/sensor.ino) and the BOM files in [../BOM_electronics.md](../BOM_electronics.md) and [../BOM_assembly.md](../BOM_assembly.md).

> **Important:** Before wiring the stack, running the bench test, or assembling the enclosure, complete three prep steps:
> 1. Solder the single sleep-mode jumper on the back of the 2.8" TFT display.
> 2. Insert the coin battery into the DS3231 RTC and set its time (see the [RTC setup guide](../../firmware/rtc/README.md)).
> 3. Flash the main sensor firmware to the ESP32-S2 (see the [firmware guide](../../firmware/README.md)).

## Scope

This guide covers the electrical wiring required to reproduce the sensor stack:

- ESP32-S2 Metro main controller
- 2.8" TFT touchscreen display
- Sensirion SEN55 sensor
- Adafruit AS7341 spectral sensor
- Adafruit DS3231 RTC
- level shifter for the SEN55 I2C interface
- microSD card for data storage
- 12 V wall-power input

---

## System block diagram


```text
    +----------------------+
    | 12 V wall adapter    |
    +----------+-----------+
               |
               v
    +----------------------+
    | Adafruit Metro       |           +-------------+
    | ESP32-S2             |   - - - ->|  DS3231 RTC |
    | - main controller    |           | timekeeping | 
    | - SPI for TFT        |           +-------------+
    | - SPI for SD card    |                   |
    | - I2C bus            |                   v
    +----+-----------+-----+           +----------------------+      +------------------+
               |                       | level shifter        | - -> | AS7341 spectral  | 
               v                       | 3V logic -> 5V SEN55 |      | sensor           |
     +-------------------+             +----------------------+      +------------------+
     | 2.8" TFT display  |                    |
     | touch + SD slot   |                    v
     +-------------------+             +----------------------+
                                       | Sensirion SEN55      |
                                       | PM / VOC / NOx / RH  |
                                       +----------------------+

                         
                         
```

## Electrical architecture notes

### 1) Main processor and I2C bus
The firmware uses the default Adafruit Metro ESP32-S2 I2C bus. The code initializes the bus with `Wire` and uses it for the SEN55, AS7341, and RTC. The shared I2C bus runs through each of the small boards (RTC, level-shifter, spectral) enabling them to be chained together. The diagram above shows the order of the chain that was used for the AI-READI project. More precisely,
- RTC and AS7341 connect directly to the bus
- SEN55 is connected through a required level shifter because it is a 5V I2C device while the Metro is a 3V system

### 2) TFT and SD card
The firmware explicitly defines:

- `TFT_DC = 14`
- `TFT_CS = 15`
- `TFT_BACKLIGHT = 10`
- `SD_CS = 9`

This means the display and SD card are not on the same bus as the sensors; they are using the MCU’s SPI-connected display and SD interfaces. The TFT form factor is a shield with header pins that connect directly to the ESP32-S2
board; no additional wiring is required. However, in order for the TFT to sleep, there is one solder point that must be completed on the back of the TFT.

### 3) Power strategy
The design uses a 12 V DC wall-power architecture because the SEN55 and TFT display draw enough power that the unit is intended to remain stationary for continuous logging. A 6V DC adapter could potentially be used; the AI-READI project used only 12 V adapters.

For the AI-READI project, the system was treated as a wall-powered, stationary unit rather than a portable battery device.

---

## Wiring summary by component

| Component | Interface | Connected to | Purpose | Notes |
| --- | --- | --- | --- | --- |
| ESP32-S2 Metro | Power | 12 V wall adapter | Main system power | Board barrel jack is used in the design |
| TFT display | SPI | ESP32-S2 SPI pins | User display and touch UI | Display backlight is controlled in firmware; 1 solder point required |
| SD card | SPI | ESP32-S2 SD SPI pins | Local data logging | `SD_CS = 9` in firmware |
| RTC DS3231 | I2C | Metro I2C bus | Independent timekeeping | Maintains timestamp even when unplugged |
| AS7341 | I2C | Metro I2C bus | Visible and NIR spectral capture | See firmware `as7341.begin()` |
| SEN55 | I2C via level shifter | Metro I2C bus through 3V/5V shifter | PM/VOC/NOx/RH/T | Requires voltage translation to the 5V sensor side |
| Level shifter | Logic / sensor interface | Between Metro I2C and SEN55 | Protects 3V MCU bus | Required for the 5V SEN55 interface and compatible with the firmware design |

---

## Bench prototype layout

Lay out the electronics on a bench before final assembly so the signal routing is clear and the wiring can be checked in a simple, accessible arrangement. 

The figure below shows the benchtop assembly of the components. If desired, the display could be attached at this stage, the unit plugged in and the bench test could be performed before finalizing all of the fasteners.
- Connect the 3 short, multi-color I2C cables as shown; note that the connectors are asymmetrical so they won't accidentally be connected in the wrong orientation
- Connect the longer cable from the level shifter to the SEN55; this cable also has asymmetrical connectors
- Attach the ESP32-S2 to the base
- Attach the RTC to the base
- Note that the figure below shows the assembly at this point in the process
- Secure the level shifter above the RTC
- Secure the spectral sensor at the top of the 3 board stack
- Flip the TFT display on the left over, align the header pins with the sockets, and press firmly to pair with the ESP32-S2.
- Place the SEN55 over the slotted base and align it with the guides on the tray

The figure shows the SD card already inserted in the TFT slot, but this is not required. You can do this last.

![Benchtop layout of the environmental sensor components part way through the assembly.](../assets/benchtop-layout.png)

---

## Bench-test procedure

Follow this procedure before finalizing the enclosure assembly.

### Step 1: Power-only check
- power the Metro from the 12 V source
- confirm the board boots
- confirm the TFT initializes
- confirm the board does not overheat or reset

### Step 2: I2C connectivity check
- inspect the serial output for `Touchscreen... OK`, `RTC... OK`, `SEN 5x... OK`, and `Spectral sensor... OK`
- if any device fails, confirm the correct SDA/SCL connections and the presence of the level shifter in the SEN55 path

### Step 3: SD card check
- confirm `SD card... OK`
- confirm the device can create a log file
- inspect the generated CSV file naming pattern

### Step 4: Sensor validation
- confirm the device reads the SEN55 values and AS7341 channels without errors
- verify that the loop is logging data at the expected 5-second cadence
- verify the RTC timestamps are valid and the internal temperature is being logged when enabled

### Step 5: Sleep behavior validation
- confirm the TFT wakes on touch and sleeps after the expected idle timeout
- confirm the display backlight is dropped when not in use to reduce internal heating

---

## Assembly warnings and caveats

- The SEN55 is a 5V-capable device; do not connect it directly to a 3V-only bus without the proper logic-level translation.
- The file naming logic and timestamp behavior depend on the RTC being correctly initialized.
- The TFT backlight and SD card are controlled through GPIO-specific firmware constants; if the board is changed, the firmware should be reviewed before assembly.

---

## Related pages

- [../BOM_electronics.md](../BOM_electronics.md) for the electronics bill of materials
- [../BOM_assembly.md](../BOM_assembly.md) for the assembly hardware required for the enclosure
- [../../firmware/sensor/sensor.ino](../../firmware/sensor/sensor.ino) for the firmware controlling the sensor stack
- [../../README.md](../../README.md) for the repository overview

Follow this sequence:

1. review the BOMs
2. solder the TFT sleep-mode jumper, set the RTC, and flash the ESP32-S2 firmware
3. wire and bench-test the prototype
4. assemble the enclosure
5. finalize the installation
