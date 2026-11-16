**English** · [Русский](Drawing-Geometry-RU)

![Show draws a solid, a box, a line and a point over a wall](https://github.com/Samveyil/RevitDevKit/raw/master/assets/show-geometry.png)

Checking geometry by eye beats reading coordinates. DevKit draws it over the model using Revit's temporary graphics: nothing goes into the document and there's nothing to undo.

It can draw a point, a curve or an edge, a face, a solid, a mesh, a bounding box, an element, its location, or a list of any of these. Faces are see-through with outlined edges, a point is a small cross.

## In a script

```csharp
Show(S0);                          // the next colour of the palette
Show(wall.ToSolid(), Red);         // in red
Show(axis, Blue, "axis");          // in blue, labelled in the console
ClearShown();                      // remove everything drawn
```

Colours: `Orange`, `Green`, `Blue`, `Red`, `Purple`, `Teal`, or any `new Color(r, g, b)`. Without a colour each call takes the next one. The console lists what each call drew.

## In your add-in

No reference to DevKit needed. Just write geometry to `Debug`:

```csharp
Debug.WriteLine(wall);                    // the next colour
Debug.WriteLine(wall.ToSolid(), "Red");   // in red
Debug.WriteLine(axis, "Blue: axis");      // in blue, labelled "axis"
Debug.WriteLine(openings);                // a list of elements, curves or points
```

The second argument is the colour, a label or both: `"Red"`, `"Red: label"`, `"#FF8000"`, `"label"`. Anything that isn't geometry is printed as text, and `ElementId` is still printed as a number.

Without DevKit, these calls only write the object's name to Visual Studio's Output window, and Release builds drop `Debug` calls entirely. Use `Trace.WriteLine` if you want drawing in Release too. Draw only from the Revit API thread.

## Clearing

Drawings are cleared before each run from DevKit while **Чистить виды** (clear views) is ticked in the console header, and by the clear-views button next to it. Untick it to keep drawings between runs and compare: the next run continues with the next colours.

The **Примеры** (Samples) menu has a ready example.
