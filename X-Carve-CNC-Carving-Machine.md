* Responsible person : Steve Davidson 
* Category: RED - No use without training
* Ownership: On loan to Makerspace by Steve Davidson

## Description

 X-Carve is an open source milling machine that accurately moves a De-Walt 611 router with a ¼ inch collet in three orthogonal directions.  It takes about 3 days to build a machine that can mill a volume of 700mm x 700mm x 65mm. It is rigid enough to carve plastic, wood and aluminium (although I have not yet tried the latter because of the need to install a coolant pump). The stepper motors driving the X-carve are powered by an Arduino micro-controller with a Grbl shield. 
There is an optimum speed for the milling bit where each pass of the cutting edge removes the correct amount of material without heating the tool up too much or blunting the blade The De-Walt router has adjustable speed but even the slowest speed is well above optimum. Thus, the steppers need to be operated at maximum speed, or external control of the De-Walt speed fitted.

The X-Carve manufactured by Inventables has a strong maker community that provide regular suggestions for upgrades. My machine has a laser upgrade consisting of a 2.8W laser with a constant current driver. This allows the X-carve to engrave wood, leather, acrylics, and many other materials.  It can cut thin and non-dense woods like Balsa, Basswood, thin plywood, foam and plastics.

 A dust boot not only avoids working in a fog of potentially dangerous dust but also results in a much cleaner milled surface. The time taken to mill an object can be reduced by first making a roughing pass. The replacement tool needs to be positioned exactly in three directions. An auto centre tool and suitable software routines can cut milling time considerably. The device also includes a 3W laser cutter and a pen support.

## Risk assessment

* This machine can move without warning
* The machine can generate toxic dust
* This machine can produce laser radiation

## Operation of X-Carve

The X-carve comes with easy to use Easel Software, that sets up the machine, allows you to design your item and then sends the required Grbl commands to the arduino to drive the stepper motors. Grbl is free, open source, software for controlling the motion of machines in three orthogonal axes. It has been adapted for projects including laser cutters, hole drillers, graffiti painters and oddball drawing machines.

For more complicated projects, more capable programs are needed for CAD (Computer Aided Design), CAM (Computer Aided Manufacture) and Grbl Sending.  I use Fusion 360 for CAD & CAM. This is a professional package, free to makers, that calculates tool paths and provides a simulation of the machining process. This is useful as it lets errors be detected without wasting material. The open source python program bCNC sends the Grbl to the X-carve, allows the machine to be controlled by touch screen, automates tool changing, allows cameras to be integrated into display and provides real display of tool position and progress.



