Asset 14 3D Printer 
<table><tbody><tr><td> 
 
* Owned by :Makerspace Donated By :RLab
* Green - Can be used by any member without instruction (eg. kettle)
* Do not modify/hack/dismantle for parts etc.
* Responsible person :Ben
* Operational status: Fully operational
* PAT testing status: Not tested 
* Last Updated :20/03/2018 01:16
</td><td>
 
<img height="200" src=https://github.com/basingstoke-makerspace/wiki/blob/master/images/IMG_3289.JPG> 
</td></tr></tbody></table> 
 


### :heavy_exclamation_mark: Requires an induction before use

Before using the printers, please ensure you have been tutored in how to operate them. Instruction can be given by [[Ben]] or [[ Eric]] Please contact them directly to arrange training. The instructions here are designed for the reference of trained members to properly maintain the 3D printers.


## Charges
At the moment there is no charge for using the 3D printers to cover filament use and machine maintenance; Charges could be used to fund replacement parts that we can't make including electronics, heated bed, motors and hot end. The charges will be reviewed once we have seen what kind of usage the printers are put to and the level of wear and tear they experience.

## Recommended settings

The following Slic3r settings are appropriate for the Reprap:

* Extruder diameter: 0.4mm (mandatory) - be SURE to set this otherwise extrusion will go badly wrong. This is not the default in most software.
* Layer height: 0.3mm typical/max (for fastest prints). Layer heights of 0.1mm-0.25mm also work for higher quality slower prints.
* Speed settings: TBC
* Filament settings: depends on the filament loaded. Measure with calipers and enter the diameter accurately. "Nominal 3mm" filament usually has a diameter around 2.85mm, but it varies depending on supplier and batch. Temperature is to be determined.
* Retraction: the printer has a "bowden" tube-feed extruder and needs retraction. 2mm is recommended.
* Temperature: Extruder: 190C. Bed: 60C.

## Design Considerations
* Has someone already made it? Check [http://www.thingiverse.com Thingiverse]
* Does your design has overhangs of greater than 45&deg; ? If so you will need to ensure that Slic3r is told to print support material, or design your own into the print.
* Would other people benefit from whatever it is you've designed? If so, please consider Open Sourcing it :)

## Before Use

* Ensure the printer is operational and not shutdown for maintenance! There will be a sign on the printer if it should not be use.
* Before using the printer, ensure that the bed is clean and clear of any contaminates. Ensure that the area around the 3D printers is tidy (you may be about to make a mess, and it makes sense to be a little bit tidy while working with the filament). 
* Ensure no-one else is currently using the printer you wish to use, the filament you wish to use, or the 3D printer PC

## Preparing Your CAD Files

Use the open source OpenSCAD, and Slic3r packages on the big PC in the main room, or your own laptop. It would be wise to have preprepared your drawing to load into the appropriate software so as to not prevent other people using the 3D printer while you would be preparing your drawings.
Your end drawings should be in STL format ready to be fed to Slic3r.

## Operation
* Only use makerspace supplied PLA.  PLA generally sticks to the glass plates at around 60-65c. The print temperature can vary between filament colour and composition so adjust to suit.
* Keep the printers and work area clean and clear of debris, put all waste in the bins provided. Human oils reduce the stiction of the build plate so avoid touch the glass if at all possible. Use long nose pliers to remove oozing plastic and a craft knife to remove built objects.
* If the printer fails or is obviously broken switch off at the mains immediately, please do not attempt to repair it yourself, put a note on the machine that it is broken then describe the problem in the logbook and a bugzilla request (http://bugs.rlab.org.uk/)
* Do not leave the hot end idle at working temperature for longer that 2-3 minutes. If you are not actively printing something reduce the bed to 50c (PLA objects will come off reasonably easily at this temperature) and reduce the Extruder to 100c.
* The bed is usually covered with blue-tape. If you want to use something else on the bed (or nothing), use a different mirror and replace the original one when finished. Spare mirrors are in the drawers below.

## Unloading / Loading filaments

If you want to print in a different colour than is currently loaded, if the previous spool is running out and hasn't enough left for your job, or if the previous person took the filament out already, you need to do this.

FIXME! someone who knows should write this.

## Warnings
* Do not leave any 3d printer unattended with any heaters etc, turned on. We don't want to burn the lab down in the case of a fault.
* If working elsewhere in the lab during a print run, periodically check that nothing bad is happening.
* If it is necessary to leave the lab (e.g. for lunch), and nobody is available to "babysit" the printer, then temporarily pause the print and turn heaters off (this might ruin the workpiece, but won't ruin the lab).
* Do not use fingers, etc, near the hot end
