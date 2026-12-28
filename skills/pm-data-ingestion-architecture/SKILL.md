---
name: pm-data-ingestion-architecture
description: >-
  Архитектура, конфигурация и APScheduler скеджулър на фоновата Python услуга PersonalManager-Data-Ingestion.
  Използвайте този скил при поддръжка, разширяване или диагностика на фоновата обработка на данни.
---

# PersonalManager Data Ingestion Architecture

## Общ Преглед

`PersonalManager-Data-Ingestion` е централизирана фонова услуга на Python, управлявана от **APScheduler** (`BlockingScheduler`). Тя консолидира всички периодични фонови процеси в екосистемата на PersonalManager: извличане на пазарни данни, валутни курсове от БНБ, автоматизирано генериране на AI отчети чрез Google Gemini, финансови преизчисления (депозити, регулярни разходи, абонаменти) и синхронизация на телематични логове от Google Cloud Storage.

```text
PersonalManager-Data-Ingestion/
├── app.py                     # Входна точка, BlockingScheduler и safe_execute обвивка
├── core/
│   ├── config.py              # Зареждане на .env, CRON графици и глобални настройки
│   └── utils.py               # Singleton MongoClient, UTC хелпъри, JobStatuses логване и SMTP
├── modules/
│   ├── export_bnb.py          # Теглене на валутни курсове от БНБ с weekend fallback
│   ├── market_exporter.py     # Извличане на фундаментални данни от StockAnalysis.com
│   ├── ai_data.py             # AI темпо/пробег на автомобили и 30-дневен валутен анализ
│   ├── stock_ai_data.py       # AI досиета за акции и ETF-и с runtime кеширане
│   ├── daily_automation.py    # Лихви по депозити, регулярни разходи, абонаменти и горива
│   └── gcp_processor.py      # Обработка на Excel телематични логове от GCS bucket
└── prompts/                   # Текстови шаблони за Google Gemini LLM
```

---

## Архитектурни Принципи и Оптимизации

### 1. Планировчик на Задачи (`BlockingScheduler`)
- Използва се `apscheduler.schedulers.blocking.BlockingScheduler` вместо фонов цикъл (`while True`). Това елиминира излишното процесорно натоварване (busy waiting).
- **Graceful Termination**: Регистрирани са `SIGINT` и `SIGTERM` сигнални хендлъри, осигуряващи чисто изключване на контейнера (`scheduler.shutdown()`) при деплой или рестарт в Docker.

### 2. Singleton MongoDB Connection Pool (`_mongo_client`)
- В `core/utils.py` инстанцията на `MongoClient` се кешира глобално (`_mongo_client`).
- Предотвратява изчерпване на сокетите и connection pool лимитите в **MongoDB Atlas** при чести стартирания на задачи.

### 3. UTC Нормализация (`ensure_utc`)
- Всички дати, четени от MongoDB или външни източници, се нормализират до UTC timezone-aware обекти чрез помощната функция `ensure_utc(dt)`.
- Предотвратява грешки от тип `can't compare offset-naive and offset-aware datetimes`.

### 4. Мрежова Защита & Timeouts
- **SMTP клиент**: Защитен с експлицитен таймаут (`smtplib.SMTP(..., timeout=20)`), предотвратяващ зависване на фоновите нишки при проблем с пощенския сървър.
- **HTTP заявки (Web Scraping)**: Ограничени с 15-секунден таймаут и ротация на реални Chrome `User-Agent` хедъри за преодоляване на 403 Forbidden защити.

---

## Безопасно Изпълнение и Логване (`safe_execute`)

Всяка периодична задача се извиква през централната обвивка `safe_execute(task_name, func)` в `app.py`:
1. Измерва точното време на изпълнение (`DurationSeconds`).
2. Прихваща всички неизловени изключения и ги маркира като `Status = "FAILED"`.
3. Записва структуриран запис в колекция `JobStatuses` в MongoDB:
   - `JobName`: Име на задачата
   - `Status`: `"SUCCESS"` или `"FAILED"`
   - `DurationSeconds`: Време за изпълнение
   - `Error`: Описание на грешката (при неуспех)
   - `ExecutedAt`: UTC време на стартиране
4. При критична грешка незабавно изпраща алармено имейл известие чрез `core.utils.send_email`.

---

## ⚙️ CRON Графици и Настройки в `.env`

Всички периодичности са конфигурируеми през стандартен Cron синтаксис (5 полета):

| Задача | ENV Променлива | По подразбиране (UTC) | Описание |
|---|---|---|---|
| **AI Data** | `CRON_AI_DATA` | `0 6 * * *` | Всяка сутрин в 06:00 (Коли и Валути) |
| **BNB Export** | `CRON_BNB_EXPORT` | `0 17 * * *` | Всеки ден в 17:00 (Валутни курсове от БНБ) |
| **Market Exporter** | `CRON_MARKET_EXPORT` | `0 1 * * *` | Всяка нощ в 01:00 (Фундаменти от StockAnalysis) |
| **Stock AI** | `CRON_STOCK_AI` | `0 4 * * 0` | Всяка неделя в 04:00 (AI досиета за акции) |
| **Daily Automation** | `CRON_DAILY_AUTOMATION` | `0 2 * * *` | Всяка нощ в 02:00 (Депозити, разходи, баланси) |
| **GCP Processor** | `CRON_GCP_PROCESSOR` | `0 3 * * *` | Всяка нощ в 03:00 (GCS телематика и пробег) |
| **Trading 212 Sync** | `CRON_SYNC_TRADING212` | `0 6 * * mon` | Всеки понеделник в 06:00 UTC (импорт до предходната неделя чрез `POST /api/cron/sync-trading212`) |
| **IBKR Sync** | `CRON_SYNC_IBKR` | `0 7 * * sun` | Всяка неделя в 07:00 UTC (Flex Web Service синхронизация чрез `POST /api/cron/sync-ibkr`) |

### Допълнителни Променливи в `.env`

| Променлива | Описание | Примерна стойност |
|---|---|---|
| `MONGO_URI` | MongoDB Atlas Connection String | `mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority` |
| `DB_NAME` | Име на базата данни | `PersonalManager` |
| `GEMINI_API_KEY` | API ключ за Google Gemini | `AIzaSy...` |
| `AI_MODEL` | Модел за анализи на коли и валути | `gemini-2.5-flash` |
| `AI_STOCK_MODEL` | Модел за подробни досиета на акции | `gemini-2.5-flash` / `gemini-3-flash-preview` |
| `ENABLE_AI_SEARCH_GROUNDING` | Включва Google Search Grounding за търсене на живи борсови данни и дивиденти | `True` |
| `RATE_LIMIT_DELAY` | Пауза между AI / Scraping заявки (сек.) | `3` |
| `EXCHANGE_RATE_DAYS` | Дни за анализ на валутни трендове | `30` |

---

## 🚀 Продукционен Деплой & Инфраструктура

- **Хост машина**: GCP Compute Engine VM `papmgrsrv01` (`34.28.65.74`)
- **Потребител**: `papun`
- **Docker контейнер**: `papmgr2-data-ingestion`
- **Docker мрежа**: `papunov`
- **Конфигурационен файл / Тайни**: GCP Secret Manager тайна `pm-data-ingestion-env` (проект `nikolay-papunov`, JSON с 29 променливи, 1 активна версия), достъпвана през least-privilege Service Account `pm-secret-reader@nikolay-papunov.iam.gserviceaccount.com` (`/home/papun/papmgr02/pm-secret-reader.json`, монтиран `:ro`).
- **Docker образ**: `papunov/personalmanager-data-ingestion:latest` (автоматичен GitHub Actions build с Gitleaks, Bandit, pip-audit, Hadolint, Trivy Config & Trivy Image gate; non-root `appuser`).
- **Команда за стартиране в Production** (`--user 1001:1002` съвпада с `papun` UID/GID за четене на `chmod 600` `pm-secret-reader.json` в non-root контейнера):
  ```bash
  docker run -d \
    --name papmgr2-data-ingestion \
    --network papunov \
    --restart unless-stopped \
    --user 1001:1002 \
    -e GCP_SECRET_NAME=pm-data-ingestion-env \
    -e GCP_SECRET_PROJECT=nikolay-papunov \
    -e GOOGLE_APPLICATION_CREDENTIALS=/run/secrets/pm-secret-reader.json \
    -v /home/papun/papmgr02/pm-secret-reader.json:/run/secrets/pm-secret-reader.json:ro \
    papunov/personalmanager-data-ingestion:latest
  ```

---

## 📨 On-Demand Стартиране на Задачи (GCP Pub/Sub)

- **GCP проект**: `nikolay-papunov`
- **Topic**: `pm-job-triggers` (`Web.ManagerV2` публикува през `IPubSubJobTriggerService` / `Google.Cloud.PubSub.V1` чрез `GCP_Credentials` от `Settings`)
- **Pull Subscription**: `pm-job-triggers-sub` (`core/pubsub_listener.py` слуша чрез `google-cloud-pubsub` streaming pull паралелно с `APScheduler`, без нужда от публични портове)
- **Поддържани ключове (`job`)**: `bnb_export`, `market_export`, `ai_data`, `stock_ai` (с опционален `params.ticker`), `daily_automation`, `gcp_processor`, `search_sync`, `bigquery_sync`, `notifications_digest`, `sync_trading212`, `sync_ibkr`, `all`.
- **Защита**: per-job `threading.Lock` срещу паралелно дублиране и начален статус `"Running"` в `JobStatuses` при стартиране.
- **UI**: секция „Фонови задачи · On-Demand (GCP Pub/Sub)“ в `Web.ManagerV2/Pages/Settings.razor`.

---

## 🔔 Унифицирани Известия — FCM Push & Telegram (`core/notifier.py`, `modules/notifications_digest.py`)

- **Конфигурируеми канали в `/settings`** (записани в MongoDB `Settings`):
  - `Notifications_FCM_Enabled` (`"true"`/`"false"`) — Firebase Cloud Messaging HTTP v1 (проект `gen-lang-client-0585765086`, Service Worker `/firebase-messaging-sw.js`, `Firebase_Credentials_Json`, `Firebase_Vapid_Key`, `FCM_Device_Tokens`). Работи и при затворен браузър.
  - `Notifications_Telegram_Enabled` (`"true"`/`"false"`) — изпращане през Telegram Bot API (`Telegram_Bot_Token`, `Telegram_Chat_ID`).
- **График**: `CRON_NOTIFICATIONS_DIGEST` (по подразбиране `30 6 * * *` UTC = 08:30 БГ време) + автоматични аларми при `FAILED` задача в `safe_execute` + on-demand тригер `notifications_digest`.

---

## 📊 BigQuery BI Sync & Looker Studio (`modules/bigquery_sync.py`)

- **GCP Dataset**: `nikolay-papunov:personal_manager` (локация `EU`, Always Free: 10 GB сторидж + 1 TB заявки/месец).
- **График**: `CRON_BIGQUERY_SYNC` (по подразбиране `30 3 * * *` UTC) + on-demand през Pub/Sub (`bigquery_sync`).
- **Синхронизирани таблици (`WRITE_TRUNCATE`)**: `transactions`, `salaries`, `net_worth_snapshots`, `dividends`, `stocks`, `fuel_records`, `car_expenses`, `bnb_rates`.
- **Готови SQL Views за Looker Studio**: `v_monthly_cashflow`, `v_personal_inflation`, `v_dividends_summary`, `v_car_tco`.
