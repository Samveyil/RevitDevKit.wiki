**English** · [Русский](Console-RU)

![Console](https://github.com/Samveyil/RevitDevKit/raw/master/assets/console.png)

Everything scripts and DLL commands write ends up here: `Console.WriteLine`, `Debug.WriteLine`, `Trace`, and exceptions with their stack traces.

The console is a Revit pane of its own, and the same console sits at the bottom of Script Editor. The **Console** button on the ribbon shows or hides the pane.

## Header

- Clear (Ctrl+L), copy, and clear what was drawn on the views.
- **Чистить консоль** (clear console): clear before every run.
- **Чистить виды** (clear views): remove what `Show` and `Debug.WriteLine` drew before every run. See [Drawing geometry](Drawing-Geometry).
- **Тихий режим** (quiet mode): Revit warnings go to the console only, without dialogs. Errors are still shown by Revit.
- **Автопрокрутка** (auto scroll), **Время** (timestamps) and **Стек вызовов** (call stacks, plus other debug lines) set how output is shown. In Script Editor they sit in the **Вид** (view) menu to save space.

These settings apply to runs from both Script Editor and Add-in Explorer, and they're shared: change one in the editor and the pane follows.
