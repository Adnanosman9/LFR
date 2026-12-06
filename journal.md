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


# 29th November: Journal 2 - The Motor

As the MCU, Buck converter and Light sensors wiring was done priviously. 

Next most important part was the motor driver. 

For the motor driver I used ROB-14450 motor driver module. 

Used XT-30 connectors for the motors. 

I wanted a small display on it. I had a 2 inch display and I wanted to add it on top. 

The display requires 3.3V current so I needed to step down the 5V to 3.3 again. 

For this 3.3 converter I used AMS1117-3.3. 

I connected the display schematic to arduino nano and the power I got from the 3.3 converter. 

In footprint I realised that the display was too big. So, I had to change it to a smaller display. But, I could not find any pre built footprint so I used a 7 pin connector. 

Assigned footprint to all of them. 

<img width="1329" height="342" alt="image" src="https://github.com/user-attachments/assets/653a8093-0119-4ec5-9a37-1ffb8898d756" />


As for now, The schematic was complete. 

<img width="958" height="742" alt="image" src="https://github.com/user-attachments/assets/e49b9567-b543-45e0-9590-2a9fcd049fa2" />


# 29th November: Journal 3 - PCB wiring

As the Schematic was complete it was time to start the PCB wiring. 

First I needed to complete the Buck converter circuit. 

I tried to keep the buck converter compact. 

The Buck converter was routed using it's 3 pins I had used for easy connection. It had 0 error and 0 warning. 

<img width="404" height="475" alt="image" src="https://github.com/user-attachments/assets/6e4e3260-657f-4e10-adee-f4ec5691be8c" />


# 30th November: Journal 4 - Correction

Previously I had made a mistake. I used a capacitor footprint on diode.

I fixed it using a DO-214AC footprint. Fixed this in the Buck converter circuit. 

<img width="575" height="438" alt="image" src="https://github.com/user-attachments/assets/e0332ca8-e16d-4377-a295-ea397fb4d9e2" />


Now the biggest mess was desigining the border. 

I arranged all the big parts together to calculate ther layout. 

I was planning to use L motors to keep the width low but later realised these are too big for a compact LFR 

So, changed it to N20 micro motors. 

I decided to make it a Hollow D frame. 

Also I made inner tires, I meant I planned to attach the tires in the case not fully outside. 

<img width="427" height="283" alt="image" src="https://github.com/user-attachments/assets/5b028bb0-6197-4b99-9fc5-6e8fa9b6ee79" />


# 30th November: Journal 5 - CAD

I was buildign my border in CAD. 

I made the whole design

- Built the frame
- tire cut outs
- Imported tires and motors 3d model for visualization 

<img width="434" height="345" alt="image" src="https://github.com/user-attachments/assets/b80f5fb6-b77d-452f-b14b-2ec49eefc15a" />


I also made brackets to hold the motors attached with the PCB. 

# 1st December: Journal 6 - 

Made a nose on the top sensor area to attach a bearing under the LFR to holde the LFR straight. 

The length of the frame was too small. So, I did straigten the D frame by 15mm. 

The model was looking creep, so I did some fillets on the edges. 

<img width="434" height="345" alt="image" src="https://github.com/user-attachments/assets/b80f5fb6-b77d-452f-b14b-2ec49eefc15a" />

Exported the sketch as DXF and imported it in the KiCAD PCB editor. 

But!! Guess what? 

Kicad does not support my Sketch and giving errors. 

<img width="844" height="482" alt="image" src="https://github.com/user-attachments/assets/dbfed433-baac-43c6-80f6-0dc2b179ec3e" />

I tried many ways to solve this for more than an hour. 

But still the error was here. 

# 1st December: Journal 7 - 

As the Sketch was not importing in the KiCAD, so I did some research on it. 

I found out that KiCAD does not support minor connection gaps between arc and lines. 

So, I designed the whole sketch again only using the line tool. 

<img width="699" height="772" alt="Screenshot 2026-11-28 131516" src="https://github.com/user-attachments/assets/8a7dc689-d923-4b95-80cf-474510a3049a" />


This time it literally worked. 

Yaaaaaaaaaaaaaaaa!!!!!!!!!!!!!!!!!!!!!!!!!

# 1st December: Journal 8 - 

Finally, I have got the border.

Arranged everything properly inside the border. 

<img width="500" height="395" alt="image" src="https://github.com/user-attachments/assets/39934c93-797f-44c2-b2de-89727b02588f" />

Here was a problem that, I wired the Display pins opposite. SO, I had to solve them. 

Arranging the sensors on the nose curve was a bit hard. cause setting these in different distance, different angle is kinda hard. 

<img width="450" height="350" alt="image" src="https://github.com/user-attachments/assets/7a297b42-41aa-4f6e-88da-87f531e73eb3" />

Although, I did it somehow. Also, arranged their resistors with them for wiring. 

Finally, everything was ready to be wired. 

# 1st December: Journal 9 -

I started wiring the board. 

I started wiring from BAttery to the switch and switch to the VIN pin of the converter.

Later, everythign goes from VOUT to sensors and MCU. 

Connected all the sensors to the Arduino nano. 

<img width="1282" height="481" alt="image" src="https://github.com/user-attachments/assets/35a37c02-7ebb-4552-837b-325ab38462df" />

The hardest wiring part was done here. 

# 1st December: Journal 10 -

The next part of the wiring was wiring the Motor driver, display and the 3v3 converter. 

After all, wiring was done. 

<img width="564" height="869" alt="image" src="https://github.com/user-attachments/assets/6b934676-7231-4eaa-a5a3-034072c9727d" />

The later parts was GND pour on copper layer. 

Added the copper layer and GND through holes. 

<img width="556" height="732" alt="image" src="https://github.com/user-attachments/assets/49cd92b6-4089-403f-86a4-19e96c032cc2" />


As the wiring was done. later I actuallyy tried to make it look better but, it was messing up the design, border and also the physics. 

These may hurt the movement of the LFR so I dropped the redesign. Still, I tried once but this was giving the previous design error. 

# 5th December: Journal 11 - DEMO

Exported the PCB as step and imported it in Fusion. 

Added N20 motor and tires, and 3d components to visualise if everything is ok. And, everything was ok. 

<img width="991" height="708" alt="image" src="https://github.com/user-attachments/assets/426d9bc1-25d4-4499-b2b6-d19a2f54000f" />
