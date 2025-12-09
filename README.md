# FastAPI Learning Project

Проект для изучения и практики работы с FastAPI framework.

## Описание

Это учебный проект, содержащий примеры работы с различными возможностями FastAPI:

- **Базовые примеры**: простые эндпоинты и роутинг
- **Авторизация**: различные методы аутентификации и безопасности
- **Работа с данными**: модели, валидация, работа с базами данных
- **Продвинутые функции**: middleware, background tasks, file uploads
- **SQL Database**: интеграция с SQL базами данных через SQLAlchemy

## Структура проекта

```
.
├── authorization/          # Примеры авторизации и безопасности
│   ├── auth2.py
│   ├── getuser.py
│   ├── security.py
│   └── simpleauth.py
├── bigger_app/            # Пример структурированного приложения
│   ├── dependencies.py
│   ├── items.py
│   ├── main.py
│   └── users.py
├── dependencies/          # Примеры работы с зависимостями
├── sqldatabases/         # Работа с SQL базами данных
│   └── my_superproject/
│       └── sql_app/
├── 1.py                  # Простой Hello World пример
├── bmodels.py            # Примеры моделей Pydantic
├── bgtasks.py            # Background задачи
├── cors.py               # Настройка CORS
├── errors.py             # Обработка ошибок
├── formdata.py           # Работа с формами
├── middleware.py         # Middleware примеры
├── testing.py            # Тестирование
└── ...                   # Другие примеры
```

## Установка

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd <repository-name>
```

2. Создайте виртуальное окружение:
```bash
python -m venv venv
source venv/bin/activate  # На Windows: venv\Scripts\activate
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
```

## Запуск

### Простой пример (Hello World):
```bash
uvicorn 1:app --reload
```

### Приложение с SQL:
```bash
cd sqldatabases/my_superproject
uvicorn sql_app.main:app --reload
```

### Большое структурированное приложение:
```bash
uvicorn bigger_app.main:app --reload
```

После запуска приложение будет доступно по адресу: http://127.0.0.1:8000

## Документация API

FastAPI автоматически генерирует интерактивную документацию:

- **Swagger UI**: http://127.0.0.1:8000/docs
- **ReDoc**: http://127.0.0.1:8000/redoc

## Основные примеры

### Path Parameters (path_parameters.py)
Работа с параметрами пути

### Query Parameters (queryparam.py)
Работа с query параметрами

### Request Body (brequests.py)
Обработка тела запроса

### Form Data (formdata.py)
Работа с формами

### File Uploads (reqfiles.py)
Загрузка файлов

### Authentication (authorization/)
Различные методы авторизации

### Database (sqldatabases/)
Интеграция с SQL базой данных

### Background Tasks (bgtasks.py)
Фоновые задачи

### Middleware (middleware.py)
Создание middleware

### CORS (cors.py)
Настройка Cross-Origin Resource Sharing

### Error Handling (errors.py)
Обработка ошибок и исключений

### Testing (testing.py)
Тестирование приложения

## Технологии

- **FastAPI** - современный веб-фреймворк для создания API
- **Uvicorn** - ASGI сервер
- **Pydantic** - валидация данных
- **SQLAlchemy** - ORM для работы с базами данных
- **Python 3.7+**

## Разработка

Для разработки рекомендуется использовать:

```bash
# Запуск с автоперезагрузкой
uvicorn module:app --reload --host 0.0.0.0 --port 8000

# Запуск с логированием
uvicorn module:app --reload --log-level debug
```

## Полезные ссылки

- [Официальная документация FastAPI](https://fastapi.tiangolo.com/)
- [FastAPI GitHub](https://github.com/tiangolo/fastapi)
- [Uvicorn документация](https://www.uvicorn.org/)

## Лицензия

Учебный проект для изучения FastAPI.
