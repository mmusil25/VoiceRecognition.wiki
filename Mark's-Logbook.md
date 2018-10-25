**Oct 5, 2018**

Finished the bill of materials for the AtMega basic design. Design heavily inspired by this [Adafruit Product](https://learn.adafruit.com/atmega32u4-breakout). The only part of the BOM I don't get is the "SJ1" connection in the bottom left hand corner of the [schematic](https://cdn-learn.adafruit.com/assets/assets/000/035/683/original/microcontrollers_schem.png?1473702355).

**Oct 9, 2018**

ATMega32u4 16MHz needs 5v.

**Oct 18 2018 **

USB to Serial Converter Delivers code to the ATMeg328P 
BootLoader Wakes up the device
ICSP Inter Circuit Serial Program (like JTAG). ATMel studio -> USB to ICSP adapter -> Program the bootloader (get this form the web). The FLASH is programmed with the bootloader. You can program the IC using processing via the ICSP header. Export the HEX file from the arduino IDE. HEX file to AVR Dude or ATMEL Studio -> program via processing. 

Schematics

Nodes -> Nets -> Netlist. Working voltage for a capacitor = 2 x Max voltage the cap will ever see. 

V_USB = 5v +- 500mV. Dataflow Left -> Right, Power Top -> Bottom

**Oct 25, 2018**

Today I made the choices concerning which pins on the 32u4 will perform the core IO functionalities en lieu of the 328p. The Arduino UNO schematic diagram and the 32u4 datasheet were used to decide which pins on the 32u4 best correspond to the pins used on the 328p during prototyping. 

 