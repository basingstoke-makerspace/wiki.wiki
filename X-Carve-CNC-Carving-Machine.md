* Responsible person : Steve Davidson 
* Category: RED - No use without training
* Ownership: On loan to Makerspace by Steve Davidson

## Description

 X-Carve is an open source milling machine [Inventables](https://www.inventables.com/technologies/x-carve)that accurately moves a De-Walt 611 router with a ¼ inch collet in three orthogonal directions.  It can mill a volume of 700mm x 700mm x 65mm. It is rigid enough to [carve 3D profiles](http://www.makecnc.com/makemz3drelief.php) in plastic, wood and aluminium (although I have not yet tried the latter because of the need to install a coolant pump). Stepper motors driving the X-carve are powered by an Arduino micro-controller with a Grbl shield. 
There is an optimum speed for the milling bit where each pass of the cutting edge removes the correct amount of material without heating the tool up too much or blunting the blade The De-Walt router has adjustable speed but even the slowest speed is well above optimum. Thus, the steppers need to be operated at maximum speed, or external control of the De-Walt speed fitted.

The X-Carve manufactured by Inventables has a strong maker community that provide regular suggestions for upgrades. My machine has a laser upgrade consisting of a 2.8W laser with a constant current driver. This allows the X-carve to engrave wood, leather, acrylics, and many other materials.  It can cut thin and non-dense woods like Balsa, Basswood, thin plywood, foam and plastics.

 A dust boot not only avoids working in a fog of potentially dangerous dust but also results in a much cleaner milled surface. The time taken to mill an object can be reduced by first making a roughing pass. The replacement tool needs to be positioned exactly in three directions. An auto centre tool and suitable software routines can cut milling time considerably. The device also includes a 3W laser cutter and a pen support.

## Risk assessment

* This machine can move without warning
* The machine can generate toxic dust
* This machine can produce laser radiation

## Six steps to operate the X-Carve

1. [[Open Easel to set up the X-Carve]] 
2. [[Create your Design]]
3. [[Create and check G-code commands to operate the X-Carve]]
4. [[Use Easel, G-code sender or bCNC to send your G-code file to the X-carve]]
5. [[Set up material, tools and start position]] 
6. [[Start machining, drawing or laser cut/etching]]

**Simple projects** 
* Easel is a web-based program by Inventables  (the makers of the X-Carve) that will Lead you through the entire six stage process.

**More complicated projects**

* Easel is used only to set up the machine (stage 1).  

* CAD (Computer Aided Design), CAM (Computer Aided Manufacture) and G-Code creation(stage 2 & 3) can be carried out in [[Fusion 360]], a professional package, free to makers, that allows you to design your item, calculate tool paths and provide a simulation of the machining process. This is useful as it lets errors be detected without wasting material. Other programs can also be used to generate the design

* The open source python program bCNC (stage 4,5,6)  can send the G-code to the X-carve, allow the machine to be controlled by touch screen, automate tool changing, allow cameras to be integrated into display and provide real display of tool position and progress.



