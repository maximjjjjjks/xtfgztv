# Сборка Fallback Music для Windows через GitHub Actions

1. Создай новый публичный или приватный репозиторий на GitHub.
2. Распакуй архив и загрузи **содержимое папки `Geodemod-main`** в корень репозитория (папка `.github` тоже должна попасть в репозиторий).
3. Сделай commit в ветку `main`.
4. Открой вкладку **Actions**. Workflow `Build FallbackMusic for Windows` запустится автоматически после push.
   Также его можно запустить вручную через **Run workflow**.
5. Когда сборка завершится, открой запуск workflow и скачай artifact
   `FallbackMusic-Windows-GD-2.2089` внизу страницы.

В репозитории должны лежать `mod.json`, `CMakeLists.txt`, `Src/main.cpp` и `.github/workflows/windows.yml` непосредственно в корне.

Цель сборки: Windows, Geometry Dash 2.2089. Для сборки используется Geode SDK/bindings,
указанные в workflow. Если сборка падает, открой build log и пришли текст ошибки.
