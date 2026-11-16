**English** · [Русский](AI-Chat-RU)

Ask ChatGPT for a Revit script and you usually get a full `IExternalCommand` with a class, `Execute`, a manual transaction and a `TaskDialog`. Script Editor doesn't need any of that. The AI button fixes this: it copies instructions that tell the chat how Script Editor scripts are written.

## How to use it

1. Click the AI button at the end of the Script Editor toolbar.
2. Paste into a new chat and describe what you need, in any language.
3. Paste the answer into the editor and press F5.

Something went wrong? Open the button's menu and choose **Скрипт и ошибки** (script and errors). It copies the same instructions plus the current tab's code and the errors of its last run. Paste it into the chat and ask to fix it.

The button remembers your last choice, so next time one click is enough. Hover the button to see which one it will copy.

## What the instructions contain

- The script format: a fragment, not an `IExternalCommand`.
- How transactions work with the current **Автотранзакция** setting.
- Every member of the script base with its description.
- The `using`s scripts get.
- The methods of BIMPlugins.ExtStorage.
- The mistakes AI makes most often: unit conversion, `ElementId` values in Revit 2024, C# features .NET Framework 4.8 doesn't have, and so on.

The text is generated from the add-in itself, so it always matches your DevKit version, Revit version and settings. It's in English because that takes fewer tokens, and the chat is asked to reply in your language.

## Standard or detailed

Standard (~3k tokens) lists BIMPlugins.ExtStorage methods by name, with full signatures only for the common ones. That's enough for most scripts and fits free plans fine.

Tick **Подробная** (detailed) in the menu to include every ExtStorage method with its signature and description. It's about three times longer. Useful when the AI keeps guessing parameters wrong. While it's on, a dot shows on the button.
