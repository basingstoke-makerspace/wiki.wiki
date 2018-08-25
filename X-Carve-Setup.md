### Starting up

* The X-Carve, router and vacuum cleaner are powered from the double power socket on the wall to the left of the machine.

### Computers and software

Note... there are advantages running software from a personal computer, see [[Running X-Carve from a personal laptop]].

   * If you do not have a laptop, use the 'Makerspace' login on the PC next to the X-Carve.
   * The computer is usually left switched on. Just switch on the monitors.
   * If the computer has been switched off it can be switched on by pressing the blue circle on the front.
   * The password is on the wall adjacent to the X-Carve.
   * The computer is currently connected to the wi-fi BadHack2.
   * When finished just switch off the monitors

### Hardware Controls

   * The white remote control individually switches:
     * 1 electronics (if red button needs to be up) 
     * 2 Vacuum Cleaner
     * 3 Router (if switch on router is on)

   * The red stop button when pressed will disable the electronics and allow the cutting head to be moved by hand.
   * Twist the red stop button clockwise to release red button to power on the stepper drivers.
   * NOTE... The red push button DOES NOT switch off the router.
   * The smaller red and blue buttons are for operation of the laser that must be switched on by a key inserted at the front left of the power supply.
   * The grey USB cable from the computer or laptop connects into the side of the power supply box

### Machine set-up 

The machine can be set up using either Easel or bCNC software


<table><tbody><tr><td> 

## Easel set-up

***

* Use a browser to go to  [https://www.inventables.com/technologies/easel](https://www.inventables.com/technologies/easel) 
* Login to Inventables (you need to create a free account)
* Click on  "Explore  Easel"
* Click on machine tab and setup machine.
* Create new project or open existing project.
* or [Import Fusion-360  G-Code](https://inventables.desk.com/customer/portal/articles/2828092?)  into easel.

</td><td>

## bCNC setup


***

* [Video on how to use bCNC](https://www.youtube.com/watch?v=9Qz3VK0M1Rg). 
* [bCNC wiki manual](https://github.com/vlachoudis/bCNC/wiki)
* Click bCNC.bat on desktop.
* File menu > Click on cable icon to connect (if it fails unconnect/connect USB and retry)


</td></tr></tbody></table>


SET PYTHONPATH="C:\Program Files (x86)\Cura_15.04.6\python" 
cd C:\Program Files (x86)\Cura_15.04.6
@python\python.exe -m Cura.cura %*

C:\Users\Steve\Desktop>SET PYTHONPATH=""

C:\Users\Steve\Desktop>"C:\Program Files\Blender Foundation\Blender\blender.exe