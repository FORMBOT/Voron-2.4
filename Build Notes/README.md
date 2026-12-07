
# Functional parts build notes (to get the Printer up and running)
These notes are for the **Voron 2.4 R2 Ultra** kit. Compared to the stock Voron 2.4, this kit uses:
- a Cartographer probe instead of an inductive probe (it is your Z endstop and does the bed mesh),
- a CAN toolhead (BTT EBB SB2209 with the SB0000 board) and an umbilical instead of the X/Y cable chains,
- a Manta M8P V2.0 with CB1 instead of an Octopus and a Raspberry Pi,
- RGB LED strips, a USB wide-angle camera and a Nevermore air filter,
- a 5" HDMI touchscreen instead of the mini 12864 LCD.

Start with the [Stock Voron 2.4 Manual](https://github.com/VoronDesign/Voron-2/tree/Voron2.4/Manual). All page numbers below refer to the Voron 2.4r2 manual, version 2023-07-04 (the date is on the cover page).
Be aware that the v2.4 Manual uses a 250mm Version of the v2, so some dimensions may seem wrong if you build a 300mm/350mm Version.

Keep the [V2.4 R2 Ultra wiring diagram](https://drive.google.com/file/d/1erOZLy5EfolDUi3zcN3y4zjmpemWbJVG/view?usp=sharing) and the [V2.4 R2 Ultra instruction](https://drive.google.com/file/d/19nb6Me1GpdT2fNsSlG0Itjx7hvkjjHyv/view?usp=sharing) at hand, you will need them along the way.

## P. 25 v2.4 manual:
If you build a bigger Version than the 250mm, you need more screws / M3 T-Nuts. Start from the outer holes in the rail and work your way towards the middle, screwing the rail down every second hole.
The carriages are designed to slide along the rail easily. This unfortunately also includes sliding off the rails. Dropping the carriage likely damages it irreparably. ALWAYS put the little black rubber carriage stoppers back on the rail (into the holes without screws) until your printer is up and running!

## P. 29 v2.4 manual:
The DIN-Rails need to be rotated 90 Degrees so the cables are long enough later. They should run parallel to the bed extrusions (from front to back).

## P. 84 v2.4 manual:
Skip this step. This is the mount for the X cable chain, but the kit uses an umbilical instead, so the part is not used and probably not included in your printed parts.

## P. 88 v2.4 manual:
If you are building a 300mm machine you will need to start your screws from the second screw hole in the rails, leaving the end holes open to allow space for T-nuts at later steps.
Small reminder: The carriages are designed to slide along the rail easily. This unfortunately also includes sliding off the rails. Dropping the carriage likely damages it irreparably. ALWAYS put the little black rubber carriage stoppers back on the rail (into the holes without screws) until your printer is up and running!

## P. 101 v2.4 manual:
Again, if you are building a bigger printer than the 250mm version, start at the outer holes and screw the rail down every second hole.
Small reminder (again): The carriages are designed to slide along the rail easily. This unfortunately also includes sliding off the rails. Dropping the carriage likely damages it irreparably. ALWAYS put the little black rubber carriage stoppers back on the rail (into the holes without screws) until your printer is up and running!

## P. 104 v2.4 manual:
As said on p. 84, the cable chain mount on top of the right XY-Joint is not used with this kit. Use M5x10 BHCS like on the left XY-Joint to secure the X Axis to the XY-Joints.

## P. 106 v2.4 manual:
The manual only installs 2 of the 4 M3x16 SHCS on the right XY-Joint, because the other two are added together with the X/Y endstop pod on p. 164. This kit doesn't use the endstop pod, so install all four M3x16 SHCS now.

## P. 122 v2.4 manual:
After you installed the Z-belts and squared the Gantry, make sure your AB belts are exactly the same length and have the exact same amount of teeth! Proceed with routing the AB-Belts, but read the note on the X carriage below first, because the Cartographer changes this part.

## P. 129-131 & 139-145 v2.4 manual:
These pages build the stock X carriage, which holds an inductive probe. This kit uses the Cartographer instead. Build the X carriage with the Cartographer mount as shown in the [Cartographer docs](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/probe-installation/stealthburner-cw2-mount/), and clamp the AB belts into it at the points where the manual clamps them into the stock carriage (p. 131 and p. 139-141).
Skip the inductive probe (p. 143-144) and the hall effect magnet (p. 145) completely.

## P. 146 v2.4 manual:
Switch to the [Stealthburner manual](https://github.com/VoronDesign/Voron-Stealthburner/tree/main/Manual) here. You will mount the finished toolhead on the X carriage later.

## P. 13 Stealthburner manual:
You use a Toolhead PCB, so install these two heat inserts.

## P. 14 Stealthburner manual:
Skip

## P. 30 Stealthburner manual:
Follow [this Video Guide](https://www.youtube.com/watch?v=ly22qmB3NxE&t=1s) on how to set the gear mesh on your CW2.
Follow [this video Guide](https://www.youtube.com/watch?v=L1gxBCiE0pk) on how to set the Anti-Squish as well.

## P. 31 Stealthburner manual:
Skip for now, we will install our Version of the Anchor later.

## P. 34 Stealthburner manual:
You don't need to fix the Cable Cover down with the M3x6 BHCS now, you will need to access this later.

## P. 36-43 Stealthburner manual:
All Hotends are mounted in a similar pattern and pretty self-explaining, your hotend mount and hotend will look different. With the TZ V6 2.0 hotend you use the V6 printhead parts.

## P. 46-51 Stealthburner manual:
Be very careful with the cables, you can easily rip them off the LED PCB, which leads to this LED and the following ones not working.

## P. 53 Stealthburner manual:
Be sure that your fan blows in the right Direction. Look at the arrows on the fan. Additionally, the Sticker on the fan is on the back pointing towards the Hotend. You want the fan to blow air into the hotend, not trying to pull the air out. This destroys your fan and your whole hotend mount because of heatcreep.

## P. 56 Stealthburner manual:
You don't need to screw the 5015 fan into the SB Face, you will install the SB0000 Fan PCB there later.

## P. 58 Stealthburner manual:
All parts of the Stealthburner are now pretty much finished. Now you will need to install the Can-Board on there and do some basic wiring. Switch to the [SB2209 RP2040 Manual](https://github.com/bigtreetech/EBB/tree/master/EBB%20SB2209%20CAN%20(RP2040)/Build%20Guide).

## P. 02 SB2209 manual:
Now you need to screw down the 5015 fan with the SB0000 PCB :)

## P. 03/04 SB2209 manual:
You need to select Vin (24V) for all fans. Be sure to wire Gnd to Gnd and 24V to 24V! Otherwise you will experience magic smoke later.

## P. 05 SB2209 manual:
Skip

## P. 06 SB2209 manual:
Be sure to wire Gnd to Gnd, Signal to Signal and 24V to 24V! Otherwise you will experience magic smoke later.

## P. 13 SB2209 manual:
You Need to set the switch to 1: on; 2: on; 3: off; 4: on

## P. 15 SB2209 manual:
Skip

## P. 16 SB2209 manual:
Be sure to use the endstop labeled "To CAN_Endstop" which is the one with the short wires. This is your X endstop.

## P. 18 SB2209 manual:
Skip

## P. 19 SB2209 manual:
Skip, Stealthburner will be assembled later.

## P. 24 SB2209 manual:
You will need to strip down the insulation a bit so you have enough cable length to connect the cable to the PSU and to the Can port. Flashing the toolhead will be done later.
Use the tight cable sleeve around the cable.
Now mount the finished toolhead on the X carriage.

## Cartographer:
Connect the Cartographer cable to the SB0000 board as shown in the [V2.4 R2 Ultra wiring diagram](https://drive.google.com/file/d/1erOZLy5EfolDUi3zcN3y4zjmpemWbJVG/view?usp=sharing). The CAN version of the Cartographer runs on **5V**. Connecting it to 24V destroys it beyond repair, so check the pins twice!
Make sure the bottom of the Cartographer sits 2.6-3mm above the tip of the nozzle and that there is no metal directly above the coil (see the [Cartographer hardware setup](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/probe-installation/)).
Use the silicone nozzle scrubber that comes with the Cartographer and mount it on the gantry with the [Nozzle Clean Mod](https://www.printables.com/model/882364-new-version-adjustable-gantry-mounted-nozzle-seal). In touch mode the Cartographer touches the bed with the nozzle, so the nozzle has to be clean.
Toolhead and Cartographer are now completed and installed. Switch back to p. 148 of the original V2.4 manual.

## P. 149 v2.4 manual:
Rotate the DIN rails 90° compared to the original layout.

## P. 150-152 v2.4 manual:
Skip; Raspberry Pi mounting and 5v PSU mounting is not needed. Instead, mount the CB1 / CM4 on the Manta.

## P. 158-164 v2.4 manual:
Skip; the Cartographer is your Z-Endstop, your X Endstop is connected to the SB2209 (see p. 16 of the SB2209 manual) and your Y endstop sits on the A Motor mount ([A Drive with Y Endstop Relocation](https://mods.vorondesign.com/details/Q1xuJ7ae98MoMeAumXdAw)).

## P. 165 v2.4 manual:
You use the 3in6 Power Distributor instead.

## P. 170 v2.4 manual:
Small reminder, you don't use a Raspberry Pi.

## P. 172 v2.4 manual:
Another small reminder, you don't use a 5v PSU.

## P. 175-178 v2.4 manual:
Skip these steps, instead configure your Manta like this:
[M8P_v2 Jumper / Driver marking](https://github.com/FORMBOT/Voron-2.4/blob/main/Diagrams/M8P_config.pdf)
Place a Jumper on all yellow marked pins and place the TMC2209s with attached heatsink on all driver ports with a blue circle after installing the jumpers.

## P. 181 v2.4 manual:
Check the 115V / 230V switch on the 24V PSU and set it to your mains voltage (there is a photo of it in the wiring diagram).

## P. 183 v2.4 manual:
Leave the cables to the 5v PSU out.

## P. 184 v2.4 manual:
The Z-Endstop cables are not needed.

## P. 185 v2.4 manual:
Be **100%** sure that the SSR cables are connected correctly, **otherwise your printer is _not_ safe to be powered on**.

## P. 186-189 v2.4 manual:
This kit doesn't use Wagos to distribute the High Voltage cables.

## P. 190-193 v2.4 manual:
These steps are for an octopus Mainboard and a Raspberry Pi. Use the [V2.4 R2 Ultra wiring diagram](https://drive.google.com/file/d/1erOZLy5EfolDUi3zcN3y4zjmpemWbJVG/view?usp=sharing) instead.
For now, only connect z0-z3, the bed heater, 24V from the 24V PSU and the bed thermistor.

## P. 194-199 v2.4 manual:
Skip these steps, you use Umbilical on X and Y ([Umbilical Mount for CAN](https://www.printables.com/model/412460-voron-24-a-drive-pg7-umbilical-mount-with-cable-cu)).

## P. 204 v2.4 manual:
You use a bit different Wire guide where you have to screw in a PG7 cable gland. From here you route the Can cable down through the z chain, together with the A and B Motor cables.

## P. 205 v2.4 manual:
Use the [V2.4 R2 Ultra wiring diagram](https://drive.google.com/file/d/1erOZLy5EfolDUi3zcN3y4zjmpemWbJVG/view?usp=sharing) for the connections.
Connect the B motor (left motor) to X Motor, connect the A motor (right motor) to Y Motor.
Connect the CAN-Cable to the right CAN-Port on the M8P and 24V / GND to the 24V PSU. If you think the cables are not long enough, you haven't done [this step](https://github.com/FORMBOT/Voron-2.4/tree/main/Build%20Notes#p-24-sb2209-manual).
The X endstop is already connected to the SB2209, connect the Y endstop as shown in the wiring diagram.

## P. 206-209 v2.4 manual:
Skip these steps. The extruder motor, the hotend, the fans and the probe are all connected to the toolhead board, not to the M8P.

# Cosmetic parts build notes (not needed to get the printer running)

## P. 211 & 214-216 & 220-221 v2.4 manual:
Skip; you don't need these parts because you use the touchscreen. Mount the 5" display with the [BTT HDMI5 V1.2 display mount](https://www.printables.com/model/926845-btt-hdmi5-v12-display-mount-voron) and connect it to the M8P with the HDMI cable and the USB cable, as shown in the wiring diagram.

## P. 228 & 231 v2.4 manual:
Use the [V2.4 R2 Ultra wiring diagram](https://drive.google.com/file/d/1erOZLy5EfolDUi3zcN3y4zjmpemWbJVG/view?usp=sharing) to wire the two electronics fans. The Nevermore and the air filter go to the fan ports next to them (see below).

## P. 233 v2.4 manual:
Don't close the electronics compartment yet, you will need to access this while flashing the boards (and for the RGB LED strips, the camera and the Nevermore, see below).

## P. 256 v2.4 manual:
Use the big cable sleeve around the exhaust fan cable (if you use the stock exhaust).

## RGB LED strips:
The strips go on the left and right top extrusions. The photos are on p. 5-6 of the [V2.4 R2 Ultra instruction](https://drive.google.com/file/d/19nb6Me1GpdT2fNsSlG0Itjx7hvkjjHyv/view?usp=sharing).
Pass the RGB cable up through the back right corner. Route one end along the back to the left top extrusion and the other end to the right top extrusion.
Mount the LED strips onto the top extrusions with the bakelite isolation columns, M3 T-nuts and M3x12 SHCS.
Connect the cable to the "RGB Strips" port on the M8P as shown in the [V2.4 R2 Ultra wiring diagram](https://drive.google.com/file/d/1erOZLy5EfolDUi3zcN3y4zjmpemWbJVG/view?usp=sharing). Be sure to wire Gnd to Gnd and Signal to Signal! Otherwise you will experience magic smoke later.
Do this before you install the panels (p. 238 onwards), routing the cable is much easier now.

## USB camera:
The camera sits on the front top extrusion. The photos are on p. 1-5 of the [V2.4 R2 Ultra instruction](https://drive.google.com/file/d/19nb6Me1GpdT2fNsSlG0Itjx7hvkjjHyv/view?usp=sharing).
Put two M5 ball nuts into the front top extrusion.
Pass the USB cable from the bottom through the small hole in the front corner, put it into the slot of the vertical extrusion and cover it with the sealing strip.
Fix the black plastic part onto the front top extrusion with M5x10 BHCS and connect the USB cable to the webcam.
Fix the webcam onto the red plastic part with M2x10 self-tapping screws, then push the red part into the black part by hand. Cover the rest of the cable with sealing strip.
Plug the other end into a USB port on the M8P (see wiring diagram). You will set up the camera in the web interface later, after flashing.

## Nevermore air filter:
The assembly photos are on p. 7-9 of the [V2.4 R2 Ultra instruction](https://drive.google.com/file/d/19nb6Me1GpdT2fNsSlG0Itjx7hvkjjHyv/view?usp=sharing).
Put the magnets and the M3 brass nuts into the printed parts, put the cables into the groove and insert the blower fans. Close the cover with an M3x6 screw.
Put the activated carbon bag into the red printed part and screw the cover on.
Put the Wago connectors into the socket and connect the fan cables: red wires to "+", black wires to "-".
Connect the Nevermore to its fan port on the M8P as shown in the wiring diagram.

# Don't power on the printer if you are not 100% sure you wired everything correctly!
And have a look into the [V2.4 R2 Ultra instruction](https://drive.google.com/file/d/19nb6Me1GpdT2fNsSlG0Itjx7hvkjjHyv/view?usp=sharing).
