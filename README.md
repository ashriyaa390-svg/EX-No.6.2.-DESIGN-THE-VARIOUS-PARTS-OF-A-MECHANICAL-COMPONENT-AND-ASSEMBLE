# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
1. Open Fusion 360 on the computer and create a new design file and save it as Ex: 6.2.
2. Click on Create Sketch and select the XY Plane to start drawing the seat.
<img width="646" height="770" alt="create sketch" src="https://github.com/user-attachments/assets/8ecacd4e-2b2b-44ae-ae0b-c5156748766b" />

3. Draw a rectangle of 35 mm width and 43 mm depth for the seat using the Rectangle tool.
<img width="1001" height="555" alt="rectangle" src="https://github.com/user-attachments/assets/ce430bb7-74ba-44dc-ae61-dc8a3fb5f141" />

4. After the sketch is correct, click on Finish Sketch to close the 2D drawing.
<img width="477" height="247" alt="finish sketch" src="https://github.com/user-attachments/assets/b312f577-838d-4ae5-bef4-be2c1ee65c46" />

5. Click on the Extrude tool, select the rectangle and give the distance as 6 mm and click OK to create the seat.
6. Create a new component and name it as Leg, create a sketch and draw a rectangle of 6 mm x 6 mm for the leg cross-section.
7. Click on the Extrude tool, select the rectangle and give the distance as 40 mm to create one leg.
<img width="670" height="792" alt="extude" src="https://github.com/user-attachments/assets/8e86e6ec-8c3c-4c32-82b4-eca7a9bf5aa4" />

8. Copy the same leg and place 4 legs below the seat, such that the front gap is 35 mm and the side gap is 43 mm.
9. Create a new component and name it as Back Post, draw a rectangle of 6 mm thickness and 56 mm height for the back post.
10. Extrude it, give a slight slant at the top as shown in the side view, and apply Fillet of R2 and R3 at the top corners.
<img width="673" height="722" alt="fillet" src="https://github.com/user-attachments/assets/53b9fc22-52ed-4506-870a-7d90fbbd12f2" />

11. Copy the same back post and place 2 posts on the back side of the seat, and check that the gap between the two posts is correct.
12. Create a new component and name it as Rail, draw a rectangle for the lower rail with 4 mm thickness.
13. Place the lower rail 20 mm above the seat, between the two back posts, and Mate it.
14. In the same way, draw a rectangle of 4 mm thickness for the upper rail and place it 16 mm above the lower rail and Mate it.
15. Check that there is a 12 mm gap from the upper rail to the top, and the total height is 40 + 6 + 56 = 102 mm.
16. Assemble all the parts one by one in the Assembly using the Bottom-Up approach, keeping the Seat as the base and Mating all parts.
17. Click on Isometric View and check the full 3D chair, all 4 legs, seat, 2 back posts and 2 rails should be in the correct position.
18. Go to File, New Drawing, From Design, place the Front View, Side View and Isometric View, give all dimensions like 12, 4, 16, 4, 20, 35, 56, 6, 40, 43, 64, fill the title block and save the file.
<img width="330" height="397" alt="draw" src="https://github.com/user-attachments/assets/841303de-3859-4e33-aa1f-47d3fee183bc" />

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="597" height="662" alt="Screenshot 2026-11-29 130558" src="https://github.com/user-attachments/assets/336e8353-eecd-477b-b2be-92764ba9e65b" />
<img width="1012" height="705" alt="Screenshot 2026-11-29 123732" src="https://github.com/user-attachments/assets/8d17cd18-b711-494d-9757-78031d3e48d9" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
