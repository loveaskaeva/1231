# Movies API

Короткое описание
-----------------

Простой REST API для управления каталогом фильмов. Реализован на FastAPI с асинхронной слоями доступа к базе через SQLAlchemy (async) и использует SQLite как хранилище данных. Проект содержит CRUD-эндпоинты, валидацию входных данных и базовые фильтрацию/сортировку списка фильмов.

Основные возможности
---------------------

- Получение списка фильмов (с фильтрацией и сортировкой)
- Получение фильма по ID
- Создание нового фильма
- Полное и частичное обновление фильма (PUT и PATCH)
- Удаление фильма

Технологический стек
---------------------

- Python 3.11+ (или 3.10+)
- FastAPI — web-фреймворк
- Uvicorn — ASGI-сервер
- SQLAlchemy (async) — ORM
- aiosqlite — async драйвер для SQLite
- Alembic — миграции базы данных
- Pydantic — схемы и валидация
- pytest — тесты

Итоговая структура проекта
--------------------------

Привожу упрощённую структуру (обозначены важные файлы):

movies_api/
- alembic.ini
- movies.db                       # файл SQLite (в репозитории/локально)
- alembic/                         # миграции
- src/
  - main.py                        # точка входа приложения (FastAPI)
  - database.py                    # подключение к БД и фабрика сессий
  - models/movie.py                # SQLAlchemy модель Movie
  - routers/movies.py              # маршруты /movies
  - repositories/movies.py         # операции с БД
  - schemas/movie.py               # pydantic-схемы
- requirements.txt
- tests/                           # тесты

Быстрый старт
-------------

Ниже команды для Windows PowerShell (из корня проекта — там, где находится папка `movies_api`):

1) Клонирование репозитория (замените URL на ваш):

```powershell
git clone https://github.com/<username>/<repo>.git
cd <repo>/movies_api
```

2) Создать и активировать виртуальное окружение:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3) Установить зависимости:

```powershell
pip install -r requirements.txt
```

4) Применить миграции Alembic (если используются миграции):

```powershell
alembic upgrade head
```

5) Запустить приложение через Uvicorn:

```powershell
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

После запуска OpenAPI-документация будет доступна по адресу: http://127.0.0.1:8000/docs

Основные эндпоинты
------------------

- GET / — проверочный роут (корень)
- GET /movies — получить список фильмов
- GET /movies/{movie_id} — получить фильм по ID
- POST /movies — создать фильм
- PUT /movies/{movie_id} — полное обновление фильма
- PATCH /movies/{movie_id} — частичное обновление
- DELETE /movies/{movie_id} — удалить фильм

Фильтрация и сортировка
------------------------

Эндпоинт GET /movies поддерживает фильтрацию через query-параметры:

- year_min — минимальный год выпуска (int)
- year_max — максимальный год выпуска (int)
- min_rating — минимальный рейтинг (float)
- order_by — поле для сортировки. По умолчанию `-rating` (дефолт в коде). Добавление префикса `-` означает сортировку по убыванию. Поддерживаемые поля: `rating`, `year`, `title` и т.д. (реализация сортировки в репозитории).
- limit — количество записей (по умолчанию 50)
- offset — смещение

Пример запроса:

GET /movies?year_min=2000&min_rating=7.5&order_by=-rating&limit=20

Модель данных
-------------

Модель SQLAlchemy: `Movie` (таблица `movies`)

- id: int — PK
- title: str — заголовок, обязательное поле (2..200)
- genre: str — жанр (2..100)
- rating: float — рейтинг, 0..10
- year: int — год выпуска (>=1888 и <= текущий год)

Валидация Pydantic (в `src/schemas/movie.py`) накладывает дополнительные ограничения: минимальная/максимальная длина строк, диапазон рейтинга и проверку года через валидатор.

Ограничения базы данных
-----------------------

- В модели `Movie` добавлены CheckConstraint:
  - `rating >= 0 AND rating <= 10` (`check_show_rating_range`)
  - `year >= 1888` (`check_movie_year_ge_1888`)

- По умолчанию используется SQLite-файл `movies.db` и подключение в `src/database.py`:
  - строка подключения: `sqlite+aiosqlite:///./movies.db`

Миграции
--------

В проекте присутствует каталог `alembic/versions/` с миграцией `d981bbcd7795_init_movies.py`, которую можно применить через `alembic upgrade head`.

Публикация на GitHub (шаги)
--------------------------

Если вы хотите опубликовать проект в GitHub и сделать репозиторий публичным, выполните (из корня проекта):

1) Инициализация git (если ещё нет):

```powershell
git init
git add .
git commit -m "Initial commit: add Movies API and README"
```

2) Создать репозиторий на GitHub (через сайт или GitHub CLI):

- Вручную через сайт: зайдите на https://github.com/new, создайте репозиторий и отметьте Public.
- Или через `gh` (если установлен):

```powershell
gh repo create <username>/<repo> --public --source=. --remote=origin --push
```

3) Если вы создаёте репозиторий вручную на сайте, выполните:

```powershell
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

4) Проверьте, что репозиторий публичный (в настройках репозитория на GitHub). Затем пришлите ссылку преподавателю.

Проверки и тесты
----------------

В проекте есть простые тесты в `tests/`. Запустить их можно командой:

```powershell
pytest -q
```
