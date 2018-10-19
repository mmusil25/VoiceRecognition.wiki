## October 9th, 2018:
Checked BOM; per Mark's Logbook, was unable to find SJ1. Downloaded board schematic into EagleCAD and determined that SJ1 is a [solder jumper.](https://learn.sparkfun.com/tutorials/how-to-work-w-jumper-pads-and-pcb-traces/all) For this specific board, the solder jumper was built in in case the user wanted to [power the board using a different voltage source.](https://learn.adafruit.com/atmega32u4-breakout/design) I personally see no need to incorporate the solder jumper into our design.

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
https://www.adafruit.com/product/2201
<br/>https://www.adafruit.com/product/169

Both are very similar and are the same price. The 169 has a stronger torque but is larger. Depending upon how these will go in the box, size may be the deciding factor.

Starting a product design specifications (PDS) document in Google Docs. 

## October 16th, 2018
* Added the Adafruit breakout board pin reference and the ATMega32U4 datasheet links to the hardware information portion of the Wiki.
* Started an EAGLE CAD schem of the circuit. Will need to verify with Mark what/how he'd like to do debugging w/ the push button SW.

## October 19th, 2018
Working on build from home. Currently working on pre-op with LM386N.
### Found a 3.5mm audio jack (microphone input to computer). 
+ White wire = Audio, stripped wire = GND
+ 