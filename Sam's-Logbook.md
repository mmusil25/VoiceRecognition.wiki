October 9th, 2018
===============

Checked BOM; per Mark's Logbook, was unable to find SJ1. Downloaded board schematic into EagleCAD and determined that SJ1 is a [solder jumper.](https://learn.sparkfun.com/tutorials/how-to-work-w-jumper-pads-and-pcb-traces/all) For this specific board, the solder jumper was built in in case the user wanted to use [power the board using a different voltage source.](https://learn.adafruit.com/atmega32u4-breakout/design) I personally see no need to incorporate the solder jumper into our design.