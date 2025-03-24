# CI/CD с GitHub Actions
---
В проекте происходят тестирования библиотеки при каждом пуше.

## Что делает GitHub Actions:
- Собирает решение (`dotnet build`)
- Запускает юнит-тесты (`dotnet test`)
- Проверяет наличие ошибок в коде

## Где настроено:
Файл конфигурации находится в `.github/workflows/build.yml`.

Пример содержимого:
```
    steps:
    - uses: actions/checkout@v3
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 8.0.x

    - name: Restore dependencies
      run: dotnet restore

    - name: Build solution
      run: dotnet build --no-restore --configuration Release

    - name: Run tests
      run: dotnet test --no-build --configuration Release
```
## Как работает:
- При любом пуше GitHub сам запускает проверку.
- В разделе **Actions** в репозитории можно увидеть статус сборки.
- Ошибки (если есть) сразу отображаются.
