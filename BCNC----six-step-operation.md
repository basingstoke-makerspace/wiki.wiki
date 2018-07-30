## Six steps to operate the X-Carve - Method for more complex projects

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
* Under control tab in bCNC, Click on Home. Note gantry will immediately move. 

**Stage 5  Load design, Set up stock material, tools and start position** 


* Use [bCNC](https://github.com/vlachoudis/bCNC/wiki) to send your G-code file to the X-carve 

* Set up stock material

* Set up tool

* Set up start position (using Control menu)
     * Remove dust boot- Bars 1cm above likely obstacle
     * Home
     * Move to start position on stock material
     * Zero X,Y,Z
     * Set WPos to relevant position on drawing

* Set up dust boot
A dust boot not only avoids working in a fog of potentially dangerous dust but also results in a much cleaner milled surface. The time taken to mill an object can be reduced by first making a roughing pass. The replacement tool needs to be positioned exactly in three directions. An auto centre tool and suitable software routines can cut milling time considerably. The device also includes a 3W laser cutter and a pen support.

**Stage 6 Start machining, drawing or laser cut/etching**

There is an optimum speed for the milling bit where each pass of the cutting edge removes the correct amount of material without heating the tool up too much or blunting the blade The De-Walt router has adjustable speed but even the slowest speed is well above this optimum. Thus, the steppers need to be operated at maximum speed, or external control of the De-Walt speed fitted.

