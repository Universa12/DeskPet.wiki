## Run from source / Запуск из исходников

You'll need Windows 10 or 11 and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). Install the SDK, then clone [the repository](https://github.com/Universa12/DeskPet) or use **Code → Download ZIP** and extract it. Open PowerShell in the folder containing `DeskPet.slnx`:

```powershell
dotnet run -c Release --project src/DeskPet.App
```

**По-русски:** установите .NET 10 SDK, скачайте и распакуйте исходники, откройте PowerShell рядом с `DeskPet.slnx` и выполните команду выше. Вместо команды можно запустить `run.bat`.

If you don't see the cat, look for the DeskPet icon near the clock (check the hidden-icons arrow). Right-click it and choose **Show**. To quit, choose **Exit**, not **Hide**.

## Make a build / Собрать приложение

Run `publish.bat` from the repository. It creates a Windows x64 build in `dist/DeskPet/`. Keep its files together and run `DeskPet.App.exe`; that package requires the .NET 10 Desktop Runtime. The source checkout does not contain a ready-made installer.

Скрипт `publish.bat` собирает версию для Windows x64. Запускайте `DeskPet.App.exe` из папки `dist/DeskPet/`, не перенося его отдельно от остальных файлов. Для запуска нужен .NET 10 Desktop Runtime.

Next: [Playing DeskPet](https://github.com/Universa12/DeskPet/wiki/Playing-DeskPet) · [Troubleshooting](https://github.com/Universa12/DeskPet/wiki/Privacy-and-Troubleshooting)
