# surface modeling 3

## Aim
To create the given component, a circular base that blends into a vertical upper body with a wavy (curved) top edge, using the surface-modelling tools of Generative Shape Design (CATIA / 3DEXPERIENCE).

## Tools and software
- 3DEXPERIENCE CATIA, Generative Shape Design (GSD) workbench
- Commands: Sketch, Plane, Extrude (Surface), Multi-Sections Surface (Loft), Spline, Split/Trim, Join, Fill (optional)

## Procedure
1. Open 3DEXPERIENCE and start the **Generative Shape Design** app. Create a new 3D Shape (here "3D Shape01404489 A.1"). The three reference planes (xy, yz, zx) appear in the tree.
2. **Base circle:** select the xy plane, enter the Sketcher and draw a circle centred on the origin. Give it a diameter (for example 100 mm) and exit the sketch.
3. **Base cylinder surface:** use **Extrude** on the circle to make a short surface, giving the vertical band at the bottom of the component.
4. **Offset plane:** create a plane parallel to xy at the required height above the base (for example 40 mm).
5. **Upper profile:** sketch the upper cross-section on this plane (a smaller or differently shaped closed curve such as an ellipse or rounded profile) and exit the sketch.
6. **Transition surface:** use **Multi-Sections Surface**. Select the top edge of the base cylinder as the first section and the upper profile as the second. Check that the closure points and direction arrows match so the surface does not twist. This gives the smooth, curved transition seen in the middle of the part.
7. **Upper body:** use **Extrude** on the upper profile, upward from the offset plane, to form the vertical walls.
8. **Wavy top edge:** on the yz or zx plane, sketch a **Spline** through several points to represent the wavy top outline. Extrude this spline across the body as a cutting surface.
9. **Trim:** use **Split** or **Trim** with the spline surface as the cutting element. Keep the lower part of the upper body and remove the excess above the wave. The top edge now follows the spline.
10. **Join:** use **Join** on the base cylinder, the multi-section surface and the trimmed upper body to combine them into one continuous surface.
11. Check the model with the shading and edges display mode, then **save** the part.

## Result
The surface model was created in the Generative Shape Design workbench. It has a circular base cylinder, a smooth blended transition and an upper body with a wavy top edge, all joined as a single surface.


https://drive.google.com/file/d/1PvRjNUhlz5jkbkvOFlrTym7Nla8J1VP_/view?usp=drive_link


<img width="1913" height="1078" alt="Screenshot 2026-12-10 111902" src="https://github.com/user-attachments/assets/42048815-2362-4e26-8b35-493f70c6ef22" />

