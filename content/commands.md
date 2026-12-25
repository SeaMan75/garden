Вот сводная таблица всех консольных команд, которые использовались при разработке C#-утилиты, работе с Git и развёртывании сайта на Quartz 5.

1. Сборка и публикация C#-проекта (.NET CLI)

|Команда|Параметры|Краткое пояснение|
|---|---|---|
|`dotnet new`|`sln -n WindowSwitcher`|Создаёт пустой файл решения (`.sln`).|
|`dotnet new`|`winforms -n WindowSwitcher`|Создаёт шаблон проекта Windows Forms.|
|`dotnet new`|`gitignore`|Создаёт стандартный файл `.gitignore` для проектов .NET (исключает `bin/` и `obj/`).|
|`dotnet new`|`list`|Показывает список всех установленных шаблонов проектов .NET.|
|`dotnet sln`|`add WindowSwitcher/WindowSwitcher.csproj`|Добавляет проект в файл решения.|
|`dotnet add`|`<путь.csproj> package MoonSharp`|Устанавливает NuGet-пакет (в данном случае интерпретатор Lua).|
|`dotnet run`|`--project <путь.csproj>`|Собирает и запускает приложение из консоли.|
|`dotnet publish`|`-c Release -r win-x64 --no-self-contained -p:PublishSingleFile=true -p:DebugType=none`|Собирает лёгкий единый `.exe` (1–2 МБ) без `.dll` и `.pdb`, требующий установленного .NET в системе.|
|`dotnet publish`|`-c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none`|Собирает полностью автономный `.exe` (~65 МБ) со встроенным рантаймом .NET для запуска на чистой Windows.|

1. Сборка и публикация C#-проекта (.NET CLI)

2. Управление версиями и тегами (Git)

|Команда|Параметры|Краткое пояснение|
|---|---|---|
|`git clone`||Клонирует удалённый репозиторий на локальный компьютер.|
|`git pull`|`origin master`|Скачивает и вливает свежие изменения из ветки `master` с GitHub.|
|`git commit`|`-m "Сообщение"`|Фиксирует подготовленные изменения в локальной истории Git.|
|`git push`|`origin master`|Отправляет локальные коммиты в ветку `master` на GitHub.|
|`git tag`|`v1.1.5`|Создаёт локальный тег (метку релиза) на текущем коммите.|
|`git push`|`origin v1.1.5` (или `--tags`)|Отправляет тег на GitHub (запускает автосборку релиза в GitHub Actions).|
|`git remote`|`remove origin` /|Отвязывает старый удалённый репозиторий и привязывает новый.|

2. Управление версиями и тегами (Git)

3. Node.js и генератор базы заметок Quartz 5

|Команда|Параметры|Краткое пояснение|
|---|---|---|
|`node` / `npm`|`-v`|Проверяет установленные версии Node.js и менеджера пакетов npm.|
|`npm install`|`-g npm@latest`|Глобально обновляет сам `npm` до самой свежей версии.|
|`npm i`|_(без параметров)_|Устанавливает все зависимости проекта из `package.json` в папку `node_modules`.|
|`npx quartz create`|_(интерактивный мастер)_|Инициализирует шаблон Quartz (выбор пресета `obsidian`, стратегии папки `content/` и `baseUrl`).|
|`npx quartz build`|`--serve`|Собирает сайт и запускает локальный сервер предпросмотра на `http://localhost:8080`.|
|`npx quartz sync`|`--no-pull`|Первичная отправка заметок и конфигов в репозиторий (без попытки скачать изменения из пустой ветки).|
|`npx quartz sync`|_(без параметров)_|Коммитит и отправляет новые/изменённые заметки из `content/` на GitHub для обновления сайта.|
|`npx prettier`|`--write content/`|Автоматически форматирует Markdown-файлы в папке `content/` по правилам стиля.|

3. Node.js и генератор базы заметок Quartz 5

Нужно ли оформить эту таблицу в виде **готовой Markdown-заметки для твоего `garden/content/`** или добавить туда **шпаргалку по синтаксису Obsidian для Quartz** (callout-блоки, скрытые заметки `publish: false`, граф связей)?