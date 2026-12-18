---
name: pm-data-ingestion-modules
description: >-
  Подробно ръководство за 6-те модула в PersonalManager-Data-Ingestion (BNB експорт, Market Exporter, AI анализи на коли/валути, Stock AI, Daily Automation, GCP Telematics).
---

# Data Ingestion Modules Guide

Пълно ръководство за 6-те основни работни модула във фоновата услуга `PersonalManager-Data-Ingestion`. Всеки модул работи независимо, логва резултатите си в `JobStatuses` и се управлява от централния `BlockingScheduler`.

---

## 1. BNB Export (`modules/export_bnb.py`)

- **Основна цел**: Ежедневно извличане на официалните фиксинги на Българска народна банка (БНБ) за основните валути спрямо BGN и EUR.
- **Целева колекция**: `BNBRates`
- **Ключова логика**:
  - Изтегля ежедневните XML/HTML котировки от БНБ.
  - **Резервен механизъм (Weekend & Holiday Fallback)**: В почивни дни или официални празници БНБ не публикува нови курсове. Модулът автоматично намира последните валидни котировки и ги копира за текущата дата, осигурявайки непрекъснат времеви ред за финансовите конвертори на PersonalManager.
  - **UTC Нормализация**: Записва всички дати с експлицитен UTC timezone (`datetime.now(timezone.utc)`).

---

## 2. Market Exporter (`modules/market_exporter.py`)

- **Основна цел**: Извличане на актуални фундаментални и финансови показатели за притежаваните акции и ETF-и от `StockAnalysis.com`.
- **Целева колекция**: `StockFundaments`
- **Извличани метрики**: P/E Ratio, Market Cap, Revenue, EPS, Dividend Yield, Beta, Profit Margin, Debt/Equity, Free Cash Flow и др.
- **Оптимизации и защита**:
  - **ETF разпознаване**: Филтрира показатели, които не са приложими за борсово търгувани фондове (напр. отделни P/E или корпоративни дългове).
  - **Chrome User-Agent**: Използва съвременен браузърен хедър за избягване на 403 Forbidden блокировки при скрейпване.
  - **Мрежов таймаут**: 15-секунден лимит на HTTP заявките.
  - **Rate Limiting**: Регулирана пауза (`RATE_LIMIT_DELAY`) между заявките.
  - **MongoDB безопасност**: Обновява само семантичните полета без опит за модифициране на първичния ключ (`_id`).

---

## 3. AI Data Generator (`modules/ai_data.py`)

- **Основна цел**: Генериране на задълбочени анализи за автомобили и валутни тенденции чрез **Google Gemini API**.
- **Целеви колекции**: `UserSettings` (за автомобили) и `AIBNBRates` (за валути).
- **Подмодули**:
  1. **Автомобилен Анализ (Темпо & Пробег)**:
     - Изчислява изминалите дни в текущия годишен цикъл (365 дни).
     - Динамично взема годишния лимит `AnnualTarget` от настройките на потребителя (`UserSettings.Cars.AnnualTarget`, по подразбиране 15,000 км).
     - Форматира `prompts/car_ai_prompt.txt` с темпото (км/ден), прогноза за края на цикъла и необходими км/ден след предстоящи пътувания.
     - Записва генерирания текст в `UserSettings.Cars.$.AIInformation` с `AILastUpdated`.
  2. **Валутен Анализ (30-дневни трендове)**:
     - Анализира исторически данни за последните 30 дни (`EXCHANGE_RATE_DAYS`) за валути като USD, GBP, CHF спрямо EUR/BGN.
     - **Интелигентно прескачане**: Ако дадена валута има AI анализ, по-нов от 7 дни, излишната заявка се спестява.
     - Използва системен промпт `prompts/exchange_rate_system.txt` и темплейт `prompts/exchange_rate_prompt.txt`.
     - Записва доклада в `AIBNBRates` и изпраща форматиран обобщен отчет по имейл.

---

## 4. Stock AI Generator (`modules/stock_ai_data.py`)

- **Основна цел**: Автоматизирано генериране на детайлни инвестиционни досиета за активите в потребителските портфейли.
- **Целева колекция**: `AIStocksInformations`
- **Ключова логика**:
  - Извлича уникалния списък от акции/ETF-и от колекция `Stocks`.
  - **RAG Инжектиране на локални данни**: Прочита `CurrentSharePrice` от `Stocks` и коефициенти от `StockFundaments` (`PE`, `Dividend_Yield_Percentage`, `Payout_Ratio_Percentage`) и ги подава в промпта като `$known_data`.
  - **Google Search Grounding в реално време (`ENABLE_AI_SEARCH_GROUNDING`)**: Чрез `google.genai.types.Tool(google_search=types.GoogleSearch())` моделът прави търсене в интернет за последни котировки, актуални финансови отчети, протоколи от ОСА и гласувани дивиденти към системната дата (`$current_date`). Това елиминира проблема със замръзналия LLM training cutoff.
  - **Отказоустойчивост (Fallback)**: При временна грешка с Google Search инструментът автоматично прави резервен опит за стандартна LLM генерация без Search, записвайки предупреждение в лога.
  - **Runtime In-Memory Caching**: Ако един и същ тикер (напр. `AAPL` или `VWCE`) се притежава в различни акаунти или брокери, анализът се генерира точно веднъж за целия цикъл и се преизползва. Това предотвратява двойно таксуване на Gemini квоти.
  - Използва специализиран модел `AI_STOCK_MODEL` (напр. `gemini-2.5-flash` или `gemini-3-flash-preview`).
  - Записва анализите в `AIStocksInformations` с UTC клеймо за време.

---

## 5. Daily Automation (`modules/daily_automation.py`)

- **Основна цел**: Ежедневна поддръжка на паричните баланси, повтарящите се плащания и анализ на горивната ефективност.
- **Целеви колекции**: `DepositPayments`, `RecurringExpenses`, `Transactions`, `Salaries`, `FuelConsumptionAnalysis`.
- **Основни функционалности**:
  - **Лихви по банкови депозити**: Автоматично изчислява месечната лихва за активни депозити (`Deposits`) и записва плащане в `DepositPayments`, със строга защита срещу повторно начисляване в рамките на един и същ календарен месец.
  - **Регулярни разходи**: Проверява деня на падеж от `RecurringExpenses`. Включва прецизна календарна логика за края на месеца (дни 28–31) за коректна обработка при по-къси месеци (февруари, април и т.н.).
  - **Мултивалутни абонаменти**: Автоматично конвертира абонаменти в чуждестранни валути (USD, EUR) към BGN по най-пресните курсове от `BNBRates`.
  - **Оптимизирано обобщение на баланси ($O(N)$)**: Предварително агрегира в оперативната памет всички транзакции, заплати и спестявания на потребителите, изчислявайки актуалните финансови салда без стотици последователни round-trip заявки към базата данни.
  - **Анализ на разхода на гориво**: Асоциира записи за зареждане (`FuelRecords`) с реално изминатите километри от `CarDrivingStats` за периода (`TripDate > предишно_зареждане`), изчислява средния разход на 100 км и обновява `FuelConsumptionAnalysis`.

---

## 6. GCP Bucket Processor (`modules/gcp_processor.py`)

- **Основна цел**: Автоматично изтегляне и импортиране на телематични Excel дневници за шофиране от Google Cloud Storage (GCS).
- **Целеви колекции**: `CarDrivingStats`, `Cars`, `Settings`.
- **Ключова логика**:
  - Чете `GCP_BucketName` и JSON сертификата `GCP_Credentials` от колекция `Settings`.
  - Извлича необработени `.xlsx` файлове от посочения GCS bucket.
  - **Парсване на данни**: Чрез регулярен израз извлича числовите стойности на пробега (напр. "2.3km", "Less than 1 km" -> 0.5 km) и форматира датите/времената на пътуванията.
  - **Синхронизация на автомобили**: Разпознава кой автомобил от `UserSettings` отговаря на данните и автоматично обновява неговия глобален километраж (`Cars.CurrentKM`), ако новият пробег е по-голям.
  - **Запис в дневника**: Извършва групово вмъкване/обновяване в `CarDrivingStats`.
  - **Почистване**: След успешно съхранение в MongoDB, обработените Excel файлове се изтриват автоматично от GCS bucket-а, за да не се обработват повторно.

---

## 7. Azure AI Search Sync (`modules/search_sync.py`)

- **Основна цел**: Инкрементална синхронизация и векторизация на документи от MongoDB Atlas към Azure AI Search (`pm-unified-index`) с Google Gemini embeddings (`gemini-embedding-001`, 768 измерения).
- **График**: `CRON_SEARCH_SYNC` (по подразбиране `30 2 * * *` UTC), управляем през `ENABLE_SEARCH_SYNC`.
- **Източници**: `Transactions` (до 3000 при първоначален sync), `Notes`, `Reminders`, `CarServices`, `CarRepairs`, `AIStocksInformations`, `AIBNBRates`, `AIRebalancingAnalyses`.
- **Ключова логика**:
  - Чете конфигурацията директно от MongoDB `Settings` за всеки потребител с `AzureSearch_Enabled == "true"` (`AzureSearch_Endpoint`, `AzureSearch_Api_Key`, `AzureSearch_Index_Name`, `Gemini_API_KEY`, `Gemini_Embedding_Model`, `DefaultCurrency`).
  - Идемпотентно създава индекса (REST API `2024-07-01`, `bg.microsoft` + `Collection(Edm.Half)` 768-dim HNSW).
  - Векторизира на бачове по 50 чрез Gemini `batchEmbedContents` и качва чрез `mergeOrUpload` на бачове по 100.
  - Пази watermark в `Settings` (`AzureSearch_Last_Sync_Utc`); поддържа ръчно пълно преиндексиране с `python -m modules.search_sync --full`.
  - Проверява `/stats` на индекса и изпраща имейл предупреждение при достигане на `SEARCH_SYNC_STORAGE_WARN_MB` (по подразбиране 40 MB от 50 MB).

---

## 8. BigQuery BI Sync (`modules/bigquery_sync.py`)
- **Задача**: `BigQuery BI Sync` (`CRON_BIGQUERY_SYNC`, по подразбиране `30 3 * * *` UTC + Pub/Sub `bigquery_sync`).
- **Цел**: `nikolay-papunov:personal_manager` (локация `EU`), използва `GCP_Credentials` от MongoDB `Settings`.
- **Таблици (`WRITE_TRUNCATE`)**: `transactions`, `salaries`, `net_worth_snapshots`, `dividends`, `stocks`, `fuel_records`, `car_expenses`, `bnb_rates`.
- **SQL Views за Looker Studio (`PersonalManager BI`)**: `v_monthly_cashflow`, `v_personal_inflation`, `v_dividends_summary`, `v_car_tco`.

---

## 9. Дневни известия — FCM Push & Telegram (`modules/notifications_digest.py`, `core/notifier.py`)
- **Задача**: `Notifications Digest` (`CRON_NOTIFICATIONS_DIGEST`, по подразбиране `30 6 * * *` UTC + Pub/Sub `notifications_digest`).
- **Обхват**: предстоящи `Reminders` (3 дни), `Subscriptions` (днес/утре), неплатени `LeaseContracts` (5 дни) и неделно обобщение на разходите (7 дни); плюс автоматичен алерт от `safe_execute` при всяка `FAILED` задача.
- **Канали** (управлявани от `/settings` в MongoDB `Settings`): `Notifications_FCM_Enabled` (FCM HTTP v1, проект `gen-lang-client-0585765086`, авто-почистване на `UNREGISTERED` токени) и/или `Notifications_Telegram_Enabled` (Telegram Bot API).
