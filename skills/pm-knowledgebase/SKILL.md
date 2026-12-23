---
name: pm-knowledgebase
description: >-
  Централна база знания (Knowledge Base) и главен индекс за екосистемата PersonalManager и модула paptools: системна архитектура, 56 MongoDB Atlas колекции, домейни (финанси, инвестиции, автомобили, data ingestion, AI анализи), пълна карта на всички 14 скила, MCP инструменти и стандарти за разработка.
---

# PersonalManager & paptools Knowledge Base (Централен Справочник)

Тази база знания служи като **главен индекс** и **Single Source of Truth** за екосистемата **PersonalManager** и Antigravity плъгина **paptools**.

> 📌 Пълният документ на базата знания е достъпен тук: [`KNOWLEDGEBASE.md`](file:///C:/Users/papun/.gemini/config/plugins/paptools/KNOWLEDGEBASE.md)

---

## 🗺️ Карта на Всички Скилове в paptools

Модулът `paptools` съдържа 14 специализирани скила, обхващащи всяка част от системата:

```text
paptools Skills Map
├── 🧠 pm-knowledgebase              [Централна база знания и главен индекс]
├── 🧮 pm-megatools                  [Клиентски PWA калкулатори, .NET 10 WASM, Finnhub, Vault, Radzen]
├── 🏗️ pm-architecture               [Архитектура: .NET Blazor Server, Web API, SysFunctions, Secrets]
├── 🗄️ pm-mongodb-database          [MongoDB Atlas: 56 колекции, 5 домейни, BSON типове, MCP, индекси]
├── 🎨 pm-blazor-ui                  [Blazor UI: Code-behind, цветова палитра, Bootstrap компоненти]
├── 💳 pm-finance-core               [Финанси: Транзакции, Заплати, Спестявания, Рекурентни разходи, Нетно богатство]
├── 📊 pm-investments                [Инвестиции: Акции, Брокери, Дивиденти, БНБ курсове, Фондове]
├── 🔧 pm-car-maintenance            [Автомобили: Профили, Планови обслужвания, Извънредни ремонти]
├── ⛽ pm-telematics-fuel            [Телематика: Дневници от пътувания, Горива, Разход, Лизинги]
├── ⚙️ pm-data-ingestion-architecture [Data Ingestion: Python услуга, BlockingScheduler, Docker/GCP]
├── 🧩 pm-data-ingestion-modules     [Data Ingestion: 6 модула - BNB, Market, Car/Currency AI, Stock AI, Automation, GCP]
├── 📝 pm-data-ingestion-prompts     [Data Ingestion: AI Промптове и шаблони за анализ]
├── 🤖 pm-ai-analytics               [AI Анализи: Stock AI, BNB AI, Car AI, JobStatuses]
└── 🛠️ pm-db-migrations              [MongoDB Миграции: Скриптове, преименуване, рефакториране]
```

---

## 📐 Бърз Справочник по Архитектура

- **Blazor UI & API (`.NET 10`)**:
  - `Web.ManagerV2`: Blazor Server UI (Code-Behind `.razor` + `.razor.cs`) на Azure App Service F1 (`PapMgr2`) с условен **Azure SignalR Service** (`papmgr2-signalr`) и **Azure Application Insights** (`papmgr2-insights`), както и локален rootful **Podman** деплой на `papsrv01` (`https://papmgr2.local`, локален Docker Registry `localhost:5000`, self-hosted Azure DevOps агент `papsrv01`), Brotli/Gzip компресия, **GCP Pub/Sub** on-demand тригери и конфигурируеми канали за известия (**FCM Push** + **Telegram**).
  - `Web.API`: REST контролери за мобилни приложения и външни интеграции.
  - `SysFunctions`: Валидатори, математически конвертори, БНБ изчисления.
  - `DataModels`: MongoDB BSON модели.
- **Data Ingestion Engine (`Python 3.11+`)**:
  - Услуга `PersonalManager-Data-Ingestion` (`papmgr2-data-ingestion` на `34.28.65.74`), конфигурирана през **GCP Secret Manager** (`pm-data-ingestion-env`).
  - Използва `APScheduler` (`BlockingScheduler`) за **9 фонови планирани задачи** + **GCP Pub/Sub** listener (`pm-job-triggers-sub`) за on-demand изпълнение.
  - Интеграции: `Google Gemini API` (Google Search Grounding), GCS bucket (телематика), **Azure AI Search**, **GCP BigQuery** (`nikolay-papunov:personal_manager` + Looker Studio `PersonalManager BI`) и **FCM HTTP v1 / Telegram** известия.
- **MegaTools PWA (`.NET 10 Blazor WebAssembly`)**:
  - Самостоятелен Progressive Web App (PWA) пакет с офлайн кеширане.
  - Калкулатори: акции (`LongStockInvestment` с Gordon Growth & DRIP), сложна лихва, дивиденти, заплати, кредити, гориво и др.
  - Finnhub Quote API търсене в реално време + локален каталог от 60+ акции/ETF-и.
  - `SecureStorageService` криптиран трезор в `localStorage` (AES-CTR поток) за безопасни API ключове.
  - `SupabaseSyncService`: Zero-Knowledge E2EE крос-платформена синхронизация с фонов авто-пул при стартиране на апп-а.
- **База Данни (`MongoDB Atlas Cloud`)**:
  - Сървър: `papcl01-wqwkg.azure.mongodb.net`
  - База: `PersonalManager` (56 колекции).

---

## 🗄️ Списък на Колекциите по Домейни (56 Колекции)

### 💰 1. Финанси, Бюджети, Пликове & FIRE (19)
`FireSettings`, `CategoryBudgets`, `NetWorthSnapshots`, `Transactions`, `Salaries`, `SumSalaries`, `Categories`, `PlannedExpenses`, `RecurringExpenses`, `Subscriptions`, `ConvertedTransactions`, `ConvertedSalaries`, `Savings`, `SavingTransactions`, `FrequentComments`, `TransactionAutoCompletes`, `TransactionsAutoCompletes`, `Notes`, `Reminders`, `Calculations`.

### 📈 2. Инвестиции & AI (19)
`RebalancingTargetSettings`, `AIRebalancingAnalyses`, `Stocks`, `InvestStockOrders`, `StockPrices`, `StockFundaments`, `InvestmentBrokers`, `BrokerFees`, `Cashbacks`, `CashInterests`, `CashCurrencies`, `Dividends`, `Funds`, `FundOrders`, `Deposits`, `DepositPayments`, `BNBRates`, `AIStocksInformations`, `AIBNBRates`.

### 🚗 3. Автомобили & Телематика (8)
`Cars`, `CarServices`, `CarRepairs`, `CarDrivingStats`, `FuelRecords`, `FuelConsumptionAnalysis`, `LeaseContracts`, `UserSettings`.

### 🧾 4. OCR & Бележки (3)
`Receipts`, `ReceiptMaps`, `ReceiptExpressions`.

### ⚙️ 5. Системен & Логове (5)
`Users`, `UserMappings`, `Settings`, `JobStatuses`, `Logs`.

---

## 🎨 Основни UI, UX & Dark Mode Инварианти (Blazor Server)

- **Семантични CSS Токени**: Всички компоненти задължително ползват `var(--card-bg)`, `var(--text-primary)`, `var(--bg-primary)`, `var(--border-color)`. Строго са забранени: `bg-white`, `bg-light`, `text-dark`, `#1e293b`.
- **Защита срещу безкрайно зареждане**: Забранено е `IsLoading="Model.Count == 0"`. Винаги се използва булев флаг `isLoading = true/false` с `try/finally`.
- **Празни състояния**: Всеки `RadzenDataGrid` дефинира локализиран `EmptyText="Няма намерени записи"`.
- **Защита на данните**: Деструктивните операции задължително изискват потвърждение с `DialogService.Confirm`.
- **Code-Behind**: Пълно отделяне на C# кода в `.razor.cs`.

---

## 🔌 MongoDB Atlas MCP Tools Quick Reference

Агентът разполага с 31 MCP инструмента през `mongodb-mcp-server`:
- `find`: Заявки по филтър (`filter`, `sort`, `limit`).
- `count`: Преброяване на документи.
- `aggregate`: Изпълнение на агрегиращи пайплайни (`$match`, `$group`, `$sort`).
- `collection-schema`: Търсене на типовете и полетата в дадена колекция.
- `list-collections`: Списък на всички 51 колекции.

*Всички заявки ползват `"connectionId": "preconfigured"` и `"database": "PersonalManager"`.*

---

## 🚀 Навигация към Специализираните Скилове

- За архитектурни въпроси и `.NET` структури ➔ [`pm-architecture`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-architecture/SKILL.md)
- За базата данни, схеми и MCP заявки ➔ [`pm-mongodb-database`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-mongodb-database/SKILL.md)
- За Blazor Server UI ➔ [`pm-blazor-ui`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-blazor-ui/SKILL.md)
- За финансовата логика ➔ [`pm-finance-core`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-finance-core/SKILL.md)
- За акции, дивиденти и БНБ ➔ [`pm-investments`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-investments/SKILL.md)
- За автомобили, горива и лизинг ➔ [`pm-car-maintenance`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-car-maintenance/SKILL.md) & [`pm-telematics-fuel`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-telematics-fuel/SKILL.md)
- За Python фонови задачи и AI анализи ➔ [`pm-data-ingestion-architecture`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-data-ingestion-architecture/SKILL.md) & [`pm-ai-analytics`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-ai-analytics/SKILL.md)
- За клиентски финансови калкулатори, PWA и акции в реално време ➔ [`pm-megatools`](file:///C:/Users/papun/.gemini/config/plugins/paptools/skills/pm-megatools/SKILL.md)
