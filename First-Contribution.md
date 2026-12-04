## Pick something small / Начните с малого

No code needed: tell us what you'd like the cat to do in the [Ideas discussion](https://github.com/Universa12/DeskPet/discussions/1), or reply to a suggestion. A rough sketch, a small animation, or a documentation fix is a great first contribution.

Не обязательно писать код: предложите идею в [обсуждении](https://github.com/Universa12/DeskPet/discussions/1), ответьте на чужую или приложите эскиз. Для первой правки хватит одного кадра, небольшого исправления или более понятной инструкции.

1. Fork the repo and create a branch in your fork, such as `feat/sleepy-tail`.
2. Make one change you can explain. AI tools are welcome; review the diff and test the result yourself.
3. Open a PR targeting `main`. Explain what changed and how you checked it. For art and UI, a screenshot or short GIF helps.
4. GitHub builds and tests the project on Windows. The maintainer reviews and merges PRs; direct pushes to `main` are blocked.

По-русски: сделайте форк и отдельную ветку, внесите одну понятную правку и откройте PR в `main`. Если помогал ИИ, проверьте изменения сами. Для анимации приложите короткую GIF. В `main` изменения попадают после проверок через PR.

```powershell
dotnet test DeskPet.slnx -c Release
dotnet run -c Release --project src/DeskPet.App -- --smoke-test
```

[Contribution guide](https://github.com/Universa12/DeskPet/blob/main/CONTRIBUTING.md) · [Animation guide (RU)](https://github.com/Universa12/DeskPet/blob/main/docs/ANIMATIONS.md) · [Architecture (RU)](https://github.com/Universa12/DeskPet/blob/main/docs/ARCHITECTURE.md)
