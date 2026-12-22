# RipperDoc OS — Чат-бот техподдержки нейроимплантов

## Установка и запуск

1. **Клонируйте репозиторий и создайте виртуальное окружение:**
   ```bash
   python -m venv venv
   source venv\Scripts\activate  
   ```
2. **Установите зависимости:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Примените миграции базы данных:**
   ```bash
   alembic upgrade head
   ```
4. **Запустите сервер:**
   ```bash
   uvicorn app.main:app --reload
   ```
5. **Откройте интерактивную документацию Swagger UI:**
   Перейдите в браузере по адресу: `http://127.0.0.1:8000/docs`

## Запуск автотестов
```bash
pytest -v
```