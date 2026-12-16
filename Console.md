**English** · [Русский](Console-RU)

![Console](https://github.com/Samveyil/RevitDevKit/raw/master/assets/console.png)

Everything scripts and DLL commands write ends up here: `Console.WriteLine`, `Debug.WriteLine`, `Trace`, and exceptions with their stack traces.

The console is a Revit pane of its own, and the same console sits at the bottom of Script Editor. The **Console** button on the ribbon shows or hides the pane.

## Elements and tables

A printed element looks like `Wall (Walls): Basic Wall 200 [123456]`. Click it to select it in Revit, Ctrl+click to add it to the selection. `ElementId`s and table cells with an element work too. The context menu selects all elements in the output or in the selected text.

Long table cells are cut. Hover a cell to see the whole value; copying takes it whole as well. Right-click a table to open it in Excel or save it as CSV.

In Script Editor messages wrap to the window width. `Print` and tables don't.

## Header

- Clear (Ctrl+L), copy, and clear what was drawn on the views.
- **Clear console**: clear before every run.
- **Clear views**: remove what `Show` and `Debug.WriteLine` drew before every run. See [Drawing geometry](Drawing-Geometry).
- **Quiet mode**: Revit warnings go to the console only, without dialogs. Errors are still shown by Revit.
- The bell, in the pane only: when a run from Add-in Explorer or Repeat Last opens the pane. **Only on errors**, **On errors and warnings** (the default), **On any output** or **Always**. A failed run opens it whatever is chosen.
- **Auto-scroll**, **Time** and **Call stacks** (call stacks, plus other debug lines) set how output is shown. In Script Editor they sit in the **View** menu to save space.

These settings apply to runs from both Script Editor and Add-in Explorer, and they're shared: change one in the editor and the pane follows. They're kept after Revit restarts, in `%AppData%\RevitDevKit\settings.json`, together with **Auto-transaction** and **Detailed** in the AI menu.
