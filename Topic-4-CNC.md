# CNC machining

## Design
For this week's task a three dimensional object should be created, resulting in something that could be made with a 3 axis CNC mill. A 100 x 100 x 60 mm block of styrofoam has been handed out as material for that task.

I designed a simple star form, using 2 construction lines and a circular pattern. ![Star Sketch](StarSketch.png) End points got connected and rounded so that the basic form was complete. Another sketch 20 mm above the original one with a center point was added and then the loft command ![Loft Symbol](LoftSymbol.png) was used to extrude the star towards that point, resulting in a three dimensional star.
![Final Star](Star3D.png)

Finally the star was put onto a rectangular block to lift it up, so that the milling wouldn't need to remove 40 mm of foam first.

## Machining
After switching to manufacturing in Fusion 360 the machine was set up and tools were selected to produce the star in a two step process. As a first step the basic shape would be machined with a 6mm cutter, leaving a 0.5mm extra material that would be removed in the second step with a 4mm ball cutter for a smooth finish.
![Path 1](CNC_Rough.png)
![Path 2](CNC_Fine.png)

Fusion calculates and gives out a NC program for the machine and with that manufacturing can begin.
![Rough material removal](CNC1.jpeg)
![Begin fine detail](CNC2.jpeg)
![End of production](CNC3.jpeg)