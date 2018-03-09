### G-Code commands are the basic language that is used to control milling machines and laser cutters. The Gcode can be created by Easel or Fusio-360.

There are commands to set up the X-Carve:

* $$ (view Grbl settings)
* $# (view # parameters)
* $G (view parser state)
* $I (view build info)
* $N (view startup blocks)
* $x=value (save Grbl setting)
* $Nx=line (save startup block)
* $C (check gcode mode)
* $X (kill alarm lock)
* $H (run homing cycle)
* ~ (cycle start)
* ! (feed hold)
* ? (current status)
* ctrl-x (reset Grbl)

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

Most probably it is the tool change M6 command. The default mode is to send the command to the controller. Grbl in this case will return an error and bCNC will stop. You can change the tool change policy in the "Probe -> Tool -> Policy"
and select to ignore the M6 commands.

From <http://www.shapeoko.com/forum/viewtopic.php?f=6&t=7122&start=10> 


G17 G90 M3 S3000 ( G17:X-Y plane selection G90:Absolute prog M03:Spindle On S:Spindle Speed:3000 )
G21 ( G21:Milimeter system selection )
G91.1 ( G91:Incremental programming )
G0 Z6.3500 ( G00:Rapid positioning )
G64 P0.0254 ( G64:Constant velocity mode P:Line Number:0.0254 )
F381.0000 ( F:Feedrate:381.0000 )
G18 ( G18:X-Z plane selection )
F254.0000 ( F:Feedrate:254.0000 )
G0 X116.5966 Y140.0000 ( G00:Rapid positioning )
F381.0000 ( F:Feedrate:381.0000 )
G1 Z-2.5400 ( G01:Linear interpolation )

Example G=code files


	