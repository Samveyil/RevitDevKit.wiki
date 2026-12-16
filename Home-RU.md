[English](Home) · **Русский**

Revit DevKit — надстройка для Revit, которая помогает, пока вы пишете другие надстройки. Здесь описано, что умеет каждое её окно.

После установки на вкладке **Надстройки** появляется панель DevKit с выпадающей кнопкой:

| Кнопка | Что делает |
|---|---|
| Script Editor | открывает [редактор скриптов](Script-Editor-RU) |
| Add-in Explorer | открывает [Add-in Explorer](Add-in-Explorer-RU): команды из DLL, обновление ленты, надстройки при запуске, сборки, конфликты |
| Repeat Last | ещё раз запускает последний скрипт или команду |
| Repeat Last: Debug | ещё раз запускает последнюю команду из DLL под Visual Studio |
| Console | показывает или скрывает панель [консоли](Console-RU) |

Назначьте Repeat Last горячую клавишу в Revit (Файл › Параметры › Пользовательский интерфейс › Сочетания клавиш). Так и задуман DevKit: собрал, нажал клавишу, проверил.

## Настройки

Шестерёнка в Script Editor и Add-in Explorer:

- **Тема**: как в Revit, светлая или тёмная. Панель консоли всегда выглядит как Revit.
- **Язык**: как в Revit, английский или русский. Лента сменится после перезапуска Revit.
- **Папка для скриптов**: с неё Script Editor начинает открытие и сохранение файлов.

Настройки хранятся в `%AppData%\RevitDevKit\settings.json`.

![Script Editor в тёмной теме](https://github.com/Samveyil/RevitDevKit/raw/master/assets/ru/script-editor-dark.png)

## Страницы

- [Script Editor](Script-Editor-RU): как писать и запускать скрипты, что в них доступно, горячие клавиши, подсказки, отладка
- [Чат с ИИ](AI-Chat-RU): как получить от ChatGPT, Claude и других скрипт, который заработает с первого раза
- [Рисование геометрии](Drawing-Geometry-RU): `Show` в скриптах и `Debug.WriteLine` в надстройке
- [Add-in Explorer](Add-in-Explorer-RU): вкладки Commands, Applications, Startup, Assemblies, Dependencies
- [Консоль](Console-RU)
