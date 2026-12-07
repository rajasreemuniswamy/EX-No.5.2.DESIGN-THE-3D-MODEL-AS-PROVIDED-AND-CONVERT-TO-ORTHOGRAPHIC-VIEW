# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:17.11.26

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Open Autodesk Fusion 360 and create a new design. Go to Document Settings and select Hybrid Design as the design type to create the model using separate components.
<img width="522" height="162" alt="Screenshot 2026-11-29 145423" src="https://github.com/user-attachments/assets/d186c714-6397-4e85-842c-fb8934add48b" />

2. Select New Component and name it Base. Choose the XY (Top) plane and click on Create Sketch to begin drawing the base profile.

3. Select the Rectangle tool and draw a square with its centre at the origin. Use the Sketch Dimension tool to set both the length and width to 30 mm.

4. Click on Finish Sketch and select the square profile. Choose Create → Extrude and enter 4 mm as the extrusion distance to form the base plate.

5. Select the bottom face of the base component and create a new sketch. Draw four small square profiles at the corners using the Rectangle tool. Set the dimensions of each square to 2 mm × 2 mm.
<img width="263" height="157" alt="Screenshot 2026-12-06 143609" src="https://github.com/user-attachments/assets/3acf9512-25ca-48e8-9513-f4ae2802c6ae" />

6. Finish the sketch and select all four square profiles. Use the Extrude command with a distance of 2 mm and select the Cut operation to create slots for fitting the legs.

7. Click on New Component and name it Leg1. Select the XZ plane and create a new sketch to draw the leg profile.

8. Use the Rectangle tool to draw a vertical rectangular profile. Apply dimensions of 30 mm for the length and 2 mm for the width using the Sketch Dimension tool.

9. Click on Finish Sketch, select the rectangular profile and use the Extrude command. Enter 2 mm as the extrusion distance to create the first leg with a 2 mm × 2 mm cross-section and a length of 30 mm.
<img width="632" height="271" alt="Screenshot 2026-11-30 194030" src="https://github.com/user-attachments/assets/b1406619-7ce7-440a-8109-62e4a4a02153" />

10. Select the Leg1 component from the Browser. Use the Copy and Paste commands to create three additional copies of the same leg, making a total of four legs.

11. Position the four legs at the respective corners of the base plate. Adjust their positions so that they fit properly into the slots created on the base.

12. Open the Assemble menu and select the Rigid Joint option. Choose the appropriate faces or joint origins of the base and legs to connect them securely. Repeat the same procedure for all four legs.

13. Check the assembled model using different viewing directions. Ensure that the base plate and all four legs are correctly positioned, aligned and connected. Save the completed 3D design.
<img width="351" height="382" alt="Screenshot 2026-12-07 215311" src="https://github.com/user-attachments/assets/6bdea936-f363-4c2e-8c96-9d739e2bdeff" />

14. To generate the engineering drawing, select Drawing → From Design from the workspace menu. Choose the required drawing sheet size, standard and other necessary settings.

15. Select the Base View option and choose a suitable orientation of the assembled model. Place the base view on the drawing sheet at the required position and scale.

16. Select the Projected View option and click on the base view. Move the cursor in the required directions to generate the front, top and side orthographic views.
<img width="505" height="420" alt="Screenshot 2026-12-07 214942" src="https://github.com/user-attachments/assets/97d41611-10e2-44d5-95de-267319d17e43" />

17. Place the projected views in their respective positions on the drawing sheet. Ensure that all views are properly aligned and clearly visible.

18. Check the completed drawing for correct view arrangement and presentation. Finally, save the engineering drawing with a suitable file name along with the completed 3D model.

<img width="372" height="211" alt="Screenshot 2026-11-30 183129" src="https://github.com/user-attachments/assets/ace618f0-fc1e-4fcf-b3a2-bcfdad64e0ff" />

## RESULT:

<img width="563" height="385" alt="Screenshot 2026-12-07 215912" src="https://github.com/user-attachments/assets/d1df0b7f-0c08-4a82-b2d3-0b30a60cd9cd" />

## OUTPUT

<img width="612" height="412" alt="Screenshot 2026-12-07 215035" src="https://github.com/user-attachments/assets/97dd6f72-0df2-44e3-a3be-3fdfddd7063e" />


Thus, the given 3D model is converted into orthographic view.
