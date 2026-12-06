<img width="991" height="708" alt="image" src="https://github.com/user-attachments/assets/e9090d55-af09-4188-9698-9464ec435349" />

# LFR Ghost

This is a simple LFR PCB that uses the PCB itself as frame. 

## Summary of specs
- Brain: It uses Arduino nano as it's brain
- Buck converter: I used MP1584 as buck converter to step down Battery voltage to 5V
- Motor driver: For Left and Right motors, I used the ROB-14450.
- Display: For visual I used a 0.96" display.
- 3V3 converter: For battery power, I needed 3v3 voltage so I used ams1117-3.3

## The board

The board schematic and PCB is made in KiCAD 10.

Tried to keep all files minimalistic and easy to understand.

### Schematic

<img width="934" height="734" alt="image" src="https://github.com/user-attachments/assets/32c58ce8-8458-4551-b20f-f191c8041261" />

The schematic has the MCU, Buck converter circuit, sensors connection and display. 

### Arduino nano

<img width="777" height="777" alt="image" src="https://github.com/user-attachments/assets/495b9a2c-f0be-4d3f-abad-76bdc6a83863" />

## PCB

The board is made in PCB editor of KiCAD

<img width="556" height="732" alt="Screenshot 2026-12-06 145637" src="https://github.com/user-attachments/assets/4af42840-7c54-42fa-be4c-482cb2270337" />

<img width="538" height="577" alt="image" src="https://github.com/user-attachments/assets/e68b0d79-e6f9-44f3-9fc1-a810d87d7d35" />


## CAD

The border of the PCB is built using Fusion 360. 

## BOM

# Bill of Materials (BOM) Overview

| Type | Product | Count | Price (USD) | Link |
| :--- | :--- | :---: | :---: | :--- |
| MCU | Arduino Nano | 1 | $3.00 | [Robotics Bangladesh](https://store.roboticsbd.com/development-boards/32-arduino-nano-robotics-bangladesh.html) |
| Capacitor | 0805 Assorted Kit | 1 set | $4.00 | [Daraz](https://www.daraz.com.bd/products/320pcs-720pcs-2500pcs-0603-0805-1206-smd-capacitor-kit-assorted-kit-163650values-pumudsy-1pf-1uf-i551054411-s2583846718.html?) |
| Resistor | 0805 Assorted Kit | 1 set | — | [Daraz](https://www.daraz.com.bd/products/660pcslot-0603-0805-1206-0402-0201-1-smd-chip-resistor-assorted-kit-1r-1m-ohm-33valuesx20pcs-resistance-sample-set-i551087101-s2584125147.html?) |
| Power Inductors | 994-MSS7348-334MEC | 1 | $2.24 | [Mouser](https://www.mouser.com/en/ProductDetail/Coilcraft/MSS7348-334MEC?qs=0gpYmj5HUPLgVqMgMyLUeQ%3D%3D) |
| Diode | DO-214AC (ER1D SMA) | 1 set | $3.00 | [Daraz](https://www.daraz.com.bd/products/5pcs-er1d-sma-do-214ac-smd-fast-recovery-diode-i319866655.html) |
| Sensor | ITR8307 SMD IR Sensor | 8 | $2.00 | [TechShop BD](https://techshopbd.com/product/smd-ir-sensor-itr8307) |
| Motor Driver | ROB-14450 (TB6612FNG) | 1 | $2.00 | [Robotics Bangladesh](https://store.roboticsbd.com/robotics-parts/684-motor-driver-dual-tb6612fng-1a-robotics-bangladesh.html) |
| Buck Converter | MP1584EN | 1 set (5 pcs) | $9.00 | [Daraz](https://www.daraz.com.bd/products/topnotch-store5pcslot-mp1584en-mp1584en-lf-z-sop8-dcdc-converter-chip-i419334184-s2056202722.html) |
| Linear Voltage Regulator | AMS1117-3.3 | 1 | $0.15 | [TechShop BD](https://techshopbd.com/product/ams1117-smd-voltage-regulator-33v) |
| Potentiometer | Bourns 3314J Trimmer | 1 set (5 pcs) | $12.00 | [Daraz](https://www.daraz.com.bd/products/shop-with-confidence-5pcslot-american-smd-trimmer-potentiometer-3314j-1-501e-resistance-500-i1577474058.html) |
| Switch | Toggle Switch (MTS202) | 1 | $1.00 | [Daraz](https://www.daraz.com.bd/products/10mm-3-mts202-ac-125v-6a-3-3-spdt-10mm-i129806486-s1049591000.html?) |
| Battery | 2S Lipo Battery (Tattu R-Line 550mAh) | 1 | $15.00 | [Daraz](https://www.daraz.com.bd/products/tattu-rline-550mah-2s-95c-lipo-battery-for-fpv-racing-i560646322-s2593515409.html?) |
| Motor | N-20 DC 6V 200RPM Mini Metal Gear Motor | 2 | $6.00 | [Robotics Bangladesh](https://store.roboticsbd.com/motor/951-n20-dc-6v-200rpm-mini-metal-gear-motor-robotics-bangladesh.html) |
| Connector Pin | Male Pin Header | 1 set | $0.10 | [Robotics Bangladesh](https://store.roboticsbd.com/robotics-parts/654-male-pin-header-single-row-short-in-bangladesh.html) |
| Connector Pin | Female Pin Header | 1 set | $0.10 | [Robotics Bangladesh](https://store.roboticsbd.com/connector/656-female-pin-header-single-row-254mm-robotics-bangladesh.html) |


* **Total Estimated Cost:** **$59.59** 

---

## Tool summery and inspiration

This LFR is a hobby project to make something out of messy wires. 

**Tools I have used**

- [KiCAD](https://www.kicad.org/)
- [Fusion 360](https://www.autodesk.com/products/fusion-360/overview)

























