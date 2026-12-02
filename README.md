# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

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
### STEP 1: 

     Open Autodesk Fusion 360 and start a new design. Set the units to
      millimetres and save the file under the required name.
      
     Add the dimensions with Sketch Dimension, then round the corner to R3
     with the Fillet tool

  <img width="482" height="402" alt="Screenshot 2026-12-02 102045" src="https://github.com/user-attachments/assets/150eb062-e141-43ea-b4a3-1278c881d0bb" />


### STEP 2: Importing the components.

   In the same sketch, use Center Diameter Circle to make two Ø6 holes at
   the upper-left positions and Ø4 holes at the other marked points.
   
   Add the 15 mm slot with Slot (Center to Center). Place the holes and slot as shown in
   the drawing, then click Finish Sketch

<img width="340" height="481" alt="Screenshot 2026-12-02 102055" src="https://github.com/user-attachments/assets/4cc1c987-c777-4a68-9ce5-1683d138c89a" />


### STEP 3: Aligning the components

   Click Extrude and select only the outer plate profile, leaving the holes and
   slot unselected. Enter 4 mm, set Operation to New Component, and click
   OK
   Component 2, gear linkage: Start a new sketch on the Top Plane. Draw
   an R15 circle for the gear with an R3 hole at its centre. Below it, draw the
   arm with the Line tool and Tangent constraints, ending in an R5 circle with
   an R3 hole.
   The overall size should be 71.97 mm long and 31.97 mm wide.
   Add the gear teeth around the R15 circle as shown in detail A (4:1). Sketch
   one tooth using 1, 0.71, 1.54, 2.06 and 0.47 mm. Repeat it around the
   centre with Circular Pattern, remove the extra segments with Trim, and click
   Finish Sketch
   
### STEP 4: 
 
       Start a new sketch on the Top Plane.
       
       Draw an R15 circle for the gear with an R3 hole at its centre. Below it, draw the
       arm with the Line tool and Tangent constraints, ending in an R5 circle with
       an R3 hole.
       
      The overall size should be 71.97 mm long and 31.97 mm wide.
      Add the gear teeth around the R15 circle as shown in detail A (4:1). Sketch
      one tooth using 1, 0.71, 1.54, 2.06 and 0.47 mm. Repeat it around the
      centre with Circular Pattern, remove the extra segments with Trim, and clic

 <img width="340" height="481" alt="Screenshot 2026-12-02 102055" src="https://github.com/user-attachments/assets/01fbb43f-d3ec-423a-b59b-698018cba2fb" />

### step 5:

       Extrude the profile by 4 mm as a New Component, then click OK. Make the
       second gear linkage by copying (Ctrl+C, Ctrl+V) or mirroring the first, so the
       two gears mesh with each other.

 <img width="387" height="446" alt="Screenshot 2026-12-02 102103" src="https://github.com/user-attachments/assets/7633eb59-9d5d-4614-a266-9eaf84b41c5a" />

### step6:

        Extrude by 4 mm as a New Component and click OK. Copy and paste
        (Ctrl+C, Ctrl+V) to get the second link.
        
        Extrude by 10 mm as a New Component and click OK. Make the second
        finger by copying the first, or mirror it to get the opposite hand.
        
<img width="477" height="397" alt="Screenshot 2026-12-02 102109" src="https://github.com/user-attachments/assets/4eb7b7b8-c27f-4cbe-8311-5582645eb272" />

### step7:

    Assembly: Open the Assemble menu and choose Joint, then select the
              hole centres or faces to connect. Use Revolute joints for the gear linkages
              on the base plate, the links on the gear arms, the fingers, and the fingers on
              the base plate.
              Use Rigid only for parts that must stay fixed. Then use
              Motion Link or drag the arm to check that the gears mesh correctly.

<img width="325" height="433" alt="Screenshot 2026-12-02 102114" src="https://github.com/user-attachments/assets/7b91d7dd-28db-4bc0-b411-4a3168c5cc4c" />

### step8:

      Drawing: Once the assembly checks out, switch to the Drawing workspace
               and create an ISO-standard drawing. Add the front, side and isometric
               views with dimensions, plus a parts list showing Item, Qty, Part Number and
               Material (Steel). Review the views and save the drawing


## OUTPUT:

<img width="910" height="505" alt="Screenshot 2026-12-02 100014" src="https://github.com/user-attachments/assets/9ea0d915-980d-41a8-b921-b4b54e824ab4" />

<img width="892" height="642" alt="Screenshot 2026-12-02 100606" src="https://github.com/user-attachments/assets/9143bf12-1f24-43c9-9fd5-ffadaef10579" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
