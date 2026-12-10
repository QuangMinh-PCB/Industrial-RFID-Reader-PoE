
Individual project
# Industrial RFID Reader with PoE & LAN (4-Layer PCB)
A compact 60×90 mm industrial-grade RFID reader built on a 4-layer PCB, integrating an STM32F407 microcontroller, 10/100 Ethernet with 48V Power over Ethernet (PoE), RS485 industrial communication, and a 13.56 MHz RF front-end.

## 1. Key Hardware Specifications
* **MCU & Networking:** STM32F407 microcontroller paired with a LAN8720A RMII Ethernet PHY (50 MHz reference clock) and an industrial RS485 transceiver.
* **48V PoE Power Architecture:** Integrated 48V Power over Ethernet (PoE) power management stage stepping down high-voltage input to regulated digital and RF supply rails.
* **RF & Fine-Pitch Interfaces:** 13.56 MHz RFID antenna interface and ultra-fine-pitch (0.4 mm) FPC connectors for compact peripheral integration.

## 2. High-Speed PCB Layout & Engineering Highlights
* **Controlled Impedance Routing:** Enforced strict stackup-driven impedance rules across high-speed and RF nets:
  * **100 Ohm** differential pairs for Ethernet MDI lines.
  * **120 Ohm** differential pairs for industrial RS485 communication.
  * **50 Ohm** single-ended traces for the 13.56 MHz RF antenna feedline and 50 MHz RMII clock.
* **Domain Isolation & EMI Mitigation:** Partitioned high-voltage 48V PoE power, high-speed digital logic, and sensitive 13.56 MHz RF sections with solid ground referencing to minimize crosstalk and radiated EMI.
* **High-Density Dual-Side Assembly:** Achieved a compact 60×90 mm form factor using dual-side SMD component placement while maintaining manufacturing clearances.
* **Schematic Audit & Custom Libraries:** Audited source schematics to resolve BOM-to-schematic discrepancies, created custom IPC-compliant footprints from datasheets for 0.4 mm pitch FPC connectors, and verified Gerber/CAM files in **ViewMate**.

## 3. Repository Structure
* `/Hardware_Altium`: Native Altium Designer project files (`.PrjPcb`, `.SchDoc`, `.PcbDoc`) and custom component libraries.
* `/Docs`: Full multi-page schematic exported in PDF format.
* `/Fabrication`: Production-ready Gerber archive, BOM, and Pick-and-Place (CPL) files.
