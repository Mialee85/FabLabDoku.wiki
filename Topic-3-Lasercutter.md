# Lasercutter

## Card game box
To show this technology I designed a replacement box for a small card game (Start player game). Due to the nature of the game of being played before every other board game the original box is short of disintegrating.

I took measurements of the cards (57 x 88 x 16mm), added a bit of room to the left and right and a bit more to the top and bottom (60 x 100 x 20mm) so they could easily move around be taken out of the box.

In addition I declared a variable in Fusion 360 for the material thickness, which would be 3mm, so I could easily change that throughout the entire model if necessary.
![variable](Parameter.png)

Being a basic shape the box was designed by 3 rectangles, all containing of the measurement plus one or two times the variable, as the box has an open lid on top.
![Basic shape](Kartenbox_Skizze1.png)

The sketch was extruded to material thickness and then another sketch was made on the surface. First I projected the 3 shapes onto the sketch plane, so I had lines for the extrusion enclosers. ![Project symbol](Kartenbox_Project_Symbol.png)

Afterwards Offset ![Offset icon](Kartenbox_Offset_Symbol.png) was used to shift the outlines 3mm (material thickness) inwards, using once more the variable for that. ![Offset usage](Kartenbox_Offset_Skizze1.png)

The box was supposed to assemble by making the pieces press fit. For that a single line was drawn across one piece and into the 3mm border of the next one. This was multiplied by using a rectangular pattern, allowing to have an equally spaced arrangement of lines.

![Regular pattern icon](Kartenbox_Rectangular_Symbol.png)
![Regular pattern](Kartenbox_Rectangular1.png)

 This resulted in small rectangles all over the borders of the three pieces. A careful selection of those for negative extrusion resulted in the finished pieces. ![Finished parts](Kartenbox_Finished_Files.png)

 By using an addon for Fusion 360 (DXF for lasers) the pieces were turned into dxf files for the lasercutter. The small program also took care of the kerf of the lasercutter, which was set to 0.2mm. Front and back as well as 2 sides and the bottom were cut out of 3mm MDF material and assembled by pushing them together lightly and then using a hammer and a trash piece to cover to finally push them entirely together. Using the lasercutter the front also got engraved with the name of the game for easy recognition. ![Finished project](Kartenbox_Picture.png)
 
 To get rid of the burned sides the case can be sanded down with 240 grid sand paper. Put the paper onto the work bench and move the box across it for best results.