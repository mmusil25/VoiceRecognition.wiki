## October 9th, 2018: <br/>
Checked BOM; per Mark's Logbook, was unable to find SJ1. Downloaded board schematic into EagleCAD and determined that SJ1 is a [solder jumper.](https://learn.sparkfun.com/tutorials/how-to-work-w-jumper-pads-and-pcb-traces/all) For this specific board, the solder jumper was built in in case the user wanted to [power the board using a different voltage source.](https://learn.adafruit.com/atmega32u4-breakout/design) I personally see no need to incorporate the solder jumper into our design.


**UPDATE FROM DECEMBER 1ST-ISH: Yeah we needed that solder jumper. Bad call, past Sam.** <br/>
![first meeting](https://media1.tenor.com/images/75e8b3052515d90b78e3ea8069f29278/tenor.gif?itemid=5948461)

## October 9th, 2018 (con'td):
May have found an op-amp suited for our needs [here (LM386N).](https://www.mouser.com/ProductDetail/?qs=QbsRYf82W3HTOHnLnBQd7A%3d%3d) Will add to BOM. 

## October 11th, 2018
Prototype = through-hole (LM386N)
<br/>Actual product = surface mount (LM386M-1/NOPB)
<br/>(always get NOPB; eco friendly)
<br/> Will need to order from Mouser:
* Adafruit board:  485-3677 (x2)
* LM386N through hole op-amp: (x4)
* ***** Additional components (capacitors, etc.) can be purchased from the EPL.

## October 12th, 2018
Mouser does not seem to carry the servo motors we need. Checking Adafruit resulted in a few good options:
+ https://www.adafruit.com/product/2201
+ https://www.adafruit.com/product/169

+ Both are very similar and are the same price. The 169 has a stronger torque but is larger. Depending upon how these will go in the box, size may be the deciding factor.

+ Starting a product design specifications (PDS) document in Google Docs. 

## October 16th, 2018
* Added the Adafruit breakout board pin reference and the ATMega32U4 datasheet links to the hardware information portion of the Wiki.
* Started an EAGLE CAD schem of the circuit. Will need to verify with Mark what/how he'd like to do debugging w/ the push button SW.

## October 19th, 2018
Working on build from home. Currently working on pre-op with LM386N.
+ Found a 3.5mm audio jack (microphone input to computer). 
+ White wire = Audio, stripped wire = GND <br/>
**UPDATE: we abandoned this route in favor of using pre-built daughterboards for the microphone circuit. I'm fine with this.**

## October 25th, 2018
Added ATMega328P datasheet link to Wiki. 
+ ATMega32U4: PF0 (ADC0) = Pin 41 <br/>
2.2.7 Port F (PF7..PF4, PF1,PF0) <br/>
Port F serves as analog inputs to the A/D Converter. Port F also serves as an 8-bit bi-directional I/O port,  if the A/D Converter channels are not used. Port pins can provide internal pull-up resistors (selected for each bit). The Port F output buffers have symmetrical drive characteristics with both high sink and source capability. As inputs, Port F pins that are externally pulled low will source current if the pull-up resistors are activated. 
The Port F pins are tri-stated when a reset condition  becomes active, even if the clock is not running. 
Bits 2 and 3 are not present on the product pinout.
Port F also serves the functions of the JTAG interface. If the JTAG interface is enabled, the pull-up resistors on 
pins PF7(TDI), PF5(TMS), and PF4(TCK) will be activated even if a reset occurs <br/>
+ ATMega328P: PC0 (ADC0) = Pin 23 <br/>
ADC0/PCINT8 – Port C, Bit 0 <br/>
PC0 can also be used as ADC input channel 0. Note that ADC input channel 0 uses analog power.
<br/>PCINT8: Pin change interrupt source 8. The PC0 pin can serve as an external interrupt source. Table 13-7 and Table 13- relate the alternate functions of port C to the overriding signals shown in Figure 13-5 on page 63

### October 26th, 2018
+ Met with Mark; will be using 1206 package for all components.
+ Work from master; push all changes to master. Use personal branch for separate projects.

### November 1st, 2018
+ Added push button with 4.7kΩ pull down resistor to circuit. This will control the input to the mic so it does not activate randomly.
+ Switched out 10kΩ pot to 20kΩ pot to decrease gain. 
+ Tested; push button switch worked as desired. Potentiometer seemed to work as desired. Hooked up output (from pot) to oscilloscope; information was picked up, so prototype seems to be in working order.
+ Will convene with group later this afternoon if I don't fall asleep standing first; next step is to determine if µSpeech can be calibrated correctly with prototype circuit.

**Mandatory small mammal gif:** <br/>
![5000 bonus points???](https://i.imgur.com/GbpyuNA.gif)

### November 28th, 2018
+ Currently testing one built board with multimeter. Chip is getting power on uVcc.
+ Other board had crystal oscillator soldered on; one leg of the solder to the crystal oscillator fell off (which may be why the other board didn't work).

+ ISSUE WITH BOOTLOADER FOUND: pin header on board was mirrored vs. AVR Dragon. Fix with jumpers.
+ Reflowed soldered µprocessor onto last board. Picked up additional solder heads to make SMT soldering easier, along with pin headers for board.

### December 3rd, 2018
HWB TESTING: 
+ BOARD #3: no continuity between SJ1 jumper pads. Soldered M-F on one pad, M-M on other pad. Connected F to M end on each wire; tested continuity between solder. Showed connection was okay.
+ BOARD #2: had solder on SJ1 pads; no connection. Soldered wires; shows continuity between solder blobs.
+ BOARD #1: no solder. Will solder wires for connection
+ BOARD #4: same as Board #1 <br/>
<br/>OSCILLATOR:
+ From what I can tell, the oscillator is working. There is continuity between the oscillator and the processor. 
+ Oscillator issue discovered: Atmel ships their processors with CLKDIV8 activated. We unchecked the box and now we get signal.

<br/>![does putting gifs into here work? one way to find out!](https://i.imgur.com/TlNjMf4.gif)

### December 4th, 2018
+ Board #3 can no longer be written to for some reason (suspect fuses). Attempting to write to Board #2.
+ Got Board #2 set up in AtmelStudio then "hotswapped" Board #3 in. Was able to erase device! Yay!
+ WE GOT IT TO WORK AND THEN IT DIDN'T AND THEN IT DID AGAIN. 

**Me today:** <br/>
![i can't.](https://media1.tenor.com/images/e839420b18e42f462d34af5c56f5cd7f/tenor.gif?itemid=9909316)

### December 5th, 2018
+ One board is working. Final product is housed and ready to go for presentation.
+ Decided to continue torturing myself and to get the two other boards w/o bootloaders bootloaded.
+ One board of two remaining had bootloader installed. One lonely board remains empty.
+ Spent the majority of the day in arts and crafts hour: painted enclosure.
+ Found out that I can incorporate animated gifs into my logbook. Added gifs to my logbook instead of sleeping or doing literally anything else.

### December 6th, 2018
+ Presentation day. Added lining to the box to make it fancy. Practiced presentation like a good student. 
![i'm going to go pass out now](https://i.imgur.com/X34GKKI.jpg)