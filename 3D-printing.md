Before using the printers, please ensure you have been tutored in how to operate them. Instruction can be given by Eric and Ben. Please contact them directly to arrange training. The instructions here are designed for the reference of trained members to properly maintain the 3D printers. David Price has produced an excellent [Build guide for TVRR R3](http://tvrrug.org.uk/R3-Build-Guides/) machines that may be of interest to users.

## Workflow for 3D printing

* Acquire a 3D model. You can either obtain [3D models from the internet] or [Create your own 3D Models] 
* Read 3D model into a slicer program that will add support structures for overhangs, then slice the resulting model into layers. For each layer work the slicer will work out where the 3D printer head needs to move and provide instructions to the 3D printer about extrusion temperature and speed, heated bed temperature, layer thickness, etc.  
* Create G-code in a slicer
* Send G-code to printer

## Charges
At the moment we are considering a charge for using the 3D printers to cover filament use and machine maintenance;
* Filament is ??p per metre as reported by Octoprint when an object is loaded
* Usage is £5 per run

Please note an entry in the respective printer's log book and put money in the honesty box.

The charges are to be used to fund replacement parts that we can't make including electronics, heated bed, motors and hot end. The charges will be reviewed once we have seen what kind of usage the printers are put to and the level of wear and tear they experience.

## Relevant software

<table>

<tbody>

<tr>



<td>

*   [Cura](https://ultimaker.com/en/products/ultimaker-cura-software)
*   [Slic3r](http://slic3r.org/)
*   [3D Slicer](https://www.slicer.org/)
*   [Octoprint](https://octoprint.org/)

</td>

<td>

* 3D printer Gcode generator 
* 3D printer Gcode generator 
* Slicer for 3D medical files
* Cloud interface for 3D printer

</td>

</tr>

</tbody>

</table>

There is an installation of "Octoprint" on the Raspberry Pi  

## Recommended settings

The following Slic3r settings are appropriate for the printer:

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

=== Preparing Your CAD Files ===
Use the open source OpenSCAD, and Slic3r packages on the big PC in the main room, or your own laptop. It would be wise to have preprepared your drawing to load into the appropriate software so as to not prevent other people using the 3D printer while you would be preparing your drawings.
Your end drawings should be in STL format ready to be fed to Slic3r.

=== Operation ===
* Only use makerspace supplied PLA.  PLA generally sticks to the glass plates at around 60-65c. The print temperature can vary between filament colour and composition so adjust to suit.
* Keep the printers and work area clean and clear of debris, put all waste in the bins provided. Human oils reduce the sticktion of the build plate so avoid touch the glass if at all possible. Use long nose pliers to remove oozing plastic and a craft knife to remove built objects.
* If the printer fails or is obviously broken switch off at the mains immediately, please do not attempt to repair it yourself, put a note on the machine that it is broken then describe the problem in the logbook 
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
