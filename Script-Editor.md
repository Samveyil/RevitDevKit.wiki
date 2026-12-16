**English** · [Русский](Script-Editor-RU)

![Script Editor](https://github.com/Samveyil/RevitDevKit/raw/master/assets/script-editor.png)

Write code, press F5, and it runs in the current document. A few lines are enough. DevKit wraps them in a class and adds the usual `using`s for System, LINQ, the Revit API and [BIMPlugins.ExtStorage](https://github.com/Samveyil/BIMPlugins.ExtStorage), so extensions like `ToElement()` or `ToPoint(LocationType.StartPoint)` just work.

If the file declares a class, it's compiled as is. That's handy for trying a regular `IExternalCommand` or a class with `Main(Document doc, UIApplication uiapp)`.

To use a library Revit doesn't load, reference it at the top:

```csharp
#r "D:\Libs\MyHelpers.dll"
```

## Toolbar

- **Run**, F5: compile and run.
- The bug button, Ctrl+F5: run under the debugger, see [Debugging](#debugging).
- New, open, save, save as.
- Undo and redo.
- Format the code, Ctrl+K, Ctrl+D.
- **Examples**: a few ready-made scripts to start from.
- **Auto-transaction**: wraps the run in a transaction, for scripts that change the model and don't open one themselves.
- The AI button: see [AI chat](AI-Chat).
- The cog: [settings](Home#settings).

If the script doesn't compile, the errors go to the console and the caret jumps to the first one.

## What scripts can use

| | |
|---|---|
| `Doc`, `UIDoc`, `UIApp`, `App`, `ActiveView` | document, application, active view |
| `Print()`, `Ok()`, `Warn()`, `Fail()` | console output: plain, green, orange, red |
| `Table(items, x => ...)`, `Table(items, ("Name", x => ...))` | a list as a table, with column headers if you name them |
| `ExportCsv(items, path, x => ...)` | the same table as a CSV file for Excel |
| `Pick`, `Ask`, `Confirm`, `Choose` | ask the user, see [Questions](#questions) |
| `Progress("Text", items, x => ...)`, `CheckCancel()` | a progress bar with Cancel, see [Progress](#progress) |
| `Tx("Name", () => ...)`, `Tx(doc, "Name", () => ...)` | a transaction in the active document or in another one; returns what the code returns |
| `All<T>()`, `Instances(category)`, `Types(category)` | elements by class or category, optionally only those in a view |
| `Selection`, `S0`, `S1`, `S(i)` | selected elements |
| `Dump(element)` | every parameter of an element |
| `Compare(a, b, ...)` | parameters that differ between 2–5 elements |
| `Show(x)`, `Show(x, Green, "label")`, `ClearShown()` | draw geometry over the model, see [Drawing geometry](Drawing-Geometry) |

Hover any of them in the editor for the full description.

```csharp
var walls = All<Wall>();
Print($"Walls in the model: {walls.Count}");

Tx("Mark walls", () =>
{
    foreach (var wall in walls)
        wall.get_Parameter(BuiltInParameter.ALL_MODEL_INSTANCE_COMMENTS)?.Set("checked");
});
```

A document other than the active one, such as one opened with `OpenDocumentFile`, goes first: `Tx(doc, "Name", () => ...)`. Auto-transaction covers only the active document, so this is needed even with it on. Linked documents are read-only.

In `Compare` output, `-none-` means the element has no such parameter, `-` means no value, and `-empty-` is an empty string.

## Questions

| | |
|---|---|
| `Pick<Wall>()`, `Pick(BuiltInCategory.OST_Doors)`, `Pick<Wall>("Prompt", w => w.Width > 1)` | one element; only fitting ones can be clicked |
| `PickMany<Wall>()` | several elements, until Finish; suitable elements already selected are included |
| `PickPoint()` | a point |
| `Ask("Prompt")`, `Ask<double>("Width, mm", 200)` | text, a number or another value |
| `Confirm("Delete?")` | `true` for Yes, `false` for No |
| `Choose("Level", All<Level>(), l => l.Name)`, `ChooseMany(...)` | one or several items of a list |

```csharp
var level = Choose("Level", All<Level>(), l => l.Name);
var offset = Ask<double>("Offset, mm", 100);
```

![Choose and Ask windows](https://github.com/Samveyil/RevitDevKit/raw/master/assets/questions.png)

Esc or Cancel stops the script without an error, and its open transaction is rolled back.

## Progress

```csharp
Progress("Checking walls", All<Wall>(), wall =>
{
    // ...
});
```

Script Editor's status bar shows the count and the time, and the console fills while the script runs. Cancel or Esc stops the script before the next item. `return` inside goes on to the next item.

![A script checks sheets, the status bar shows its progress](https://github.com/Samveyil/RevitDevKit/raw/master/assets/progress.gif)

- `Progress("Text", count, i => ...)` runs by index.
- `Progress(views, v => v.Name, v => ...)` names the item being worked on.
- `Progress(done, total, "Text")` and `Progress("Text")` only update the bar.
- `CheckCancel()` is for long loops without `Progress`.

Runs from Repeat Last have no bar.

## Revit warnings

Warnings and errors Revit raises when the script's transaction commits show up in the console, orange and red, with the transaction name and element Ids. Click an element there to select it in Revit. Repeats of the same failure are grouped. Revit still shows its dialog as usual; tick **Quiet mode** in the console header and warnings only go to the console. Errors are still shown by Revit. This works the same for DLL commands and Repeat Last.

## IntelliSense

- Errors are underlined in red and warnings in green while you type. Hover to read them.
- Hover a name to see its type and description. F12 or Ctrl+click goes to its declaration in the script.
- After a dot you get the type's members.
- After `(` you get the method's overloads with parameter docs from the Revit API. Up and Down switch between them.
- After `,` only the overload hint stays. The list opens after the space that follows, with what fits the argument on top: `Show(wall, ` offers `Orange`, `Green` and the other colours first.
- After `<` of a generic method only fitting types are left: `All<` offers element classes, `walls.OfType<` puts subclasses of the collection's type first.
- Brackets and quotes close themselves, Enter between `{}` opens a block.
- Enter on a line that holds only indentation leaves that line empty.

Alt with a mouse selection, or Shift+Alt with arrows, puts a caret on several lines like in Visual Studio. Indentation is coloured by level, and indentation that isn't a multiple of four spaces is red, so stray spaces stand out.

The vertical scroll always stops on a whole line.

## Hotkeys

| Keys | |
|---|---|
| F5, Ctrl+Enter | run |
| Ctrl+F5 | run under the debugger |
| Ctrl+N, Ctrl+O, Ctrl+S, Ctrl+Shift+S, Ctrl+W | new tab, open, save, save as, close |
| Ctrl+Space | completion list (also opens by itself) |
| Ctrl+Shift+Space | method overloads (also open by themselves after `(` and `,`) |
| Alt + mouse, Shift+Alt + arrows | carets on several lines |
| Ctrl+Z, Ctrl+Y (or Ctrl+Shift+Z) | undo, redo |
| Ctrl+D | duplicate line |
| Ctrl+/ | comment or uncomment lines; part of a line is wrapped in `/* */` |
| Ctrl+K, Ctrl+C / Ctrl+K, Ctrl+U | comment / uncomment, Visual Studio style |
| Ctrl+K, Ctrl+D / Ctrl+K, Ctrl+F | format the document / the selected lines |
| F12, Ctrl+click | go to declaration |
| Esc | cancel a running script |
| Ctrl+L | clear the console |

## Debugging

The bug button attaches an open Visual Studio to Revit, as Debug › Attach to Process would. If several are open, DevKit picks the one whose solution folder contains the script. The run stops on the script's first line, or at the start of `Execute`, `Main` or `Run` for a class. Then step with F10 and F11 and set breakpoints right in the script.

If no Visual Studio is open, nothing runs and DevKit asks you to open one. Rider or VS Code work too: attach them to Revit yourself, then press the bug button.

The debugger shows the script file itself if the tab is saved, otherwise a copy in `%TEMP%\RevitDevKit\Debug`.

## Files

Scripts are saved to `%AppData%\RevitDevKit\Scripts`, or to the **Scripts folder** from the [settings](Home#settings). Until Revit closes, the editor remembers the folder you saved to last. Right-click a tab to close it, save it under another name, or show the file in Explorer. A `*` after the name means unsaved changes; it goes away if you undo them all. Closing the tab, the editor or Revit offers to save them.

Repeat Last on the ribbon replays the script as it was last compiled. Edits take effect after F5 in the editor.
