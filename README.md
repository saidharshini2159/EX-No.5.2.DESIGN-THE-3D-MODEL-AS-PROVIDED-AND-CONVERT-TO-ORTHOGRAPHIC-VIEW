# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:18.11.2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

STEP-1: Start the Sketch Command
Open Autodesk Fusion 360.
Create a new design.
Select Solid > Create > Create Sketch to begin the modelling process.
<img width="676" height="707" alt="Screenshot 2026-11-16 015952" src="https://github.com/user-attachments/assets/fac81fc6-5afa-46eb-b589-c29faee5de0a" />

STEP-2: Select the Sketch Plane
Select the XZ Plane (top plane) from the Origin section.
The sketching workspace will appear on the selected plane.
Make sure the origin is visible before starting the sketch.

<img width="235" height="250" alt="Screenshot 2026-11-16 181952" src="https://github.com/user-attachments/assets/5bf0afe3-53ab-4d53-8a1b-518885bf2c06" />

STEP-3: Create the Table Top Rectangle
Select Sketch > Rectangle > Centre Rectangle.
Click on the origin and draw a rectangle of 30 × 30.

<img width="272" height="475" alt="Screenshot 2026-11-16 015558" src="https://github.com/user-attachments/assets/e8e83b03-5566-4dee-8844-861ee74526d6" />

Press Enter to confirm the rectangle.
Check that the rectangle forms a closed profile.

STEP-4: Create the Leg Squares
Select Sketch > Rectangle > Two-Point Rectangle.
Draw a 2 × 2 square inside one corner of the 30 × 30 rectangle, with its outer corner on the corner of the table top.
Draw the same 2 × 2 square at each of the other three corners.
Make sure each leg square lies fully inside the table top outline.

STEP-5: Apply Dimensions and Constraints
Select Sketch > Sketch Dimension.
Apply the dimensions: 30 × 30 (top) and 2 × 2 (each leg).
Apply suitable constraints such as Coincident (leg corner to top corner), Horizontal, Vertical and Equal (for the four leg squares).
Check that the sketch is fully constrained (the lines turn black).

<img width="532" height="408" alt="Screenshot 2026-11-16 025440" src="https://github.com/user-attachments/assets/97dbeec7-4335-4b1c-b62c-b3ecfb86b36a" />

STEP-6: Finish the Sketch
Click Finish Sketch.
Check that all the profiles are properly closed.
Stay in the Solid workspace to begin creating the 3D model.

<img width="532" height="217" alt="finish" src="https://github.com/user-attachments/assets/760e2f84-1200-4c3b-a969-e21adceaa0b6" />

STEP-7: Extrude the Legs
Select Solid > Create > Extrude.

<img width="665" height="711" alt="Screenshot 2026-11-16 020756" src="https://github.com/user-attachments/assets/e12b7652-8946-4fcf-acda-c549ec53b277" />

Select the four 2 × 2 leg squares.
Enter an extrusion distance of 30 and set the direction downward, so the legs go below the sketch plane.
Select the operation New Body and press Enter.

STEP-8: Extrude the Table Top
Select the Extrude command.
Select the 30 × 30 top profile. If the leg squares are also highlighted, hold Shift and deselect them so only the outer region is selected.
Enter an extrusion distance of 4 and set the direction upward, so the top sits on the legs (the legs are 30 below the plane, the top is 4 above it).
Select Join so that the top connects with the legs.
Press Enter to complete the operation.

STEP-9: Inspect the 3D Component
Rotate the model using the ViewCube.
Check the front, top and side views and compare them with the drawing.
Verify the 30 × 30 top, the 4 thickness, the 30 leg height and the 2 × 2 leg size.
Check that the legs are flush with the outer edges of the top.
Make corrections if any features are not properly aligned.

STEP-10: Save the Component
Click on the Save option.

<img width="697" height="423" alt="スクリーンショット 2026-12-06 100335" src="https://github.com/user-attachments/assets/cf2d053a-8b7d-4cf6-bb7b-2ee2f0542de0" />

Enter a suitable name for the component (for example, "Square Table").
Select the required location and save the design.
##INPUT
<img width="965" height="741" alt="Screenshot 2026-11-16 213820" src="https://github.com/user-attachments/assets/b7d94989-5a07-4d4a-9439-3e9ef48b4948" />


## OUTPUT
<img width="800" height="568" alt="Screenshot 2026-11-16 213527" src="https://github.com/user-attachments/assets/0b34f74b-b9b3-4c00-b4ef-c610f8932269" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.
