### G-Code commands are the basic language that is used to control milling machines and laser cutters. The Gcode can be created by Easel or Fusio-360.

There are commands to set up the X-Carve:

$$ (view Grbl settings)
$# (view # parameters)
$G (view parser state)
$I (view build info)
$N (view startup blocks)
$x=value (save Grbl setting)
$Nx=line (save startup block)
$C (check gcode mode)
$X (kill alarm lock)
$H (run homing cycle)
~ (cycle start)
! (feed hold)
? (current status)
ctrl-x (reset Grbl)

There are commands to tell the X-Carve how to move to make your item...

	G0 Rapid Move	
	G1 Linear Move
	G2, G3 Arc Move
	G4 Dwell
	G5 Cubic spline
	G7 Lathe Diameter Mode
	G8 Lathe Radius Mode
	G10 L2 Set Coordinate System
	G17 - G19.1 Plane Selection
	G20, G21 Units
	G28, G28.1 Go to Predefined Position
	G30, G30.1 Go to Predefined Position
	G33 Spindle Synchronized Motion
	G33.1 Rigid Tapping ... etc.

For more information see...
 
* Complete list http://www.linuxcnc.org/docs/2.5/html/gcode/gcode.html
* http://www.buildlog.net/cnc_laser/cnc/gcode_comment.html


### Checking Gcode

* Check file for g61 and g64
* Make sure probe> tools > prevents M3 commands
* Must not have Must have "G1 F1000" (to set initial speed to 1000 default speed is Zero)



	