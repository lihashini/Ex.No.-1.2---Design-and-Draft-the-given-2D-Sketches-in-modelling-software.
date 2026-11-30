# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE

1. Launch Autodesk Fusion 360, start a New Design and save the file with the name ex1.2.

2. On the Solid tab, click Create Sketch and choose the XY plane as the sketching plane.

3. Place the origin (0,0) at the centre of the central hub; every other feature is positioned from this point.

4. From the sketch Create menu choose Circle → Center Diameter Circle and draw the R16, R32 and R40 circles centred at the origin.
<img width="372" height="508" alt="Screenshot 2026-10-12 202812" src="https://github.com/user-attachments/assets/c0d018ff-46f7-43e0-b7d4-29194ec3bfd7" />

5. Using the Line and Arc tools, draw one sector-shaped pocket in the ring between the R16 hub and the R32 circle.

6. Select Circular Pattern (quantity 6, 360°) to repeat that pocket at 60° intervals and obtain all six pockets.

7. On the horizontal centreline, draw the two middle bosses, one to the left and one to the right of the centre, with the R20 and R15 circles shown in the drawing.

8. Draw the four corner bosses 60 mm above and 60 mm below the horizontal centreline, each made of an R21 outer arc and an R15 inner circle.

9. Activate Sketch Dimension (D) and apply the two 60 mm vertical dimensions together with the radius dimensions of all circles.

10. With the Line tool, connect each corner boss to the middle boss on its side using straight tangent lines.

11. Between the upper / lower bosses and the R40 outer ring, draw the R20 concave arcs using Arc → Tangent Arc or Fillet.

12. Add Tangent, Concentric, Equal, Horizontal/Vertical and Symmetry constraints at every junction of arcs, lines and circles.
    <img width="247" height="417" alt="Screenshot 2026-11-30 203935" src="https://github.com/user-attachments/assets/b42ac930-9efa-4210-8821-f6f52c2b42c1" />

13. Apply Mirror to the half profile about the vertical centreline (and the horizontal centreline) to complete the symmetrical shape.
 <img width="307" height="215" alt="Screenshot 2026-11-30 203920" src="https://github.com/user-attachments/assets/1e552427-c61e-42b1-83b8-2f099ff19fc5" />

14. Remove surplus arcs and line segments with Trim (T), including the small gap at each middle boss; use Offset, Fillet and Move/Copy where corections are needed.
<img width="220" height="300" alt="Screenshot 2026-11-30 203908" src="https://github.com/user-attachments/assets/2b798ffb-5776-432f-9d61-526b423c3e76" />

15. Confirm that every sketch entity is black (fully constrained); add dimensions or constraints to anything that is still blue.

16. Use Inspect → Measure to check R40, R32, R16, R21, R20, R15 and the 60 mm dimensions against the given drawing.

17. Click Finish Sketch to close the sketch.
<img width="255" height="211" alt="Screenshot 2026-11-30 203854" src="https://github.com/user-attachments/assets/41f844bb-1a21-465b-8212-f4e49e2da815" />

18. From the Create menu select Extrude and extrude the profile (for example 10 mm) to get the 3-D model.
<img width="335" height="587" alt="Screenshot 2026-11-30 203647" src="https://github.com/user-attachments/assets/92d8d3be-9f3b-4bdd-88ce-3d2f052f0cdc" />

19. Go to File → New Drawing → From Design; set Standard: ISO, Units: mm, Sheet: A4, Scale: 1:1 and click OK.

20. Place the Base View (Front) on the sheet.

21. Insert all dimensions, centre marks and centrelines using the Dimension and Center Mark tools.

22. Fill in the title block (name, date, experiment number), then save and export the drawing as a PDF.
 
 
 ## SKETCH
 ![image](https://user-images.githubusercontent.com/113594316/198233336-dd9f5c19-481b-486a-928a-99c32a732f89.png)

 ## OUTPUT
 <img width="1047" height="771" alt="Screenshot 2026-11-30 203544" src="https://github.com/user-attachments/assets/a211d9dc-21b3-4095-8444-1a493bb476f4" />
<img width="568" height="618" alt="Screenshot 2026-11-30 203608" src="https://github.com/user-attachments/assets/6b19889f-1082-45b9-8d32-2d2141d58589" />

 
 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.
