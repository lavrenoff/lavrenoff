# Привет, я Евгений 👋

Junior Python/Flask-разработчик. Собираю веб-приложения и REST API: от аутентификации и изоляции данных до Docker и деплоя на VPS.

## 🛠 Стек
- **Backend**: Python 3.12, Flask 3, SQLAlchemy, Flask-Login, Flask-JWT-Extended
- **Базы данных**: PostgreSQL, SQLite
- **Данные и визуализация**: pandas, Chart.js
- **Инфраструктура**: Docker, docker-compose, Gunicorn, Nginx (базово)
- **Тестирование**: pytest
- **Прочее**: REST API, JWT, интеграция с внешними API (Open-Meteo, опционально OpenAI)

## 📦 Проекты

### 1. TaskFlow — веб-приложение для управления задачами
Flask 3 + сессии + CRUD + изоляция задач по пользователям.
- Демо: http://46.17.104.207:8000
- Код: https://github.com/lavrenoff/portfolio1
- Что внутри: регистрация/вход, CRUD задач с фильтрами, CSRF, 7 pytest-тестов (включая проверку изоляции), Docker + PostgreSQL.

### 2. Weather Notes API — REST API с JWT и интеграцией погоды
Flask 3 + Flask-JWT-Extended + Open-Meteo.
- Демо: http://46.17.104.207:8001/api/notes/ping
- Код: https://github.com/lavrenoff/weather-notes
- Что внутри: JWT-аутентификация, CRUD заметок, автоматическое обогащение погодой (геокодинг + текущая погода, кэш TTL 600 с), изоляция данных (403), 6 pytest-тестов с моком внешнего API, Docker + PostgreSQL.

### 3. Expense Analyzer — анализ расходов с категоризацией
Flask 3 + pandas + Chart.js + опционально LLM.
- Демо: http://46.17.104.207:8002
- Код: https://github.com/lavrenoff/expense-analyzer
- Что внутри: загрузка CSV, валидация и очистка через pandas, категоризация (правила + опциональный вызов OpenAI с fallback), дашборд с doughnut/bar-графиками, 7 pytest-тестов, Docker + PostgreSQL.

## 📫 Контакты
- Email: lavr020775@gmail.com
- Telegram: @lavrenoff
