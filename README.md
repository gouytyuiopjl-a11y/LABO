# LABO
DEP-MGPU
Шаг 1: Структура проекта
text
market_basket_project/
├── .dockerignore
├── .env
├── .gitignore
├── docker-compose.yml
├── loader/
│   ├── Dockerfile          <-- Dockerfile для загрузчика (multi-stage)
│   ├── load.py
│   └── requirements.txt
├── app/
│   ├── Dockerfile          <-- Dockerfile для приложения Streamlit
│   ├── streamlit_app.py
│   └── requirements.txt
├── data/
│   └── raw/
│       └── transactions.json
└── README.md
Шаг 2: Файл .env (Безопасность)
env
# .env
MONGO_INITDB_ROOT_USERNAME=mongoadmin
MONGO_INITDB_ROOT_PASSWORD=SecureMongoPass2026
MONGO_INITDB_DATABASE=basket_db
MONGO_HOST=mongo_db
MONGO_PORT=27017
Шаг 3: Файл .dockerignore
.dockerignore
# .dockerignore
__pycache__
*.pyc
.venv
venv
.env
.git
.gitignore
data/raw/*.json
Dockerfile
.dockerignore
README.md
Шаг 4: Dockerfile для Загрузчика (Multi-stage с очисткой)
Здесь применяется техническое задание варианта. Используем два этапа:

builder: Устанавливаем компиляторы (gcc) и зависимости Python.

runtime: Копируем только окружение Python с установленными пакетами, без компиляторов.

Файл: loader/Dockerfile

dockerfile
# dockerfile
# syntax=docker/dockerfile:1.4

# 1. ЭТАП BUILDER: Компилируем/устанавливаем зависимости
FROM python:3.10-slim AS builder

# Устанавливаем инструменты компиляции (gcc и др.), необходимые для pandas/numpy
# Они будут установлены, использованы и останутся в этом этапе.
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Создаем виртуальное окружение
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Копируем и устанавливаем зависимости
COPY loader/requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r /tmp/requirements.txt

# 2. ЭТАП RUNTIME: Финальный сверхлегкий образ
FROM python:3.10-slim

# Создаем непривилегированного пользователя
RUN addgroup --gid 1000 --system appuser && \
    adduser --no-create-home --shell /bin/false --disabled-password --uid 1000 --system --group appuser

# Устанавливаем рабочую директорию
WORKDIR /loader

# Копируем виртуальное окружение из этапа "builder"
# Здесь есть pandas и pymongo, но НЕТ gcc/build-essential
COPY --from=builder --chown=appuser:appuser /opt/venv /opt/venv

# Копируем скрипт загрузки
COPY --chown=appuser:appuser loader/load.py /loader/

# Обновляем PATH для использования venv
ENV PATH="/opt/venv/bin:$PATH"

# Переключаемся на непривилегированного пользователя
USER appuser

# Команда будет определена в docker-compose.yml
Шаг 5: Dockerfile для Приложения (Streamlit)
Файл: app/Dockerfile

dockerfile
# app/Dockerfile
FROM python:3.10-slim

RUN addgroup --gid 1000 --system appuser && \
    adduser --no-create-home --shell /bin/false --disabled-password --uid 1000 --system --group appuser

WORKDIR /app

# Сначала копируем зависимости для кэширования Docker
COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Копируем код
COPY app/ .

USER appuser

# Streamlit по умолчанию использует порт 8501
EXPOSE 8501

HEALTHCHECK CMD curl --fail http://localhost:8501/_stcore/health || exit 1

CMD ["streamlit", "run", "streamlit_app.py", "--server.port=8501", "--server.address=0.0.0.0"]
Шаг 6: Файл docker-compose.yml
Включаем:

Healthcheck для MongoDB с использованием mongosh.

Именованный том для сохранения данных.

Bind mount для JSON-файлов (только для чтения).

Правильный порядок запуска.

yaml
# docker-compose.yml
version: '3.8'

networks:
  backend-network:
    driver: bridge

volumes:
  mongo_data:  # Именованный том для сохранения данных БД

services:
  # СЕРВИС 1: База данных MongoDB
  mongo_db:
    image: mongo:7.0  # Фиксированная версия
    container_name: market_basket_db
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
      MONGO_INITDB_DATABASE: ${MONGO_INITDB_DATABASE}
    volumes:
      - mongo_data:/data/db  # Сохранение данных
    networks:
      - backend-network
    ports:
      # Проброс порта для отладки
      - "27017:27017"
    # HEALTHCHECK для MongoDB с mongosh
    healthcheck:
      test: |
        mongosh --host localhost \
          --username ${MONGO_INITDB_ROOT_USERNAME} \
          --password ${MONGO_INITDB_ROOT_PASSWORD} \
          --authenticationDatabase admin \
          --eval "db.adminCommand('ping')" \
          --quiet
      interval: 10s
      timeout: 10s
      retries: 5
      start_period: 30s

  # СЕРВИС 2: Загрузчик (Init-контейнер)
  loader:
    build:
      context: .
      dockerfile: loader/Dockerfile  # Используем multi-stage Dockerfile
    container_name: market_basket_loader
    # Ждем, пока БД станет здоровой
    depends_on:
      mongo_db:
        condition: service_healthy
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
      MONGO_INITDB_DATABASE: ${MONGO_INITDB_DATABASE}
      MONGO_HOST: ${MONGO_HOST}
      MONGO_PORT: ${MONGO_PORT}
    volumes:
      # Подключаем папку с данными (только чтение)
      - ./data/raw:/data:ro
    networks:
      - backend-network
    # Команда для запуска скрипта загрузки
    command: ["python", "load.py"]
    # Этот контейнер завершится после выполнения (exit 0)

  # СЕРВИС 3: Основное приложение (Streamlit)
  app:
    build: ./app  # Используем Dockerfile из папки /app
    container_name: market_basket_app
    restart: on-failure
    ports:
      - "8501:8501"  # Доступ к интерфейсу на http://localhost:8501
    depends_on:
      mongo_db:
        condition: service_healthy
      loader:
        condition: service_completed_successfully  # ВАЖНО: Ждем завершения загрузчика!
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
      MONGO_INITDB_DATABASE: ${MONGO_INITDB_DATABASE}
      MONGO_HOST: ${MONGO_HOST}
      MONGO_PORT: ${MONGO_PORT}
    networks:
      - backend-network
Шаг 7: Исходные файлы (Примеры)
loader/requirements.txt

text
pymongo
pandas
loader/load.py

python
import os
import json
import pandas as pd
from pymongo import MongoClient

print("🚀 Запуск загрузчика данных...")

# 1. Подключение к MongoDB
client = MongoClient(
    host=os.getenv("MONGO_HOST"),
    port=int(os.getenv("MONGO_PORT", 27017)),
    username=os.getenv("MONGO_INITDB_ROOT_USERNAME"),
    password=os.getenv("MONGO_INITDB_ROOT_PASSWORD"),
    authSource="admin"
)
db = client[os.getenv("MONGO_INITDB_DATABASE")]
collection = db["transactions"]

# 2. Загрузка JSON с помощью Pandas
print("📂 Чтение JSON файла...")
df = pd.read_json("/data/transactions.json")

# Небольшая очистка (пример)
print("🧹 Очистка данных...")
df = df.dropna()

# 3. Преобразование в словари и вставка
print("📦 Вставка в MongoDB...")
records = df.to_dict("records")
if records:
    collection.insert_many(records)
    print(f"✅ Вставлено {len(records)} записей.")
else:
    print("⚠️ Нет записей для вставки.")

print("🏁 Загрузчик завершил работу.")
app/requirements.txt

text
streamlit
pymongo
pandas
plotly
app/streamlit_app.py (упрощенно)

python
import streamlit as st
import pandas as pd
import plotly.express as px
from pymongo import MongoClient
import os

st.set_page_config(layout="wide")
st.title("🧺 Дашборд анализа потребительской корзины")

# Подключение к MongoDB
@st.cache_resource
def init_connection():
    return MongoClient(
        host=os.getenv("MONGO_HOST"),
        port=int(os.getenv("MONGO_PORT", 27017)),
        username=os.getenv("MONGO_INITDB_ROOT_USERNAME"),
        password=os.getenv("MONGO_INITDB_ROOT_PASSWORD"),
        authSource="admin"
    )

client = init_connection()
db = client[os.getenv("MONGO_INITDB_DATABASE")]
collection = db["transactions"]

# Загрузка данных
@st.cache_data
def get_data():
    data = list(collection.find({}, {"_id": 0}))
    return pd.DataFrame(data)

df = get_data()

if df.empty:
    st.warning("Нет данных в базе. Запустите загрузчик.")
else:
    st.success(f"✅ Загружено {len(df)} транзакций")
    st.dataframe(df.head())

    # Небольшой график
    if "category" in df.columns:
        fig = px.bar(df["category"].value_counts().reset_index(),
                     x="category", y="count",
                     title="Транзакции по категориям")
        st.plotly_chart(fig)
