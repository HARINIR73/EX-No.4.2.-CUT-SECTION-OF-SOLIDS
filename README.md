# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:4.11.26

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP 1: Create and save a new design
1. Open Autodesk Fusion.
2. Select File > New Design.
3. In the Browser, expand Document Settings.
4. Check the active units. If your assignment uses millimeters, click the units and choose Change Active Units > mm.
5. Select File > Save and give the design a name, such as Goblet.
   
STEP 2: Choose the sketch plane
1. Select Create Sketch.
2. Select the XZ plane or another vertical origin plane.
3. The sketch should appear as a flat vertical view, with the origin where the vertical and horizontal axes cross.
4. If the view is angled, click the appropriate face of the ViewCube to look straight at the sketch plane.
5.<img width="292" height="227" alt="Screenshot 2026-11-17 203411" src="https://github.com/user-attachments/assets/eecd2845-fbc3-4ede-8fb5-a2d543160e72" />
   
STEP 3: Draw the revolve centerline
1. Select Create > Line.
2. Draw a vertical line upward from the origin.
3. Select the line and mark it as Construction in the Sketch Palette.
4. This line is the goblet’s center axis. The profile you draw will sit to one side of it, and Fusion will rotate that profile around the line.
5. If the line is not vertical, apply a vertical constraint or dimension it so it is vertical.
   
STEP 4: Plan the half-profile
You will draw the goblet’s side cross-section on one side of the centerline. The outline should include the base, stem, outside of the bowl, rim, and inside of the bowl.
1. Keep the entire profile on one side of the construction centerline.
2. Begin at the centerline along the underside of the base.
3. Draw outward to form the base.
4. Continue upward and inward to form the stem.
5. Continue upward and outward to form the bowl’s outer wall.
6. Go over the rim and draw back down along the bowl’s inner wall.
7. Finish by connecting the inside of the bowl to the stem area.
8. Make sure the lines and curves form a closed, shaded region before finishing the sketch.
9. <img width="456" height="473" alt="Screenshot 2026-11-16 212801" src="https://github.com/user-attachments/assets/fd24b627-6ec1-41d4-88a3-0bd229dd6010" />

STEP 5: Sketch the base cross-section
1. Select Create > Line.
2. Start at the origin or at a point on the centerline near the bottom of the goblet.
3. Draw a short horizontal line outward. This sets the underside radius of the base.
4. Draw a line upward to create the outer edge thickness of the base.
5. Draw another line inward to form the top surface of the base.
6. Continue the outline toward the stem.
7. Use D for Sketch Dimension to set the base radius and thickness if your assignment gives those measurements.
8. Keep the base profile relatively shallow compared with its width, as in the image.
9.<img width="705" height="225" alt="Screenshot 2026-12-06 182510" src="https://github.com/user-attachments/assets/ab89375b-5a16-4aba-9923-7b0cbabe8071" />

STEP 6: Sketch the stem cross-section
1. From the top surface of the base, draw a narrow vertical profile for the stem.
2. Draw one side of the stem upward.
3. Draw a short line across the top of the stem.
4. Draw the other side downward to connect back toward the base profile.
5. Use D to set the stem height and radius or diameter if those values are available.
6. Check that the stem profile touches the base profile so the finished revolve will join them.
   
STEP 7: Sketch the bowl’s outer wall
1. From the top of the stem, begin the outer curve of the bowl.
2. Select Create > Arc or Create > Spline.
3. Draw a smooth curve that widens as it rises from the stem.
4. Continue the curve outward and upward to create the rounded lower part of the bowl.
5. Near the top, bring the curve upward to the bowl’s rim.
6. Keep the overall bowl broad and rounded, like the reference image.
7. If the curve has sharp corners, adjust its points or apply a tangent constraint so it transitions smoothly.
   
STEP 8: Sketch the rim
1. At the top of the outer bowl wall, draw a short line outward to represent the rim’s thickness.
2. Draw a short line back inward to start the inner wall.
3. Keep the rim thickness small and consistent.
4. Use a dimension if your assignment specifies the rim thickness.
5. Avoid crossing the outer wall or the inner wall.
   
STEP 9: Sketch the bowl’s inner wall
1. From the inner edge of the rim, draw a smooth curve downward toward the stem.
2. Use Arc or Spline to create the inside surface.
3. Make the inner wall follow the general shape of the outer wall while leaving material between them.
4. The inner curve should end near the top of the stem or bowl bottom.
5. Connect the inner wall back to the stem profile with a short line or curve.
6. Check that the inner bowl is open at the rim and has a closed cross-section behind it.
   
STEP 10: Dimension and constrain the profile
1. Press D and add dimensions for the goblet’s overall height, base radius, stem height, stem thickness, bowl radius, bowl depth, and wall thickness if you have those values.
2. Apply horizontal and vertical constraints to straight edges where appropriate.
3. Apply tangent constraints where a straight segment meets a curve and you want a smooth transition.
4. Keep the left-to-right outline of the cross-section from overlapping itself.
5. Make sure the profile is a single closed region. Fusion should shade the region when you move the pointer over it.
6. Select Finish Sketch.
7.<img width="435" height="256" alt="image" src="https://github.com/user-attachments/assets/759acbf9-624a-4bb7-a12b-b00d510f8d8e" />

STEP 11: Revolve the profile
1. In the Solid workspace, select Create > Revolve.
2. For Profile, select the shaded cross-section.
3. For Axis, select the vertical construction centerline.
4. Set Angle to 360°.
5. Set Operation to New Body.
6. Review the preview. It should show the base, stem, and bowl forming one rotationally symmetric shape.
7. If the shape is inside out or does not look right, cancel and edit the sketch before trying again.
8. Select OK.
   
STEP 12: Inspect the bowl opening
1. Rotate the model to look into the top of the bowl.
2. Confirm that the inside is hollow and the rim is open.
3. If the bowl became solid, edit the sketch and make sure the cross-section follows both the outer wall and inner wall before closing.
4. Check that the wall is thick enough to remain visible.
5. If needed, edit the sketch dimensions or curves and let Fusion update the Revolve feature.
6. <img width="856" height="187" alt="Screenshot 2026-11-16 213207" src="https://github.com/user-attachments/assets/45a33da5-092e-42ed-9558-b9042843438d" />

   
STEP 13: Refine the edges
1. Select Modify > Fillet if you want to soften a sharp edge.
2. Select a rim or base edge.
3. Enter a small radius and check the preview.
4. Avoid a fillet so large that it changes the bowl opening or makes the stem too thin.
5. Select OK if the preview looks right.
6. You can skip this step if the revolved profile already has smooth transitions.
7.  <img width="695" height="497" alt="Screenshot 2026-11-16 213522" src="https://github.com/user-attachments/assets/94e2ec81-76a1-4ec7-8282-dc42fe9b704e" />

   
STEP 14: Review and save the finished goblet
1. Use the ViewCube to inspect the model from the front, top, and isometric views.
2. Check that the base is wide and flat.
3. Check that the stem is centered and joins both the base and bowl.
4. Check that the bowl is rounded, hollow, and open at the top.
5. Press Ctrl+S or select File > Save.



## INPUT:
<img width="668" height="606" alt="Screenshot 2026-11-16 212045" src="https://github.com/user-attachments/assets/845d5f4b-0450-4a46-85b5-5ac12eb78b5a" />



## OUTPUT:
<img width="995" height="662" alt="Screenshot 2026-11-16 212335" src="https://github.com/user-attachments/assets/f6af4f3e-d99a-40f0-97cf-4278dbc465a2" />


## RESULT:
Thus, the cut section for solid model is created.


