# Flight Controller

This is my custom flight controller project. I designed the board in KiCad and made a case model for it in Fusion 360. The main controller is an STM32F722, with an ICM-45686 IMU and a BMP580 barometer.

The project is a hardware design. I have included the PCB, schematic, 3D files and the STM32CubeMX configuration.

## Components and Their Use

| Part | What It Does |
|---|---|
| STM32F722RETx | Main microcontroller |
| ICM-45686 | Measures acceleration and rotation |
| BMP580 | Measures air pressure for altitude estimation |
| BQ25883 | Battery charging / power management |
| TPS63070 | Buck-boost power supply |
| LMR51430 | Buck regulator |
| microSD socket | Removable storage |
| USB-C | Wired connection and power, as routed in the design |
| Buttons, LED and headers | Basic controls and external connections |

## Motivation

My motivation to make this project was to get a better understanding of how flight controllers work, how their PCBs are made, and to improve my PCB design skills for upcoming advanced PCB-related projects.

## Renders

### Front

![Front case](IMAGES/FRONT-CASE.png)

### Back

![Back case](IMAGES/BACK-CASE.PNG)

### PCB Front

![PCB Front](IMAGES/PCB-FRONT.png)

### PCB Back

![PCB Back](IMAGES/PCB-BACK.png)

## Bill of Materials

The BOM below is for one board. The full component list, part numbers, footprints, notes and supplier purchase/search links are in [`BOM.csv`](BOM.csv).

Currency conversion used: **1 USD = ₹92.8591**.

| Designators / Item | Qty | Part / Value | Estimated Cost (INR) | Estimated Cost (USD) |
|---|---:|---|---:|---:|
| U3 | 1 | STM32F722RETx | 1,509.00 | 16.25 |
| U2 | 1 | ICM-45686 6-axis IMU | 2,052.00 | 22.10 |
| U5 | 1 | BMP580 | 242.00 | 2.61 |
| U4 | 1 | BQ25883RGER charger / power-management IC | 460.00 | 4.95 |
| U1 | 1 | TPS63070 buck-boost converter | 225.00 | 2.42 |
| U6 | 1 | LMR51430 buck regulator | 72.00 | 0.78 |
| U7, X1 | 2 | 32.768 kHz and 25 MHz crystals | 40.00 | 0.43 |
| USB1 | 1 | USB-C receptacle | 8.00 | 0.09 |
| Card1 | 1 | microSD socket | 20.00 | 0.22 |
| J1–J3 | 3 | Screw terminal and headers | 49.00 | 0.53 |
| SW1–SW2, D1 | 3 | Pushbuttons and LED | 25.00 | 0.27 |
| L1–L3, FB1 | 4 | Inductors and ferrite bead | 55.00 | 0.59 |
| Capacitors | 37 | Various values (see CSV for designators) | 77.00 | 0.83 |
| Resistors | 22 | Various values (see CSV for designators) | 33.00 | 0.36 |
| **Electronics subtotal** | **79** | **Estimated electronics cost for one board** | **4,867.00** | **52.41** |
| PCB fabrication | 5 PCBs | JLCPCB, 4-layer FR-4, 50.15 × 46.07 mm | 185.72 | 2.00 |
| UPS shipping | 1 shipment | UPS Worldwide Express Saver to India, 5–7 business days | 882.16 | 9.50 |
| Estimated BCD | 1 | 10% of USD 11.50 assessable value | 106.79 | 1.15 |
| Estimated SWS | 1 | 10% of BCD | 10.68 | 0.12 |
| Estimated IGST | 1 | 18% of assessable value + BCD + SWS | 213.36 | 2.30 |
| **Estimated project total** | — | **One electronics BOM + five PCBs + shipping + estimated import taxes** | **6,265.71** | **67.48** |

The JLCPCB quote shown was USD 2.00 for five 4-layer FR-4 PCBs and USD 9.50 for UPS Worldwide Express Saver shipping to India.

**Import-tax estimate:** The tax allowance uses the Mumbai Customs guidance for a personal courier import under CTH 9804: BCD 10%, SWS 10% of BCD, and IGST 18% on the assessable value plus BCD and SWS. The estimate applies 30.98% to an assumed assessable value of USD 11.50 (PCB fabrication plus freight). See the [Mumbai Customs courier-import duty guidance](https://mumbaicustomszone3.gov.in/apsc-ict-faq). Customs may classify or assess the shipment differently. Courier clearance/handling fees, any additional levy, and taxes on component purchases (where applicable) are not included.

Component USD prices are indicative conversions of the INR estimates, not live supplier quotes. Search links in the CSV are not final part selections where the original BOM lacks exact manufacturer part numbers or electrical ratings. Confirm voltage ratings, tolerances, package dimensions, current ratings, footprints and schematic values before ordering.

## Assembly

The assembly process is pretty straightforward:

1. Send the Gerber files to your preferred PCB fabricator.
2. Buy all the necessary components listed in the `BOM.csv` file.
3. After fabrication, use the schematics to place each SMD component on the PCB one by one.
4. After placing the components, solder them using a hotplate or an SMD hot air gun.
5. Solder all the remaining THT components using a soldering iron.
6. Flash the firmware onto the microSD card.
7. Test the PCB using the debug pads on the board.
