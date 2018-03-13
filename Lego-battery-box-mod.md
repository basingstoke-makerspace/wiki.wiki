# Lego AAA battery box conversion to Li-ion
## Why?
The LEGO Power Functions AAA Battery Box (88000) is used to power my kids' train set. The problem with this battery box is that it takes 6 AAA batteries, and only runs for about an hour or so on a set. Then the model needs partially disassembling to remove the box, and a suitable screw driver to get the batteries out.

Using NiMH rechargeable works OK, but they take a while to charge, and frequently get damaged. Since there are six cells in series, it is common for the weakest cell to get discharged so much its voltage becomes negative.

Lego have a rechargeable Li-ion battery box, but if costs over £40, and another £25 for the AC adapter.

## What?
One day I found an interesting product. A pp3 9V battery with a Li-ion cell inside. This has three desirable features:
1. A build in DC-DC converter that always generates 9V even though the voltage of the cell in the battery changes from 4.2V to about 3V. So for a Lego train, it will always go the same speed up until it runs out of power.
2. A USB socket for charging. Just about every room in my house has a USB charger now, so it does not need a specialised charger. Also only one piece needs to be removed from the train to plug the charging cable in.
3. The battery will switch off when it runs out of power, so it protects itself from over discharge.

The Lego AAA battery box consists of three main parts. The Lid with the power switch, the outer box, and the battery holder. So the plan is to replace the 6 x AAA holder with a pp3 holder.
![AAA battery holder](../raw/master/images/LegoBat-Holder1.jpg) {:height="256px" width="256px"}
![AAA battery holder](../raw/master/images/LegoBat-Holder2.jpg) {:height="256px" width="256px"}

I bought the battery, and hacked it into the shell of the battery box with lumps of blu-tack and tape to hold it together. With the reduced weight and increased voltage, it worked well. Maybe too well, as the train now derails itself around corners at maximum speed if it is not pulling lots of carriages.

## How?
I used [OpenSCAD](www.openscad.org) to designed a part to replace the AAA battery holder with something that would hold the pp3 battery, and fix the lid to the outer box.

Having designed the part I printed using the recently installed LulzBot Taz 3D printer.

The support material worked well, and was fairly straight forward to remove. The holes came out a bit small, and needed enlarging with a drill. Unfortunately I was a bit over enthusiastic and destroyed one of the screw holes.

I was a bit lazy to model the notches required for the part to mate cleanly with the lid, so I marked up the locations and made a quick cut with a hacksaw. Something I forgot about was the charging indicator LED on the battery. It was quick work to add an oversized hole in the battery holder for the light to shine through.

With the battery now in place I made holes in the outer box for the microUSB connector and the charging LED.

The pp3 battery connector was removed from something in my junk pile. Stripped down to the bare essentials, and soldered to the control board of the battery box. 

It was a bit fiddly trying to insert the battery once the lid was in place so I ended up fitting the battery first and then screwing the lid on.

Once it was all assembled, the changes were hardly noticeable from the original product.