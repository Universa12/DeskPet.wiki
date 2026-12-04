## Privacy / Приватность

DeskPet uses Windows input hooks to count clicks and key presses, even outside its own window. The optional secret-matching feature holds a short sequence of key codes in memory only. Neither typed text nor that sequence is saved. Turn it off in **Settings → Privacy**. Progress, settings and technical logs are stored locally under `%AppData%/DeskPet/`.

DeskPet считает клики и нажатия по всей системе. Для поиска игровых секретов приложение ненадолго держит коды клавиш в памяти, но не сохраняет набранный текст или эту последовательность. Поиск секретов отключается в **Settings → Privacy**. Сохранение и технические логи лежат локально в `%AppData%/DeskPet/`.

## Common questions / Если что-то не так

- **Cat is missing / Кота не видно:** open DeskPet's tray icon and use **Show**. Check the hidden-icons arrow near the clock.
- **Startup says .NET is missing / Не хватает .NET:** get the SDK for running from source, or Desktop Runtime for running an already-built Windows package.
- **Hotkey does not work / Не срабатывает сочетание:** check whether it is enabled or choose another one in **Settings**.
- **Want to report a bug / Нашли ошибку:** open an [issue](https://github.com/Universa12/DeskPet/issues). Explain the steps, Windows version, and what you expected. Don't attach raw saves or full logs.

[Full privacy notes / Подробнее о приватности](https://github.com/Universa12/DeskPet/blob/main/docs/PRIVACY.md)
