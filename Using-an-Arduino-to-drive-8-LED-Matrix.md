# Using an Arduino to drive 8 LED Matrix

For those new to the Arduino it is basically a single board containing an ATmega328P microcontroller and a USB to serial controller. The microcontroller comes preloaded with a boot program that enables the board to be programmed with a (free to download) Integrated Development Environment (IDE). The Arduino is programmed in a subset of the C language and these programs are called Sketches in the world of Arduino.

At any one time, the Arduino will be running a single sketch.

There are thousands of example sketches online, so to get started you don’t need to write your own code, but you will soon find that you have picked up enough knowledge to program your own projects.

This scrolling message display is a fun way to get started

For this project I used:
* Arduino UNO (In fact most variants will suffice, I used a Chinese clone)
* Display (Can be purchased as 4 Modules with a driver, so two required)
     MAX7219 LED Display Driver
     Dot Matrix 8x8 LED Module
* Power Supply 5V DC Approx. 5 amp
  (I used one from an old printer, but have also used a modified ATX PSU from an old PC).

## Hardware
The two LED modules are connected in series and supplied with 5v on pin GND and VCC. Please ensure that the PSU negative is additionally connected to GND on the Arduino.
•	PIN CS is connected to Arduino pin 10
•	Pin DIN is connected to Arduino pin 11
•	Pin CLK is connected to Arduino pin 13

## Software

Download and install the Arduino IDE https://www.arduino.cc/en/Main/Software.

Download the sketch to the IDE and load onto the Arduino _(to be downloaded)_
 
<img src="https://github.com/basingstoke-makerspace/wiki/blob/master/images/BPC Arduino1.JPG">

<img src="https://github.com/basingstoke-makerspace/wiki/blob/master/images/BPC ARDUINO 2.JPG">



And that’s it, if it all goes to plan you should have text running from right to left.

There is a wealth of information online, but in particular check out Ralph S Bacon’s portal on YouTube.

Brian Catchpoole
