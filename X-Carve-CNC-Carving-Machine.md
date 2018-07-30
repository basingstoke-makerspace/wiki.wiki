<table><tbody><tr><td> 

*Asset 21 X-Carve 
 
* Owned by :S.Davidson 
* Red - Special safety risk - training with responsible person 
* NOT to be modified/hacked/dismantled for parts etc.
* Responsible person :S Davidson
* Operational status: Fully operational
* PAT testing status: Tested - expires Jan 2019 
* Location: Level with stage 
* Purchase Price : 1500
* Purchase Date :27-Mar-18
* Last Updated :27/03/2018 16:27


## Risk assessment

* This machine can move without warning
* The machine can generate toxic dust
* This machine can produce laser radiation
* Red stop button does not switch off router
* Switch router off before changing bits

</td><td>
 
<img height="200" src="https://github.com/basingstoke-makerspace/wiki/blob/master/images/IMG_3207.JPG"> 


## Description

 X-Carve is an open source milling machine from [Inventables](https://www.inventables.com/technologies/x-carve) that powers a De-Walt 611 router with a ¼ inch collet in three orthogonal directions.  It can mill a volume of 700mm x 700mm x 65mm. It is rigid enough to [carve 3D profiles](http://www.makecnc.com/makemz3drelief.php) in plastic, wood and potentially aluminium. Stepper motors driving the router are powered by an Arduino micro-controller with a Grbl shield.
 
The X-Carve manufactured by Inventables has a strong maker community that provide regular suggestions for upgrades. This machine has a laser upgrade consisting of a 2.8W laser with a constant current driver. This allows the X-carve to engrave wood, leather, acrylics, and many other materials.  It can cut thin and non-dense woods like Balsa, Basswood, thin plywood, foam and plastics. See here for [example projects.](https://www.inventables.com/projects)

* Not to be used without training
    * Individuals authorised to use X-carve:
    * Steve Davidson
    * Brian Catchpole



</td></tr></tbody></table> 


## Operation of X-carve

* [[X-Carve Setup]]
* [[EASEL - six step operation]]
* [[BCNC  - six step operation]]
* [[CNC relevant software]]




## Six steps to operate the X-Carve - Simple method

1. Open [Easel](https://www.inventables.com/technologies/easel) to set up the X-Carve. (see  [[X-Carve Setup]])
2. Create your design. 
3. Convert image to STL form or convert your design to G-code commands to operate the X-Carve.
4. Use Easel, G-code sender or bCNC to send your G-code file to the X-carve.
5. Set up material, tools and start position. 
6. Start machining, drawing or laser cut/etching.

 
* [Easel](https://www.inventables.com/technologies/easel) is a web-based program by Inventables  (the makers of the X-Carve) that will lead you through the entire six stage process.


## Six steps to operate the X-Carve - Method for more complex projects

**Stage 1   Set up the machine** (see [[X-Carve Setup]])

[Easel](https://www.inventables.com/technologies/easel)  or [bCNC](https://github.com/vlachoudis/bCNC/wiki) is used  to set up the machine 

**Stage 2 Create your design**.

Designs can be downloaded from the internet as STL designs or created using (Computer Aided Design) software such as  [Fusion 360](http://stevedee.net/neat-software/fusion-360/) or [OpenSCAD](http://www.openscad.org/). Other software such as [Fingermaker](http://www.tailmaker.net/box-joints.html) can make dovetail box designs. Programs such as  [PicEngrave](https://www.picengrave.com/), [Potrace](http://potrace.sourceforge.net/) and [Inkscape](https://inkscape.org/en/)
 can convert images to STL designs.

**Stage 3 Create your Gcode** 

Programs such as [Fusion 360](http://stevedee.net/neat-software/fusion-360/) and OpenScad will do the CAM stage (Computer Aided Manufacture) i.e. calculate tool paths and provide a simulation of the machining process. This is useful as it lets errors be detected without wasting material. They will also generate the Gcode to send to the X-Carve . The other programs above produce output in STL form that can be converted to G-code in [Easel](https://www.inventables.com/technologies/easel) or [Fusion 360](http://stevedee.net/neat-software/fusion-360/) 

**Stage 4 Send design to x-Carve**

Use [Easel](https://www.inventables.com/technologies/easel) or [Fusion 360](http://stevedee.net/neat-software/fusion-360/) , G-code sender or [bCNC](https://github.com/vlachoudis/bCNC/wiki) to send your G-code file to the X-carve 

The open source python program [bCNC](https://github.com/vlachoudis/bCNC/wiki) sends the G-code to the X-carve, but also allows the machine to be controlled by touch screen, automate tool changing, allow cameras to be integrated into display and provide real display of tool position and progress.

**Stage 5 Set up material, tools and start position** 

A dust boot not only avoids working in a fog of potentially dangerous dust but also results in a much cleaner milled surface. The time taken to mill an object can be reduced by first making a roughing pass. The replacement tool needs to be positioned exactly in three directions. An auto centre tool and suitable software routines can cut milling time considerably. The device also includes a 3W laser cutter and a pen support.

**Stage 6 Start machining, drawing or laser cut/etching**

There is an optimum speed for the milling bit where each pass of the cutting edge removes the correct amount of material without heating the tool up too much or blunting the blade The De-Walt router has adjustable speed but even the slowest speed is well above this optimum. Thus, the steppers need to be operated at maximum speed, or external control of the De-Walt speed fitted.

