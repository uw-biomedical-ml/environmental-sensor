# Environmental Sensor: Hardware and Firmware

> **🚧 Work in Progress:** This repository is currently under active development. Files and documentation are being added incrementally.

This repository is home to the hardware designs, wiring instructions, and firmware source code for the environmental sensor project developed as part of the AI-READI initiative. 

## Publication & Project Context 

To support the AI-READI initiative's goal of making AI-ready data generation tools available to everyone, we are sharing the hardware designs, 3D enclosure (case) design files, and firmware mentioned in our upcoming paper. These resources are here for you to use, modify, and build upon. We invite you to download the code and design files and assemble your own sensor.

* 📄 **Paper:** *[Link to published paper will be added here]*
* 📊 **Supplement:** *[Link to supplementary materials will be added here]*

**Note on Scope:** This repository is strictly focused on the technical implementation of the sensor's physical build and microcontroller programming. For overarching project details, data analysis methodologies, and general information, please visit [aireadi.org](https://aireadi.org). We intentionally do not duplicate that information here. 

**No Research Approval Implied:** The AIREADI project was approved by an institutional review board to collect data from the homes of human participants. This approval, which is referenced in the [AIREADI Healthsheet](https://docs.aireadi.org/docs/3/dataset/healthsheet#collection-process), does not extend approval for any other entity to use this device in research with human participants without obtaining the permissions relevant to their proposed research.

## Repository Structure

### 1. `/firmware`
Contains the microcontroller code for the ESP32-S2.
* **`/sensor`:** The main program that initializes components, runs the primary data collection loop, and writes outputs to the SD card.
* **`/rtc`:** A standalone utility used strictly for setting the correct time on the precision RTC board.

### 2. `/hardware`
Contains the physical specifications, BOMs, and 3D files for the sensor build. *(The bill of materials files are available now; others will be uploaded soon).*
* **BOMs:** `BOM_electronics.md` (required electronics) and `BOM_assembly.md` (optional case hardware) list the necessary components.
* **`/wiring`:** Diagrams, schematics, and photos for connecting the electronics. *We highly recommend starting here to test your components before printing the case.*
* **`/enclosure`:** Laser-cut .dxf files for the 6-piece external case and 3D printable .stl files for the internal PLA/PETG component trays, along with physical assembly notes.
* **`/board_models`:** 3D reference models (digital twins) of the electronic boards for those looking to design custom CAD enclosures.

## Preparation Before Bench Testing

Before laying out the electronics on the bench or running any wiring validation, program the RTC and the ESP32-S2 first.

1. **Program the RTC:** Load [firmware/rtc/rtc.ino](firmware/rtc/rtc.ino) to the MCU board, connect the DS3231 RTC, and set the current date/time. This ensures the sensor has a valid timestamp before the main data collection firmware is used.
2. **Program the ESP32-S2:** Load [firmware/sensor/sensor.ino](firmware/sensor/sensor.ino) to the ESP32-S2 using the appropriate Adafruit ESP32-S2 board definition in the Arduino IDE or platform configuration. This is the main sensor firmware that initializes the sensors, logs to the SD card, and controls the display.
3. **Then complete the bench test:** Once the RTC is initialized and the main firmware is on the controller, lay out the components and validate the wiring and sensor communications on the bench.

## Getting Started Workflow

If you are building a sensor from scratch, we recommend the following sequence:

1. **Source Components:** Gather the required parts listed in `/hardware/BOM_electronics.md`.
2. **Program the RTC and Controller:** Load [firmware/rtc/rtc.ino](firmware/rtc/rtc.ino) to set the RTC time, then load [firmware/sensor/sensor.ino](firmware/sensor/sensor.ino) to the ESP32-S2.
3. **Wire and Test on the Bench:** Follow the guides in `/hardware/wiring` to connect the electronics on your desk and validate the sensor stack before final assembly.
4. **Assemble the Case:** Once the bare electronics are functioning, gather the hardware from `/hardware/BOM_assembly.md` and follow the instructions in `/hardware/enclosure` to print and assemble the physical unit.

---

## Related Resources & DOIs

* **Hardware & Firmware Archive (Zenodo):** [doi:10.5281/zenodo.24405980](https://doi.org/10.5281/zenodo.24405980)
* **Co-Location Reproducibility Package (Zenodo):** *[DOI to be added upon release]*
* **AI-READI Year-3 Dataset (v3.0.0):** [doi:10.60775/fairhub.3](https://doi.org/10.60775/fairhub.3) (authentication required)
* **Dataset & Sensor Modality Documentation:** [docs.aireadi.org/docs/3/dataset/environment/](https://docs.aireadi.org/docs/3/dataset/environment/)
* **Data Processing Pipeline:** [github.com/AI-READI/fairhub-pipeline/tree/main/env_sensor](https://github.com/AI-READI/fairhub-pipeline/tree/main/env_sensor)
* **Project Overview:** [aireadi.org](https://aireadi.org)

## License and Citation

The hardware designs, firmware, and documentation in this repository are licensed under the [MIT License](LICENSE), with the following exceptions located in the `/hardware/board_models` directory:
* **`light.stl` and `metro.stl`:** Licensed under MIT License Copyright (c) 2016 Adafruit Industries.
* **`tft.stl`:** Licensed under Creative Commons Attribution-ShareAlike 3.0 Adafruit Industries.
* **`sen55.stl`:** This derivative STL part is included by permission from Sensirion Inc. Global Technical Support. Please see Sensirion's publicly available SEN55 STEP file for definitive information on the SEN55 component.

*(Please see the `README.md` or license files within the `/hardware/board_models` directory for the full text of these specific licenses).*

If you use these hardware designs, firmware, or documentation in your research, please cite our paper:


**🚧 Our paper is making its way through the publishing process...we will update this when we have final information.**


> **[Authors]. (2026). [Title of the AI-READI Environmental Sensor Paper]. [Journal/Conference Name]. [DOI/Link]**

**BibTeX:**
```bibtex
@article{aireadi_sensor_2026,
  title={Title of the AI-READI Environmental Sensor Paper},
  author={Lastname, Firstname and Lastname, Firstname},
  journal={Journal Name},
  year={2026},
  publisher={Publisher}
}
