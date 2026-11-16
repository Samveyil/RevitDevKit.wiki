**English** · [Русский](Home-RU)

Revit DevKit is an add-in for Revit 2019–2024 that helps while you write other add-ins. These pages go through it window by window.

After installing you get a DevKit panel on the **Add-Ins** tab with a pulldown button:

| Button | What it does |
|---|---|
| Script Editor | opens the [script editor](Script-Editor) |
| Add-in Explorer | opens [Add-in Explorer](Add-in-Explorer): commands from a DLL, ribbon refresh, startup add-ins, assemblies, conflicts |
| Repeat Last | runs the last script or command again |
| Repeat Last: Debug | runs the last DLL command again under Visual Studio |
| Console | shows or hides the [console](Console) pane |

Give Repeat Last a keyboard shortcut in Revit (File › Options › User Interface › Keyboard Shortcuts). Build, press the key, see the result: that loop is the main reason DevKit exists.

## The interface is in Russian

Menus and buttons are in Russian. Each page gives the Russian name with a translation the first time it comes up, for example **Автотранзакция** (auto transaction).

## Pages

- [Script Editor](Script-Editor): writing and running scripts, helpers, hotkeys, IntelliSense, debugging
- [AI chat](AI-Chat): getting scripts from ChatGPT, Claude and others that run on the first try
- [Drawing geometry](Drawing-Geometry): `Show` in scripts, `Debug.WriteLine` in your add-in
- [Add-in Explorer](Add-in-Explorer): Commands, Applications, Startup, Assemblies, Dependencies
- [Console](Console)
