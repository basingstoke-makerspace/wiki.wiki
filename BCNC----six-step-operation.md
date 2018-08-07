## Six steps to operate the X-Carve - Method for more complex projects using bCNC and Fusion-360

**Stage 1   Set up the machine** (see [[X-Carve Setup]])

[Easel](https://www.inventables.com/technologies/easel)  or [bCNC](https://github.com/vlachoudis/bCNC/wiki) is used  to set up the machine 

**Stage 2 Create your design**.

Designs can be downloaded from the internet as STL designs or created using (Computer Aided Design) software such as  [Fusion 360](http://stevedee.net/neat-software/fusion-360/) or [OpenSCAD](http://www.openscad.org/). Other software such as [Fingermaker](http://www.tailmaker.net/box-joints.html) can make dovetail box designs. Programs such as  [PicEngrave](https://www.picengrave.com/), [Potrace](http://potrace.sourceforge.net/) and [Inkscape](https://inkscape.org/en/)
 can convert images to STL designs.

**Stage 3 Create your Gcode** 

Programs such as [Fusion 360](http://stevedee.net/neat-software/fusion-360/) and OpenScad will do the CAM stage (Computer Aided Manufacture) i.e. calculate tool paths and provide a simulation of the machining process. This is useful as it lets errors be detected without wasting material. They will also generate the Gcode to send to the X-Carve . The other programs above produce output in STL form that can be converted to G-code in [Easel](https://www.inventables.com/technologies/easel) or [Fusion 360](http://stevedee.net/neat-software/fusion-360/) 



** stage 4 Starting bCNC**

The open source python program [bCNC](https://github.com/vlachoudis/bCNC/wiki) sends the G-code to the X-carve, but also allows the machine to be controlled by touch screen, automate tool changing, allow cameras to be integrated into display and provide real display of tool position and progress. Note BCNC is a python program that takes two minutes to compile and load.

* **Connect to X-Carve**

* Make sure X-carve drivers are on. (you will hear the fan) If fan is not operating make sure red switch is up , wall socket is switched on and Channel 1 on remote is on.
* Under file tab in bCNC,  click on Open next to image of cable connector. connected sign should appear
* Remove boot check bars are 1-2 cm above likely obstacle
* Under control tab in bCNC, Click on Home. Note gantry will immediately move. 

**Stage 5  Load design, Set up stock material, tools and start position** 


* Use [bCNC](https://github.com/vlachoudis/bCNC/wiki) to send your G-code file to the X-carve

      * Under file menu - Open Gcode or stl or dxf file
 
* Set up stock material
       * Use a spoil sheet under the actual stock
       * Position stock material so clamps do not obstruct path from home and tool paths

* Set up tool
       * **Switch off router using switch on router**
       * Use tool relevant to G-code file
       * Use correct collet for tool diameter ( Collet will not grip smaller tool by tightening)
       * Press yellow button on side of router to lock chuck and tighten with metal spanner

* Setting up for tool changes with touch plate
       * Only if tool changes are needed do yo need to set tool z with touch plate

* Set up start position (using Control menu)
     * Remove dust boot- Bars 1cm above likely obstacle
     * Home
     * Move to start position on stock material
     * Zero X,Y,Z
     * Set WPos to relevant position on drawing

* Set up dust boot
      *A dust boot not only avoids working in a fog of potentially dangerous dust but also results in a much cleaner milled surface. 

     * Raise Z at least 2 cm
     * Undo screws on dust boot support
     * Fit boot seating magnets
     * Make sure brush is on surface of material
     * Return to start position  

**Stage 6 Start machining, drawing or laser cut/etching**

      * Check router is on speed 1
      * Switch on mains switch on router. Press 3 on remote if router does not start
      * Press Start control on control panel   

There is an optimum speed for the milling bit where each pass of the cutting edge removes the correct amount of material without heating the tool up too much or blunting the blade The De-Walt router has adjustable speed but even the slowest speed is well above this optimum. Thus, the steppers need to be operated at maximum speed, or external control of the De-Walt speed fitted.   

