FROM python:3.12-slim

# Установка системных зависимостей и pipenv в одном слое
RUN apt-get update && apt-get install -y \
    libpq-dev \
    python3-dev \
    gcc \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && pip install pipenv

# Создание рабочей директории
WORKDIR /app

# Копирование файлов зависимостей
COPY Pipfile Pipfile.lock /app/

# Установка Python-пакетов из Pipfile.lock
RUN pipenv install --deploy --system && pipenv --clear

# Копирование кода приложения (содержимое backend/ в /app)
COPY backend/ /app/

# Переменные окружения Python)
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Команда запуска
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
