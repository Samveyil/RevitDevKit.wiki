**English** · [Русский](Add-in-Explorer-RU)

Everything about the add-ins themselves, in five tabs.

- [Commands](#commands): run commands from your DLL without restarting Revit
- [Applications](#applications): refresh your add-in's ribbon buttons after a rebuild
- [Startup](#startup): turn `.addin` files off and on
- [Assemblies](#assemblies): everything loaded into Revit right now
- [Dependencies](#dependencies): DLLs that clash between add-ins

## Commands

<img src="https://github.com/Samveyil/RevitDevKit/raw/master/assets/dll-runner-commands.png" width="580" alt="Commands tab" />

Add your built DLL and its `IExternalCommand`s appear, grouped by namespace. Double-click or press F5 to run one.

The DLL file isn't locked, so you can rebuild while Revit is open. Each run takes the command from the DLL on disk, so after a build just run it again. Refresh the list (Ctrl+R) only when you add new commands. A right click on a DLL refreshes or removes it.

The window closes when a command runs. To run it again after changes, don't reopen Add-in Explorer: rebuild and press **Repeat Last** on the ribbon. Give it a hotkey in Revit and the loop becomes build, key, check.

### Debugging a command

The bug button or Ctrl+F5 attaches the Visual Studio that has your add-in's solution open, and your breakpoints are hit. **Repeat Last: Debug** on the ribbon does the same for the last command and has its own hotkey.

## Applications

<img src="https://github.com/Samveyil/RevitDevKit/raw/master/assets/dll-runner-apps.png" width="580" alt="Applications tab" />

See how your add-in's ribbon looks after changes, without restarting Revit.

Install the add-in as usual through its `.addin`, then add the DLL from your build folder here. After a rebuild press **Обновить** (refresh): button texts, tooltips, icons and `ShowText` update. New buttons and panels appear, removed ones disappear, and a button that became a pulldown is swapped in place. Panels your add-in builds itself through AdWindows, on the Modify tab for instance, are updated in place too.

Old buttons keep running the version Revit loaded at startup, new ones run the fresh build. After a restart the ribbon is again what the `.addin` creates, and **Вернуть как было** (restore) brings it back without a restart.

The DLL can have another name than the installed one, say `Dbg_MyAddin.dll` next to `MyAddin.dll`. Each loads its own XAML. Libraries that didn't change, MaterialDesign for example, are loaded once and shared, so styles work in both.

## Startup

<img src="https://github.com/Samveyil/RevitDevKit/raw/master/assets/dll-runner-startup.png" width="580" alt="Startup tab" />

All `.addin` files of the running Revit version: yours from `%AppData%\Autodesk\Revit\Addins\<year>` and the all-users ones from `%ProgramData%\Autodesk\Revit\Addins\<year>`.

Untick an add-in and its `X.addin` is renamed to `X.addin.disable`, so Revit skips it next time. Tick it to rename it back. Changes apply on the next Revit start.

Each row shows what's in the file and which DLL it points to. Problems are in red: a missing DLL or an `.addin` that can't be read. A lock marks files Windows won't let you rename, usually all-users installer files that need admin rights. DevKit asks before turning itself off. Ctrl+O opens the file in Notepad.

## Assemblies

<img src="https://github.com/Samveyil/RevitDevKit/raw/master/assets/dll-runner-assemblies.png" width="580" alt="Assemblies tab" />

Every assembly loaded into Revit, with its number and path. The number is its place in the `AppDomain`, roughly the load order. The right column says whose it is: an add-in's (by folder), Revit's, .NET, GAC or DevKit's. Scripts and DLL commands DevKit loaded from bytes are marked **в памяти** (in memory).

Assemblies loaded more than once under the same name are orange, and the tooltip lists every copy. **Скрыть системные** (hide system) leaves only add-ins and their DLLs. F5 reloads the list.

The report button saves the list as a markdown table to `%TEMP%\RevitDevKit\Reports`.

## Dependencies

<img src="https://github.com/Samveyil/RevitDevKit/raw/master/assets/dll-runner-dependencies.png" width="580" alt="Dependencies tab" />

All add-ins share one Revit process, and a DLL two of them ship in different versions can break one of them. This tab finds those DLLs and tells you which ones actually matter.

- **Red**: an add-in gets an older version than it was built against and may fail. This happens with unsigned DLLs, where the first copy loaded wins, and with DLLs that `Revit.exe.config` redirects down to Revit's version. Unsigned DLLs in different versions are always listed, orange while nobody gets an older one: which copy loads first depends on load order, and that can change.
- **Orange**: an add-in gets a newer version, another file of the same version, or a newer version Revit redirects it to. One copy is shared, usually harmless.
- Untick **Только конфликты** (conflicts only) to also see signed DLLs in different versions. .NET loads those side by side, so they don't clash.
- DLLs that differ only between Revit and Autodesk add-ins aren't counted, as you can't change them anyway. They're under **Только Revit и Autodesk** (Revit and Autodesk only).

The copy loaded in this session is marked. DLLs are read from their headers, nothing gets loaded. Language resources (`en-US` folders, `*.resources.dll`) are skipped. The report button saves a markdown report to `%TEMP%\RevitDevKit\Reports`.
