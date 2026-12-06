# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:04:12:2026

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
1. Select create sketch and choose the top plane.
### Base plate
 1. Create a new sketch on the XY plane. Draw the base plate profile using the line tool according to the given dimension. Apply the required dimension. Use the Circle tool to create the required holes. Create the horizontal slot with a centre distance of 15 mm. Apply the specified hole diameters and R3 fillet. Finish the sketch. Select Extrude and give a thickness of 4 mm. Save the component as Base Plate.

### Linkage
1. Open Autodesk Fusion 360 and create a New Design. Select Create Sketch and choose the XY plane. Draw two concentric circles at the top end. Draw another two concentric circles at the bottom end. Set the inner hole diameter to 6 mm. Set the distance between the two hole centres to 45 mm. Draw two parallel lines connecting the outer circular profiles. Make the central connecting strip 5 mm wide. Trim the unwanted portions to form one closed linkage profile. Apply the overall length of 56 mm as shown in the drawing. Finish the sketch. Select Extrude and give a thickness of 4 mm. Save the component as Linkage.

### Gear linkage
1. Select Create Sketch and choose the XY plane. Draw a circle at the upper portion with a radius of 15 mm. Draw a concentric inner circle with a radius of 3 mm for the centre hole. Keep the left curved portion smooth and create gear teeth along the right curved portion as shown in the drawing. Use the Line tool to draw two parallel lines extending downwards from the gear head. Maintain the connecting arm width according to the drawing. At the bottom end, draw a circle with a radius of 6 mm. Draw an inner circle with a radius of 3 mm to create the bottom hole. Connect the arm to the bottom circular portion and trim the unwanted lines. Use the required small tooth profile shown in Detail A to complete the gear teeth. Apply the overall height of 71.97 mm. Finish the sketch. Select Extrude and give a thickness of 4 mm. Save the component as Gear Linkage.

### Finger 
1. Select Create Sketch and choose the XY plane.Draw a circle at the upper portion with a radius of 15 mm.Draw a concentric inner circle with a radius of 3 mm for the centre hole.Keep the left curved portion smooth and create gear teeth along the right curved portion as shown in the drawing.Use the Line tool to draw two parallel lines extending downwards from the gear head.Maintain the connecting arm width according to the drawing.At the bottom end, draw a circle with a radius of 6 mm.Draw an inner circle with a radius of 3 mm to create the bottom hole.Connect the arm to the bottom circular portion and trim the unwanted lines.Use the required small tooth profile shown in Detail A to complete the gear teeth. Apply the overall height of 71.87 mm. Finish the sketch. Select Extrude and give a thickness of 4 mm. Save the component as Gear Linkage.

### Final Assembly 
1. Open a new design and insert the Base Plate. Fix it using the Ground option.
Insert the two Gear Linkage components and position them so that their gear teeth mesh correctly.
Attach the Linkage components to the gear and other pivot points using Revolute Joints.
Attach the Finger components to the outer ends using the required joints and pins.
Check the alignment and movement of all components, then save the completed assembly.

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
<img width="1133" height="596" alt="Screenshot 2026-12-06 122523" src="https://github.com/user-attachments/assets/075a15cd-3151-418e-ad00-62201d82dac0" />

<img width="1070" height="752" alt="Screenshot 2026-12-06 122501" src="https://github.com/user-attachments/assets/3e4e013e-2f61-4248-89b9-37bc86f6a1d7" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
