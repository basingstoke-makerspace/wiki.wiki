Asset 14 3D Printer 
<table><tbody><tr><td> 
 
* Owned by :Makerspace Donated By :Lulzbot
* Red - Special safety risk - training with responsible person (eg, CNC or laser)
* Do not modify/hack/dismantle for parts etc.
* Responsible person :Ben
* Operational status: Fully operational
* PAT testing status: Tested 
* Last Updated :27/07/2018
</td><td>
 
<img height="200" src=https://github.com/basingstoke-makerspace/wiki/blob/master/images/IMG_3289.JPG> 
</td></tr></tbody></table> 
 


### :heavy_exclamation_mark: Requires an induction before use

Before using the printers, please ensure you have been tutored in how to operate them. Instruction can be given by [[Ben]]  Please contact them directly to arrange training. The instructions here are designed for the reference of trained members to properly maintain the 3D printers.


## Charges
At the moment there is no charge for using the 3D printers to cover machine maintenance, you just need to pay towards filament or supply your own; Charges could be used to fund replacement parts that we can't make including electronics, heated bed, motors and hot end. The charges will be reviewed once we have seen what kind of usage the printers are put to and the level of wear and tear they experience.

## Recommended settings

The following settings are appropriate for the Taz 4: (use the Taz 5 profile from [Lulzbot website](https://www.lulzbot.com/taz-5-cura-profiles) )

* Extruder diameter: 0.35mm (mandatory) - be SURE to set this otherwise extrusion will go badly wrong. This is not the default in most software.
* Layer height: (High Detail) 0.14mm, (Standard) 0.21mm, (High Speed) 0.28mm
* Speed settings: 50mm/s
* Filament settings: depends on the filament loaded. Measure with calipers and enter the diameter accurately. "Nominal 3mm" filament usually has a diameter around 2.85mm, but it varies depending on supplier and batch. Temperature is to be determined.
* Retraction: retraction enabled, 1.5mm is recommended.
* Temperature: PLA Extruder: 196C. Bed: 60C.
  * :heavy_exclamation_mark: Do not run this extruder above 240C as PTFE liner will offgas.
* Build volume: X (width) 190mm, Y (Depth) 275mm, Z (Height) 250mm

## Design Considerations
* Has someone already made it? Check [Thingiverse](http://www.thingiverse.com) or [YouMagine](https://www.youmagine.com/)
* Does your design has overhangs of greater than 45&deg; ? If so you will need to ensure that Cura is told to print support material, or design your own into the print (using [[Meshmixer]]).
* Would other people benefit from whatever it is you've designed? If so, please consider Open Sourcing it :)

## Before Use
* You do not need to level the bed (it should not need to be redone unless the printer has been knocked or fiddled with)
* Ensure the printer is operational and not shutdown for maintenance! There will be a sign on the printer if it should not be use.
* Before using the printer, ensure that the bed is clean and clear of any contaminates. Ensure that the area around the 3D printers is tidy. Use a damp cloth to wipe any dust off the bed.
 * :heavy_exclamation_mark: Isopropyl alcohol can be used to clean the bed more thoroughly but should not be done more often than once a month.
* Ensure no-one else is currently using the printer you wish to use, the filament you wish to use, or the 3D printer PC

## Preparing Your CAD Files

* Use a program such as [[Fusion 360]] or [[OpenSCAD]] to create an STL file or download one from the sites mentioned.
  * OBJ files can be converted to STL using [[MeshLab]].
  * Broken/unprintable 3D files can be repaired using [[Netfabb]]
* Use the [Lulzbot version of Cura](https://www.lulzbot.com/cura) to slice the STL and create a gcode file for this specific printer.
  * Position your objects on the plate
  * Choose the speed/detail tradeoff by selecting one of the 3 profiles
  * Set the correct temperatures for your material
  * Choose level of infill (15% is a good default)
  * Enable a brim/raft and support material to help bed adhesion for narrow objects and overhang
* The printer is managed by a RaspPi running [[OctoPrint]]
  * Login using a browser with the details on the wall and upload your gcode and then start your print
  * Temps can be monitored and adjusted on this webpage from a laptop or mobile device (and remotely using the VPN)
  * Cura allows direct printing to OctoPrint however this is best used only as a convenience for short prints. Starting via the OctoPrint UI gives more control and allows switching to a smaller device for monitoring.

## Operation
* If in doubt use PLA because it is easiest to get good results.  PLA generally sticks to the film on our bed at around 60c. The print temperature can vary between filament colour and composition so adjust to suit.
* Other materials such as PETG, Polyflex, ABS can be used but get advice on changing cleanly and any extra considerations beforehand.  Please leave the printer setup for PLA after use.
* Keep the printers and work area clean and clear of debris, put all waste in the bins provided. Human oils reduce the stiction of the build plate so avoid touch the glass if at all possible. Use long nose pliers to remove oozing plastic and a clam knife to remove built objects.
* If the printer fails or is obviously broken switch off at the mains immediately, please do not attempt to repair it yourself, put a note on the machine that it is broken then describe the problem in the logbook and let us know on the google group.
* Do not leave the hot end idle at working temperature for longer that 2-3 minutes. If you are not actively printing something reduce the bed to 40c (PLA objects will come off reasonably easily at this temperature) and reduce the Extruder to 100c.
* The bed is covered with a PET film which the common filaments will stick very well to. You do not need to add any sort of glue or tape on top.  Filament will stick to the damaged areas just fine, if you need the bottom of the print to look perfect you can move it away from that area of the bed in Cura.

## Unloading / Loading filaments

If you want to print in a different colour than is currently loaded, if the previous spool is running out and hasn't enough left for your job, or if the previous person took the filament out already, you need to do this.

* To change to a new reel of the same colour...
(If you are doing a print with little extrusion you can just feed in more as the old reel runs out, this takes practice)
  * If during a print then pause and move the head away from your object (It will move back when you resume)
  * Leave extruder at printing temperature
  * Flip away the sprung loaded idler
  * Pull out the existing filament with pliers (If it has gone too far in, just push it through a bit)
  * Feed the filament in till it extrudes out of the bottom
  * Flip the sprung loaded idler back and make sure it is not loose
  * From OctoPrint extrude a couple of times to ensure smooth feed and then resume your print

* To change colour or material...
  * If during a print then pause and move the head away from your object (It will move back when you resume)
  * If changing from cold bring the temperature up to near print temp first
  * Lower your extruder temp to 80C for PLA (don't lower bed temp during a print)
  * Flip away the sprung loaded idler
  * Pull out the existing filament with pliers. It should pop out with a little plug at the end. This can also be done to clean out the hot end.
  * Raise temperature back up to printing temperature
  * Feed in your new filament and push it through till it extrudes
  * Flip the sprung loaded idler back and make sure it is not loose
  * From OctoPrint extrude until the new colour comes out cleanly
  * Then resume your print


## Warnings
* The 3d printer can be left unattended while printing.  A fault should just make a mess and waste filament it has protection against thermal runaway.
* Periodically check that nothing bad is happening.
* Do not use fingers, etc, near the hot end
