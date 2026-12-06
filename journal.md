# Project journal

# 29th October: Journal 1 - The schematic

I decided to make a LFR fully on a PCB instead of a messy wired board. 

To power a LFR I need a battery. But a 2s lipo battery gives more than 5v current and that can burn the MCU and other low current components. 

SO I needed a buck converted to step down the current to 5v voltage. 

For the buck converter I have used MP1584. 

I followed an MP1584 module circuit to build the buck converter circuit. 

I made 3 points (VOUT, VIN and GND) for better wiring. 

<img width="1244" height="308" alt="image" src="https://github.com/user-attachments/assets/27d1ff93-17cd-4bf1-b6c4-e121ca9e8425" />


For MCU I have used Arduino nano as it has enough and it is compact enough in budget.

For a LFR the most important part is light sensors. I used 8 ITR8307. 

<img width="947" height="504" alt="image" src="https://github.com/user-attachments/assets/aa56d191-15b4-4df4-8315-dd1c3d202976" />

FOr power I used a lipo battery with a toogle switch.
