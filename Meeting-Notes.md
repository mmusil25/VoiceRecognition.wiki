
October 4th, 2018
=====================

* Pre-prototype prototype: using Arduino, piezo-electric, and voice recognition software (muSpeech Library).
* Mark + Sam will work on hardware.
* Rawan and Amanda will work on getting the code together.

October 9th, 2018
=================
 * Amanda + Rawan looking into incorporating uSpeech library into code.
 * Andrew gave us the go-ahead to do the ATMEGA 32u from Adafruit.
 * Two crappy projects: ocarina & theremin light lock.
 * </b> HARDWARE: need to seek out the following components:
1. microphone
2. Op-amp (with recommended Vcc ~3.3V)
3. Transistors maybe (probably a few 2N3904 + 2N3906). Total number depends upon complexity of amplifier.

October 10th, 2018
===================
* Finishing R&D process; begin system design
* Gant Chart with deadlines in OneNote tenative
* Voice vs Sound input?
 	○ What can convert (analog) to something the processor can read (digital)?
 	○ muSpeech Library 
	
HOMEWORK: 
* ALL: Learn GitHub workflow.
* AMANDA & SAM: learn/understand muSpeech.
* MARK & RAWAN: find blackbox hardware stuff.

October 11th, 2018
=================
* Decided on workflow: will set up Google Docs shared drive.<p> 
* One person will be responsible for the initial creation of the doc. All others will review and put their edits in.
* Once all edits have been put in, each person will review and sign off on the document.
* Rawan and Amanda built a "pre-prototype prototype" to test microphone -> arduino connection.
* Rawan and Amanda will calibrate uSpeech, write program to turn an LED on and off on the board with microphone input, otherwise test and adjust the codebase using Arduino Uno
* Mark and Sam built a rough diagram of the prototype.
*Prototype will include debuggging LEDs (red, yellow, and green).
* Sam will start on the design documentation on Google Docs.
* Sam will order parts

October 16th, 2018
==================
???

October 18th, 2018
==================
Amanda ordered breakout microphone component for Arduino to eliminate hardware problems from the troubleshooting process.

October 23rd, 2018
==================
Group worked on first-pass schematic and PDS, EagleCAD, and hardware troubleshooting. Meeting impacted by midterms.

October 25th, 2018
==================
Group worked on PDS for submission over the weekend. Meeting impacted by midterms. 

October 30th, 2018
==================
General chaos, probably.

November 1st, 2018
==================
Partially calibrated uSpeech! Refined prototype board. No need for resistor to control the input of the microphone. 'e', 's' and 'o' working; some problems with 'f', 'v' and 'sh'. 

November 3rd, 2018
===================
* Continued working on calibration, finalizing schem design updates given by Andrew on 11/1. 
* Mark is finalizing schem + BOM. Once complete, will forward onto Sam who will do the board layout.
* Currently have a industry expert who volunteered to do the Design Review due next week. Sam has created a template for it.
* WE DID A THING. Did and LED test; LED turns on at 'eee' sound, off at 'ssss'. 

November 8th, 2018
==========================
* Amanda, Rawan and Sam discussed firmware code: LED lights will turn on one at a time, then all at once. 
* Firmware for servo: servo will twitch back and fourth once 15 degrees.
* Box inner dimension s/b at least 3" x 5" with current board dimension.

