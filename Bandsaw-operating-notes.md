# Bandsaw operating notes

These notes pertain to a BAS 315 bandsaw. No claims are made regarding their general 
applicability. 

## 1. Document structure.

 These notes are divided into three areas -

 A. Parts.

 B. Adjustment and setup.

 C. Safe use.

## 2. Parts

### A. Access panels, wheels, and tyres

The wheels are accessed via the top and bottom access panels. The panels are opened with a coin,
washer or large flat blade screwdriver. 

The wheels are the circular aluminium things :). The tyres are the big rubber bands that 
are wrapped around the wheels. The tyres are the thing that makes the whole system work - 
they allow the motor to drive the blade, and hold the blade in place on the wheel.

The top and bottom wheels have slightly different bearings, but they are both just held in 
place with a circlip - i.e. they are relatively easy to remove if required for some reason ( 
hard to image what, but... ). 

There are several adjustments available for the wheels to control tracking and tension. The 
tension knob is the one on the top of the machine, and should be the only one that is 
regularly used. The top tracking knob and bottom tracking bolts are the other components. 

Control of tracking may be necessary when a blade has been changed. This is done, essentially,
by loosening the axles on which the wheels run, and then retightening them at a slightly 
different angle. The potential for getting this wrong is significant - if you do this, be
prepared to spend a long time getting things working properly again.

### B. The motor

The motor is the big black thing. It's a few hundred watts. The small white thing is a
starter capacitor, which sometimes needs replacing ( I have a spare ) if the machine just
won't start. 

The motor drives the wheels via a ribbed drive belt. There is a lever on the lower front 
of the machine which is connected to a screw thread which tensions the drive belt. This 
is used when changing the blade speed. There's a tensioning bearing which presses on the 
belt but is not itself ribbed.

The ribbed belt runs on two 'gears', one on the motor and one on the lower wheel, which 
each have two sets of ribbed drive surface.   

### C. The Table and fences

The table is the big lump of cast iron. Cast iron is good because it's hard and rigid. The
grooves are so that workpieces will move across it with relatively little friction.
It's strong but also also brittle - don't bash it with spanners etc if you can't move it. 

The fence rail is the aluminium extrusion that is clamped to the table in front of the blade. 
It is marked in millimetres. It's removable for blade changing purposes, via a set of four 
knobs on the underside of the table. If millimetre accuracy is critical for you, do not trust 
the offset on the fence rail - measure the distance from the blade itself with a measuring 
device.

A 'fence' is something that you use to guide a workpiece. There are three fences. The main one 
is the rip fence - this is the long one that extends from a clamp ( which secures it to the 
fence rail ) parallel to the blade. There are knobs on the clamp for alignment purposes.

The second one is the angle fence. This is attached to a guide rod which runs in one of T slots
in the table. The angle of the angle fence can be adjusted via a small lever attached to the
fence. 

You can use both the rip fence and angle fence together, just be wary of sawing the angle 
fence. 

The third 'fence' is the circle cutting attachment. This is a bent pointy thing with a holder
that bolts to the guide assembly.

The table can be tilted to make an angled cut. The relevant nut is under the table. In this
case, the rip fence should be positioned on the lower side of the table.

### D. The blade guides

The blade guides are the bearings that are present below the table ( currently broken :( ),
and above the table. There are two types, the thrust bearings behind the blade, and the 
side bearings on either side of the blade. The position of these bearings in relation to
the blade is adjustable via grub screws or clamps.

The lower blade guide should have carbon brushes fitted in place of side bearings, but they 
haven't arrived yet. 

The part of the machine that raises and lowers the upper blade guide is the 'guide assembly'.

### E. The dust port and table insert

The dust port is the cylindrical black thing at the bottom right hand side next to the motor.
It is a 100mm port, but has a vacuum cleaner adapter ( the rubber thing ) fitted. 

The table insert is the 70mm circle of perforated ABS that sits around the blade. The 
important thing to note is that it sits very close to the blade. There are various different
inserts which are suitable for different blades - too much kerf on the blade will chew up 
the insert. 

### F. The stand

The stand is the green metal part below the machine itself. This one has been attached to 
a base with wheels. The wheels have individual brakes - please let the brakes off before
attempting to move the machine, and ensure they are applied before using it.

### G. The pusher stick

A bright yellow pusher stick was provided - if you know where the original one went, please
reunite it with the machine. There's now a white pusher stick. The idea is that, if you use it, 
the pusher stick will be damaged in the event of mishap rather than your body. The converse 
is also true. The Makerspace recommends the former approach. 

## 3. Adjustment and setup

### A. Blade selection

There is a complex relationship between the size and type of material you are cutting, and 
the optimum blade for doing that cutting. 

There is one strict rule, which is that there must always be at least one tooth of the blade 
in contact with the workpiece at all times. So this is not an issue for workpieces which are
much thicker than the minimum distance between teeth, but *is* a potential issue for thinner 
workpieces. If you get this wrong, the saw will bang it's way through the work, producing a
very rough cut, with a lot of vibration, and potentially breaking teeth on the blade. This 
rule takes precedence over the blade selection table below. 

One mistake that people often make is to think that the cut will be faster if there are 
more teeth in contact with the workpiece. This is not true. In general, you should try to 
minimise the number of teeth in contact with the workpiece, because each extra tooth increases
the force you will need to exert to move the workpiece past the blade. 

This tends to slow things down. In the extreme, it may become impossible to force the blade 
into the workpiece. The longer the workpiece is in contact with the blade, the hotter things 
will get, which is always a Very Bad Thing - wood or plastic may burn, plastic may melt, and 
either melting or burning of plastic can effectively destroy the blade, in addition to producing
a crap result. 

So in general, prefer 'rough' blades to smoother ones, and be prepared to do surface finishing
afterwards if necessary.

Here is a general guide to blade selection :

|Material                      |Blade/speed                |
|------------------------------|---------------------------|
|Wood ( ripping )              |4 tpi / High               |
|Wood ( general )              |6/10 tpi / High            |
|Plastic                       |6/10 tpi / Low             |
|Non ferrous metal ( thin )    |10/14 tpi, 18 tpi / Low    |
|Non ferrous metal ( thicker ) |6/10 tpi, 10/14 tpi / Low  |

Wood 'ripping' means cutting along the grain, rather than across it. Plywood cutting falls 
under the heading of 'Wood ( general )', although the use of many plys means a lot of 
epoxy is being cut, and burning may occur - if this happens, treat the material as per
'Plastic' and reduce the blade speed.

Plastic or metal swarf is problematic for different reasons. 

Plastic swarf will melt if it gets hot, and tends to get static charged, which means it will
stick to anything.

Metal swarf will increase the wear of components ( which are generally made of aluminium
except for the table itself ), and stick in the teeth of the blade, contaminating plastic/wood 
workpieces.

Resinous wood is also problematic, because the resin eventually clogs up the blade.

For all of these reasons, cleaning the machine up afterwards is very important. 

In the case of metal cutting in particular, the machine needs throughly decontaminating, 
including cleaning the tyres ( because they are just rubber, and metal swarf will degrade them
quickly as well as giving rise to traction problems ) . Just vacuuming around the outside of the
machine is not sufficient. All metal swarf should be removed from the inner compartments and 
around the upper and lower blade bearings. Clean the tyres by rotating the wheels by hand and 
gently scraping off the swarf with the edge of a ruler or similar, taking care not to cut the 
rubber.

### B. How to change a blade

The blade is changed by :

1. Open the top and bottom access panels.
2. Ease off the blade tension knob until the blade is loose.
3. Remove the fence rail from the table.  
4. Carefully ( because the blade has pointy bits... ) jiggle the blade around until it is free of 
the machine. The tricky bit is usually getting it free of the upper blade guide support. Handling
of a blade during blade changes is the only time when using a bandsaw that the use of gloves may 
be safer than not using them.
5. Reverse this procedure to position a different blade on the tyres.
6. Tension the blade. 

   A thicker blade will require more tension than a thinner one, and vice versa. Tension the 
   blade gradually. As you are tensioning the blade, rotate the wheels by hand to let the blade 
   settle into it's running position. You want it to sit naturally in a central position on the 
   tyre, with the teeth also over the tyre. If the wheels are correctly aligned, and the tension 
   is correct, this should happen pretty quickly ( a few tens of revolutions of the wheels ). 
   
   When you think the blade is located on the tyre and appears to be stable, *close the access 
   panels*, make sure that the blade guides are *not* in contact with the blade, and run the 
   machine for a few seconds. The blade should stay on the wheels and not wander backwards or 
   forwards. If it does wander, and does not find a stable position with the blade fully on the 
   tyre, reinstall the blade but apply slightly greater tension before running the machine.
 
7. Set the guide bearings
 
   When the blade is running stable, adjust the guide bearings. The rear thrust bearings should be 
   approx. 3mm from the rear of the blade, and the side bearings should be 1-2mm from the blade.

   NB - do not use the guide bearings to try forcing the blade to stay correctly located on the 
   tyre. This plan, although cunning, will not work. Instead, it is highly likely that at some 
   point the blade will work it's way off the tyre at high speed. This is a Bad Thing. 
 
8. Reattach the fence rail

### C. How to change the blade speed

   The blade speed is changed by moving the ribbed belt from one gear position to the other on each
   gear, i.e. there are only 2 possible configurations.
   
   1. Open the lower access panel
   
   2. Release the tension on the drive belt by turning the tensioning lever on the lower front of 
      the machine. 
      
   3. Move the drive belt. Make sure all of the ribs of the belt are engaged on each gear. 
   
   4. Retension the drive belt using the tensioning lever. Turn the lower wheel by hand and 
      ensure there is no belt slippage. 
   
   5. Close the lower access panel
   

### D. Use of fences

The rip fence is intended to help make long straight cuts. But it will go horribly wrong if 
fence is misaligned and you try to make your workpiece follow the fence, because then the 
workpiece will be forced to move *across* the blade, in effect twisting it, and this is 
always a problem. 

So do pay attention to aligning the fence if you are making long cuts. The fence is aligned by
adjustment of the knobs which are attached to the fence clamp. In effect, the central knob
acts as a pivot point, and the fence can be 'rocked' about that point to correct a few degrees
of error. Note that the fence is not perfectly rigid - you need it to be aligned when you are 
exerting force on it, so bear this in mind when setting up. 

Cuts with the angle fence suffer from one particular risk, which is that part of the angle 
fence may intersect with the upper guide assembly or even the blade. Therefore do a 'dry run'
without the workpiece present before doing the actual cut. 

The angle fence has another particular problem, which is that pushing a workpiece when set at 
an angle will also tend to cause the workpiece to move across the blade. This can be avoided by
clamping the workpiece to the fence, and starting the cut very slowly until a channel is 
established. This is highly recommended. If clamping is not possible, consider using the rip 
fence to act as a limit on the other side of the blade. 

### E. Tilting the table

The table can be tilted up to 45 degrees. There is an angle indicator underneath the table, but
the important angle is the angle the table is actually making with the blade, which you should
check with a suitable measuring device. The greater the angle, then for a given workpiece height
the more blade you will need to expose. 

Exposing more blade means a less rigid blade. So the main problem with angle cutting is avoiding
putting too much force on the blade. If possible, support the workpiece by using the rip fence 
on the lower side of the table. The geometry of the fence and table puts limits on the use of the
fence on the upper part of the table. Alternatively, use the angle fence in the T slot with the 
workpiece clamped to it. 

Manual support of workpieces ( such as when using the rip fence on the upper part of the table )
is **not** recommended for safety reasons, since the tilted table makes slipping or twisting of
the workpiece more likely. 

## 4. Safe use 

### A. Minimising risk by safe setup.

The main risks of bandsaw use can be mitigated by correct setup before attempting to make a cut. 

1. Ensure that the correct blade and speed have been selected, and that the access panels are 
   closed.
2. Set the upper blade guide to minimise blade exposure. 
3. Ensure that the fences are correctly aligned.
4. If the table is tilted, ensure the rip fence is located on the lower side of the blade. 
5. Ensure that you can reach the 'Off' button during all stages of the cutting process.
6. Ensure that the brake is applied on each wheel of the stand before cutting. 

### B. Forces and their directions - avoiding pushing body parts into the blade.

Ask yourself the question 'if the workpiece were suddenly to disappear, would any part of 
my body be heading towards the blade ?'. 

If the answer is 'yes', consider using a pusher device and/or repositioning your hold on 
the workpiece. 

### C. How to tell you're doing something wrong ( while you still have all your fingers ) 

If any of the following conditions arise, you may need to adjust the machine or reconsider the 
job you are attempting.

#### 1. Burning or melting. 

Stop at the first sign of burning or melting. These effects indicate that a different blade 
and/or speed is required for the cut, and/or that there is an alignment problem of some sort, 
possibly with the fence. Clean the machine before restarting.

#### 2. Large force required to move the workpiece.

This means that the blade is not suitable for this cut. Try using a blade with fewer teeth.
In general, do not rely on the thrust bearing to allow you to push the workpiece harder. The
thrust bearing is there to limit the blade travel to an amount that will not push it off the
tyres. Once the blade makes contact with the thrust bearing, do not push any harder. Applying
too large a force can also cause the blade to twist, which will be a Bad Thing. 

#### 3. Splintering/fracturing of the workpiece 

This is only ever a problem for thin ( 4/5mm or less ) pieces of wood or brittle plastic. It 
may indicate that rule 1 ( only ever use a blade that guarantees one tooth will be in contact
with the work ) is not satisfied. Consider using a blade with a higher tpi count. 

#### 4. The cut is not straight

Assuming that you are cutting to a mark, then if the cut wanders away from this mark there 
are a few things to consider. Firstly, you should stop cutting immediately ! The situation is 
very unlikely to correct itself naturally. 

Unfortunately, a cut that has wandered off line is often not correctable, and often means 
using a new workpiece. However, if you can cut away one side of the incorrect cut, so that the 
blade is not being held in an incorrect orientation by the workpiece itself, you may be able to 
start again. Another approach to achieve the same effect is to use a blade with a much greater 
kerf to widen the original cut, before reverting to the original blade ( having fixed the root 
cause of the problem, see below ). 

You may need to adjust the alignment of your guide. Also check the blade tension - if it is 
too low, the blade will be more inclined to wander. Wandering is more likely to occur under 
high loads, and a high load may indicate that you have not selected an approprate blade or 
speed. 

### D. Dust extraction

Always use dust extraction. The vacuum should be on the low suction setting, and should not
indicate a stall ( the red indicator should not show ). 

### E. Cleaning the machine

1. Use the vacuum to clean out the upper and lower wheel assemblies. 
2. If the blade is clogged, try doing a short cross-cut of some low-resin wood, or ( with the
   blade not moving under power ! ) use a wire brush to clean the blade.
3. Use the vacuum to clean underneath the table around the lower blade guide.
4. Check the tyres. If there is significant accumulation of crap on the tyres, use a stiff,
   non-metal brush or scraper to remove the crap. 

### F. Personal Protective Equipment

1. Wearing goggles or a face shield is recommended. 
2. Wearing gloves of any sort whilst operating the machine is **not** recommended, in case 
they cause a finger to be drawn in to the blade. 
3. Wearing ear defenders is optional. The machine is not especially loud, nor is the 
vacuum, so this is a matter of personal preference.

   
   




