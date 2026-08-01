## Babur Parakhatov

Backend engineer — **Go**, **Python**. Узбекистан (GMT+5).

Бэкенд промышленных систем: телеметрия с оборудования электростанций
(Modbus TCP / OPC UA), event-driven сервисы на Kafka, временные ряды в
TimescaleDB. Веду миграцию продакшен-сервисов с Python на Go.

**Стек:** Go · Python (FastAPI) · PostgreSQL / TimescaleDB · Kafka · gRPC · Docker · Linux
**Отдельно:** self-hosted LLM inference, MCP, RAG (BM25 + vector, bge-m3, reranking)

### AI / LLM

| | |
|---|---|
| [sntb_ai](https://github.com/meloman112/sntb_ai) | RAG по нормативным документам: гибридный поиск, MCP-сервер с tools, узбекский и русский, голосовой ввод/вывод |
| [meeting-protocol](https://github.com/meloman112/meeting-protocol) | Аудио совещания → официальный протокол. Map-reduce поверх малых LLM (3B–7B), Whisper / SeamlessM4T |
| [face_models_benchmark](https://github.com/meloman112/face_models_benchmark) | Сравнение glintr100 vs ViT-B на CCTV-кропах: кластеризация и метрики разделения |

### Сервисы и инфраструктура

| | |
|---|---|
| [fastapi-service-scaffold](https://github.com/meloman112/fastapi-service-scaffold) | Генератор production-заготовки FastAPI-сервиса: настройки, ошибки, alembic, gunicorn, Kafka, Docker |
| [api_getway_crm](https://github.com/meloman112/api_getway_crm) | BFF-шлюз: централизованная аутентификация, единая точка входа к микросервисам |
| [auth_service](https://github.com/meloman112/auth_service) | JWT access/refresh, управление пользователями |
| [hik_isapi_service](https://github.com/meloman112/hik_isapi_service) | Интеграция с терминалами Hikvision по ISAPI, события через FastStream + Kafka |
| [infra](https://github.com/meloman112/infra) | Локальный dev-стек одной командой: PostgreSQL, Redis, Kafka |

### Боты

| | |
|---|---|
| [client-tg-service](https://github.com/meloman112/client-tg-service) · [tg-service](https://github.com/meloman112/tg-service) | aiogram 3, gRPC, Kafka-consumer в одном процессе с ботом |
| [word_bot](https://github.com/meloman112/word_bot) | Изучение слов: интервальные повторения FSRS, async SQLAlchemy |

Основной рабочий код — в закрытом корпоративном GitLab. Готов разобрать
архитектуру на созвоне.

📫 melomanovmeloman@gmail.com · Telegram [@meloman112](https://t.me/meloman112)
