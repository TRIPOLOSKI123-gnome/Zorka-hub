Zorka Hub

Русский | English

Русский

Zorka Hub — небольшая программа для Windows с каталогом бесплатных и открытых программ. В каталоге есть заменители платных приложений (редакторы видео и графики, PDF-инструменты, офисные программы), утилиты для Windows, программы для учёбы и для геймеров.

У каждой программы есть описание на русском, лицензия и ссылка на официальный сайт. Многие программы можно установить в один клик.

Возможности
Тёмный интерфейс со скруглёнными карточками.
Поиск по названию, описанию и по тому, какую платную программу заменяет приложение (например, adobe).
Категории: монтаж и графика, утилиты Windows, школа и учёба, игры, ИИ и творчество.
Кнопка «Установить» ставит программу через встроенный в Windows менеджер пакетов winget.
Кнопка «Сайт» открывает официальную страницу проекта.
Каталог можно заменить своим файлом без пересборки программы.
Требования
Windows 10 или 11.
Для кнопки «Установить» нужен winget (входит в «Установщик приложений» Windows 10/11).
Как запустить (готовая программа)
Скачайте ZorkaHub.exe из раздела Releases.
Запустите двойным кликом. Python и дополнительные библиотеки не нужны.

Windows SmartScreen или антивирус могут предупредить о неизвестной программе, так как .exe собран PyInstaller. Нажмите «Подробнее → Выполнить в любом случае» или добавьте файл в исключения.

Как запустить из исходного кода

Нужен Python (при установке поставьте галочку Add Python to PATH).

py -m pip install customtkinter pillow
py hub.py
Как собрать ZorkaHub.exe
Положите в одну папку файлы hub.py, build_hub.bat и zorka.ico.
Дважды кликните по build_hub.bat.
Через 1–2 минуты рядом появится ZorkaHub.exe.

Скрипт сам установит нужные библиотеки (customtkinter, pillow, pyinstaller) и соберёт программу. Если что-то пошло не так, сделайте скриншот окна с ошибкой и создайте issue.

Сборка вручную:

py -m PyInstaller --onefile --noconsole --collect-all customtkinter --icon zorka.ico --name ZorkaHub hub.py
Свой каталог

Чтобы добавить или убрать программы без пересборки, создайте файл:

%APPDATA%\ZorkaHub\catalog.json

Если файл есть и в нём правильный JSON, программа возьмёт каталог оттуда. Формат:

json
[
  {
    "name": "Название программы",
    "cat": "Категория",
    "desc": "Короткое описание.",
    "replace": "Что заменяет (необязательно)",
    "license": "MIT",
    "url": "https://официальный-сайт",
    "winget": "Publisher.PackageId"
  }
]

Обязательны только name и url. Если winget не указан, у карточки будет только кнопка «Сайт». Идентификатор для winget можно найти командой winget search название.

Где хранятся данные

Папка %APPDATA%\ZorkaHub. Если программа упадёт, текст ошибки сохранится в файле error.log в этой папке.

Важно
Все программы в каталоге принадлежат их авторам. Zorka Hub не хранит и не распространяет чужие файлы: он только показывает информацию, открывает официальные страницы и запускает установку через winget.
Названия коммерческих программ (Adobe, Microsoft и другие) используются только для сравнения в описаниях. Проект не связан с этими компаниями.
Лицензии указаны по открытым источникам и могут измениться. Перед использованием, особенно в коммерческих целях, проверьте лицензию на официальной странице проекта.
Некоторые программы в каталоге находятся на ранней стадии разработки (альфа-версии). В их описании это отмечено.
Лицензия

Смотрите файл LICENSE в репозитории.

English

Zorka Hub is a small Windows app with a catalog of free and open-source software. It includes alternatives to paid apps (video and graphics editors, PDF tools, office suites), Windows utilities, study tools, and apps for gamers.

Every entry has a description, a license, and a link to the official website. Many programs can be installed with one click.

Features
Dark interface with rounded cards.
Search by name, description, or by the paid app a program replaces (for example, adobe).
Categories: editing and graphics, Windows utilities, school and study, games, AI and creativity.
The Install button installs a program through winget, the package manager built into Windows.
The Site button opens the project's official page.
You can replace the catalog with your own file without rebuilding the app.
Requirements
Windows 10 or 11.
The Install button needs winget (included with the Windows 10/11 "App Installer").
Run the ready-made app
Download ZorkaHub.exe from the Releases section.
Double-click it. You do not need Python or any extra libraries.

Windows SmartScreen or your antivirus may warn about an unknown app, because the .exe is built with PyInstaller. Click "More info → Run anyway", or add the file to your exclusions.

Run from source

You need Python (tick Add Python to PATH during installation).

py -m pip install customtkinter pillow
py hub.py
Build ZorkaHub.exe
Put hub.py, build_hub.bat, and zorka.ico in the same folder.
Double-click build_hub.bat.
After 1–2 minutes ZorkaHub.exe appears next to the files.

The script installs the required libraries (customtkinter, pillow, pyinstaller) and builds the app. If something goes wrong, take a screenshot of the error window and open an issue.

Manual build:

py -m PyInstaller --onefile --noconsole --collect-all customtkinter --icon zorka.ico --name ZorkaHub hub.py
Custom catalog

To add or remove programs without rebuilding, create this file:

%APPDATA%\ZorkaHub\catalog.json

If the file exists and contains valid JSON, the app uses it instead of the built-in catalog. Format:

json
[
  {
    "name": "Program name",
    "cat": "Category",
    "desc": "Short description.",
    "replace": "What it replaces (optional)",
    "license": "MIT",
    "url": "https://official-website",
    "winget": "Publisher.PackageId"
  }
]

Only name and url are required. If winget is missing, the card only has the Site button. You can find a winget ID with winget search name.

Where data is stored

The %APPDATA%\ZorkaHub folder. If the app crashes, the error text is saved to error.log in that folder.

Important
All programs in the catalog belong to their authors. Zorka Hub does not store or distribute third-party files: it only shows information, opens official pages, and starts installation through winget.
Names of commercial products (Adobe, Microsoft, and others) are used only for comparison in descriptions. This project is not affiliated with those companies.
Licenses are listed from public sources and may change. Before using a program, especially commercially, check its license on the official project page.
Some programs in the catalog are at an early stage of development (alpha). This is noted in their descriptions.
License

See the LICENSE file in the repository.
