# В проекте настроен GitHub Actions для автоматической сборки и тестирования при каждом push:

*Проверка сборки проекта*
*Запуск тестов*
*Отчёт об ошибках*

Файл Workflow находится по пути: ```.github/workflows/build.yml```

Пример команды в build.yml:
```
- name: Build solution
  run: dotnet build ColorSolution.sln --no-restore --configuration Release
```