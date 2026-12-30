---
name: pm-architecture
description: >-
  Изисквания и архитектура на проекта PersonalManager (.NET Blazor Server, Web API, MongoDB, SysFunctions).
  Използвайте този скил при разработване, рефакториране или разширяване на архитектурни компоненти в PersonalManager.
---

# PersonalManager Architecture Guide

## Общ преглед на архитектурата

Проектът **PersonalManager** е система за управление на лични финанси, инвестиции, автомобилни разходи и заплати, изградена върху .NET с Blazor Server и MongoDB.

```text
PersonalManager/
├── DataModels/             # MongoDB Bson Data Models & Enums
├── SysFunctions/           # Валидатори, BNB курсове, конвертори, изчисления
├── Web.API/                # REST API контролери и хранилища
├── Web.ManagerV2/          # Blazor Server UI (Pages, Components, Shared)
└── DailyCronJob/           # Автоматизирани фонови задачи за периодични разходи
```

## Технологичен стек и зависимости

- **Framework**: .NET 10 (`net10.0` уеднаквен за `DataModels`, `SysFunctions`, `Web.ManagerV2` и `PersonalManager.Tests`; Blazor Server)
- **База данни**: MongoDB / MongoDB Atlas (`MongoDB.Driver`, `MongoDB.Bson`, `ObjectId`)
- **UI фреймуърк**: Bootstrap + Open-Iconic графични икони
- **Мапинг**: AutoMapper за трансформиране между DataModels и ViewModels

---

## 🔒 Защитена Конфигурация за Локална и PROD Среда (Best Practices)

Никога не записвайте тайни (пароли и connection strings за PROD) в Git репозиторията (`appsettings.json` или `.env`).

### 1. За .NET (`Web.ManagerV2` & `Web.API`)

.NET използва конфигурационен йерархичен модел:
- **`appsettings.json`** (Локални стойности по подразбиране, публично в Git):
  ```json
  {
    "ConnectionStrings": {
      "MongoDB": "mongodb://127.0.0.1:27017"
    }
  }
  ```
- **Локална разработка (`dotnet user-secrets`)**:
  Съхранява пароли локално извън сорс кода:
  ```bash
  cd Web.ManagerV2
  dotnet user-secrets init
  dotnet user-secrets set "ConnectionStrings:MongoDB" "mongodb+srv://<username>:<password>@<cluster-dev>.mongodb.net/PersonalManager"
  ```
- **PROD Среда (Azure / Linux / Docker)**:
  В PROD среда .NET автоматично презаписва `appsettings.json` през **Environment Variables**:
  - Име на променливата: `ConnectionStrings__MongoDB` (обърнете внимание на двойния долна черта `__`).
  - Стойност: `mongodb+srv://<username>:<password>@<cluster-prod>.mongodb.net/PersonalManager?retryWrites=true&w=majority`

### 2. За Python (`PersonalManager-Data-Ingestion`)

- **`.env.example`** (Включен в Git, без реални пароли):
  ```env
  MONGO_URI=mongodb://localhost:27017/
  DB_NAME=PersonalManager
  ```
- **Локална среда (`.env`)**: Файлът `.env` се добавя в `.gitignore` и съдържа локалните ключове.
- **PROD Среда (Docker / Systemd)**:
  Подавайте променливите от секретен масив или през `docker run`:
  ```bash
  docker run -d --name data-ingestion \
    -e MONGO_URI="mongodb+srv://<username>:<password>@<cluster-prod>.mongodb.net/?retryWrites=true&w=majority" \
    -e DB_NAME="PersonalManager" \
    personalmanager-data-ingestion
  ```

---

## 🌐 Свързване към MongoDB Atlas (Cloud Database)

Системата поддържа свързване както към локален MongoDB сървър, така и към **MongoDB Atlas** в облака чрез `mongodb+srv://` протокола.

### 1. Формат на Connection String
```text
mongodb+srv://<username>:<password>@<cluster-name>.mongodb.net/<dbname>?retryWrites=true&w=majority
```
*Забележка: Ако паролата съдържа специални символи като `@`, `:`, `/`, `#`, `%`, те трябва да бъдат URL-кодирани (напр. `@` става `%40`).*

### 2. Изисквания за Сигурност в MongoDB Atlas
- **Ограничен потребител (Database User)**: Създайте отделен потребител за PROD с минимални права (`readWrite` само за базата `PersonalManager`).
- **IP Access List**: Добавете точното IP на PROD сървъра. За контейнери в Azure/AWS използвайте VPC Peering или Private Endpoint.

---

## База Данни & Идентификатори (`MongoDB.Bson`)

Всички основни ентити в `DataModels` използват `ObjectId` от `MongoDB.Bson`:
```csharp
public class BaseEntity
{
    public ObjectId Id { get; set; }
    public ObjectId UserId { get; set; }
}
```

## Ключови правила при разработка

1. **Разделение на отговорностите**:
   - `DataModels`: Съдържа само структурите на данните. Без бизнес логика.
   - `SysFunctions`: Съдържа чисти помощни класове (`BNBDataQuery`, `Convertors`, `Validators`, `MonthYearValidator`).
   - `Web.ManagerV2`: Използва разделителния модел `Code-Behind` (отделни `.razor` и `.cs` файлове).

2. **Зависимости и Dependency Injection**:
   - Регистрирайте услугите в `Startup.cs` (`ConfigureServices`) на `Web.ManagerV2` или `Web.API`.

---

## 📡 Azure SignalR Service (`Web.ManagerV2`)

`Web.ManagerV2` поддържа условна интеграция с **Azure SignalR Service** (`Microsoft.Azure.SignalR` 1.34.1) за Blazor Server:
- Активира се в `Startup.cs` **само** при зададен `Azure:SignalR:ConnectionString` (в PROD през Azure App Service Environment Variable `Azure__SignalR__ConnectionString`; локално остава празен, за да работи вграденият SignalR).
- Конфигуриран е с `ServerStickyMode = ServerStickyMode.Required` и `InitialHubServerConnectionCount = 2` (оптимизирано за App Service F1 + SignalR Free Tier).
- При изтриване на `Azure__SignalR__ConnectionString` и рестарт приложението автоматично се връща към локалния SignalR.

---

## 📊 Azure Application Insights, Компресия и Тайни (`Web.ManagerV2`)

- **Application Insights (`papmgr2-insights` → Log Analytics `papmgr2-logs`, RG `WebApp`, `westeurope`)**:
  - Retention `30 дни`, Daily Cap `0.15 GB/ден` (~4.5 GB/мес., под 5 GB Free квотата).
  - Активира се условно в `Startup.cs` (`Microsoft.ApplicationInsights.AspNetCore 3.2.0`) само при зададен `APPLICATIONINSIGHTS_CONNECTION_STRING`.
- **Response Compression**: активирани `Brotli` + `Gzip` (`EnableForHttps = true`) в `Startup.cs`.
- **AutoMapper LicenseKey**: чете се от `Configuration["AutoMapper:LicenseKey"]` (в PROD през `AutoMapper__LicenseKey` в App Service, локално в `dotnet user-secrets`).

---

## 🐳 Локален Podman Деплой на `papsrv01` (`Web.ManagerV2`)

Освен в Azure App Service (`PapMgr2`), `Web.ManagerV2` се деплойва и локално на `papsrv01` (RHEL 9, rootful Podman 5.x, мрежа `papunov`):
- **Локален Docker Registry**: контейнер `docker-registry` (`docker.io/library/registry:2`) на порт `5000` (volume `docker-registry-data`, `REGISTRY_STORAGE_DELETE_ENABLED=true`, `/etc/containers/registries.conf.d/010-local-registry.conf`).
- **Контейнер на сайта**: `papmgr2` от образ `localhost:5000/personalmanager:<tag>`, порт `8080` вътре в мрежа `papunov` (публикуван локално на `127.0.0.1:8085:8080` за healthcheck), стартиран като non-root `USER app` (`UID/GID 1654`), volume `papmgr2-dataprotection:/home/app/.aspnet/DataProtection-Keys` (`chown 1654:1654`) и `--env-file /home/papunov/PersonalManager/papmgr2.env` (без `Azure__SignalR__ConnectionString`, за да ползва вградения локален SignalR).
- **CI/CD (`azure-pipelines.yml`)**: self-hosted Azure Pipelines agent в `/home/papunov/azagent` (pool `papsrv01`, systemd услуга `vsts.agent.papunov.papsrv01.papsrv01.service`, Azure DevOps pipeline `definitionId=6`), който при push в `master` минава **Stage 1 (`BuildAndDeploy`)**: Gitleaks → `.NET 10` Podman build + `dotnet test` → push в `localhost:5000/personalmanager` → Trivy → deploy на `papmgr2` + `/health/ready` + rollback, и **Stage 2 (`DeployAzure`)**: публикува Windows-trimmed `.zip` и деплойва автоматично към Azure App Service `PapMgr2` през Kudu OneDeploy (`AZURE_PAPMGR2_PUBLISH_USER` / `AZURE_PAPMGR2_PUBLISH_PASS` като secret pipeline променливи) + проверка на `https://papmgr2.azurewebsites.net/health/ready`.
- **MSBuild & `.NET 10` Docker особености**:
  - `FilterUnneededRuntimesFromPublish` в `Web.ManagerV2.csproj` е ограничен до `Condition="'$(OS)' == 'Windows_NT' and '$(DisableLinuxRuntimeTrim)' != 'true'"`, за да не изтрива `runtimes/linux` при контейнерни билдове.
  - В `Dockerfile` `dotnet publish` **не** трябва да ползва `--no-restore` (след копиране на `.razor` файловете е нужен restore за `Microsoft.AspNetCore.App.Internal.Assets`, иначе `/_framework/blazor.server.js` липсва и връща `404`); има вградена build проверка `test -f /app/publish/wwwroot/_framework/blazor.server.js`.
- **Локален достъп (`https://papmgr2.local`)**: през `nginx_proxy_manager` (`papmgr2:8080`, **Websockets Support** + **Force SSL**, self-signed SAN сертификат в `/home/papunov/certs/papmgr2.local.{crt,key}`), с добавен Entra ID Redirect URI `https://papmgr2.local/signin-oidc` и увеличени Nginx буфери в **Advanced** (`proxy_buffer_size 128k; proxy_buffers 4 256k; proxy_busy_buffers_size 256k; large_client_header_buffers 4 32k;`) заради размера на OpenID Connect cookie хедъра при `POST /signin-oidc`.

---

## 🛡️ Надеждност, Сигурност, Кеширане и Тестове (`Web.ManagerV2`)

- **Health Checks (`Startup.cs`, `Web.ManagerV2/Infrastructure/`)**:
  - `GET /health/live` (анонимен, tag `live`) — проверка дали процесът работи (`self`).
  - `GET /health/ready` (анонимен, tag `ready`) — `MongoDbHealthCheck` с реален `ping` към MongoDB Atlas (5s timeout) и JSON отговор през `HealthCheckResponseWriter` (вкл. поле `version` от `AppVersionInfo`).
- **Автоматично версиониране (`AppVersionInfo`, `Web.ManagerV2.csproj`, `MainLayout.razor`)**:
  - Детерминирана версия `vYYYY.MM.DD-<7-char-sha>` (от датата и SHA на Git commit-а), еднаква за локалния `papsrv01` Podman билд (`--build-arg GIT_SHA/COMMIT_DATE/BUILD_ID`) и Azure App Service (`dotnet publish`). Показва се във футъра на сайта (с tooltip за Build ID и час на билда) и в `/health/live` & `/health/ready`.
  - В `azure-pipelines.yml` деплоят на `papsrv01` проверява `http://127.0.0.1:8085/health/ready` (до 15 опита × 2s) и при неуспех автоматично прави **rollback** към предишния образ на контейнера `papmgr2`.
- **Rate Limiting (`AddRateLimiter` / `UseRateLimiter`)**:
  - Политика `cron` (FixedWindow: 10 req/min) за `BrokerSyncCronController` и `AutomationController`.
  - Политика `webhook` (SlidingWindow: 60 req/min) за `TelegramWebhookController`.
  - Политика `upload` (FixedWindow: 30 req/min) за `UploadController`.
- **Security Headers (`SecurityHeadersMiddleware`)**: автоматично добавя `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin` и `Permissions-Policy: camera=(self), microphone=(), geolocation=()`.
- **Кеширане (`IMemoryCache`)**:
  - `ManagerService.GetCategories()` (15 min TTL, инвалидация при добавяне на категория).
  - `InvestmentService`: БНБ курсове (`GetRateForDate` 6h, `GetRateForDateApproximately` 1h, `GetLatestBNBRate`/`GetLatestCurrencyRate`/`GetBNBRates` 15m с инвалидация в `AddRateForDate`) и `GetStockPriceEntries` (10m с инвалидация в `AddNewStockPriceEntries`).
- **Автоматизирани тестове (`PersonalManager.Tests`, `xUnit`, `.NET 10`)**:
  - Покриват `SysFunctions` (`Convertors`, `MonthYearValidator`, `Validators`, `RegexValidators`) и инфраструктурни компоненти (`SecurityHeadersMiddleware`, `MongoDbHealthCheck`, `HealthCheckResponseWriter`).
  - Изпълняват се автоматично като CI gate вътре в `Dockerfile` (`dotnet test -c Release`) преди `dotnet publish`.
- **Security Checks (`Directory.Build.props`, `.gitleaks.toml`, `azure-pipelines.yml`)**:
  - `NuGetAudit` (`NuGetAuditMode=all`, `NuGetAuditLevel=high`) и `.NET` Security Analyzers (`EnableNETAnalyzers=true`, `AnalysisModeSecurity=Recommended`) за всички проекти.
  - **Gitleaks** secret scan преди `podman build` (с `.gitleaks.toml` allowlist за статични ресурси, тестове и `localhost` dev стойности).
  - **Trivy** container image scan след `podman push` (`HIGH,CRITICAL` отчет + блокиране на `CRITICAL` уязвимости с наличен fix `--ignore-unfixed`).
- **Допълнителни продуктови модули (`Web.ManagerV2` & `SysFunctions`)**:
  - **Privacy Mode (`window.pmPrivacy`)**: бутон „Око“ в `MainLayout.razor`, замъглява суми и валути (`.pm-sensitive` + автоматичен DOM observer) с hover-to-peek и `localStorage` запазване.
  - **PWA Shortcuts (`manifest.json`)** и **Персонализиран Dashboard (`Index.razor`)** с пренареждане и скриване на уиджети (`window.pmDashboardPrefs`).
  - **НАП FIFO & WHT & Tax-Loss Harvesting (`SysFunctions/Investments/NapTaxCalculator.cs`)** + **3-листов Excel експорт (`IExcelService.GenerateNapDeclarationExcel`)** в `/investments/declaration` (с batch `Task.WhenAll` заявки `GetAllStockOrdersAsync`/`GetAllDividendsAsync`), **XIRR / валутна и концентрационна експозиция** в `/investments`, и **TWR / Max Drawdown (`PortfolioPerformanceCalculator.cs`)** в `/net-worth`.
  - **BankImports Fuzzy дедупликация** (±2 дни, същата сума и посока) + **Split транзакции** + авто-предложение за правило при 2+ ръчни категоризации + **AI засичане на кешбек** (`BankStatementAiParser.IsCashbackCandidate`, `operationType: Cashback` / `isCashback`) с автоматично прехвърляне на маркираните `Credit` постъпления към инвестиционната колекция `Cashbacks` (`OrderID = BANK-CB-<DedupHash>`, избор на целеви брокер или автоматичен `Кредитна карта (<BankName>)`).
  - **Проактивни алерги и JobStatuses мониторинг (`IProactiveInsightsService`)**: `POST /api/cron/proactive-insights`, UI бутони в `Settings` и Telegram `/summary` команда (аномалии в разходи >125% спрямо 3-мес. средно, 14-дневни авто/лизинг срокове, предиктивни сервизни интервали ≤21 дни, аномалии в разхода на гориво >15%, 2+ поредни грешки в `JobStatuses`).
  - **Предиктивна поддръжка и TCO за автомобили (`SysFunctions/Cars/CarPredictiveCalculator.cs`)**: изчислява реално дневно темпо (`CarDrivingStats` телематика с fallback към `FuelRecords`), прогнозен падеж `min(kmDate, calendarDate)` + 90-дневен сервизен бюджет в `/cars/maintenance`, разширен TCO с месечна проекция в `/cars/statistics` и детектор за аномалия в горивото (>15% за последните 2 зареждания) в `/cars/fuel-records`.
  - **Умни спестовни цели с ETA & Буфер (`SysFunctions/SavingsGoalCalculator.cs`)**: опционални `TargetSum` / `TargetDate` в `Saving`, 90-дневно темпо на вноски, нужна месечна вноска, прогнозна ETA, статус (*Постигната / По план / Изоставаш*), диалог `EditSavingGoalDialog` и *Emergency Fund Runway* в `/savings`.
  - **Telegram Inline потвърждения**: `CallbackQuery` (`pm_confirm:` / `pm_cancel:`) за разчетени касови бележки + AI What-If deep-link от `/fire-calculator` към `/ai-assistant?prompt=...` + глобални клавишни шорткъти (`Alt+P`, `Alt+N`, `Alt+Q`, `?`).
  - **Safe-to-Spend & сравнение от заплата до заплата (`SysFunctions/SafeToSpendCalculator.cs`)**: уиджет в `Index.razor` за свободен дневен лимит до следващата заплата (обичайният ден се засича автоматично като медиана от историята в `Salaries` с опция за ръчна настройка `PaydayDay` в `/settings`) + сравнение Ден 1–N от текущата заплата спрямо първите N дни на предходната заплата.
  - **1-Click AI Резюме**: бутони „Обобщи с AI“ в `/monthly-review` и `/transaction-analysis`, изпращащи агрегирани показатели към `IGeminiAiService.AskFinancialQuestionAsync`.
  - **Ценови аларми (`PriceAlerts` колекция, `SysFunctions/PriceAlertEvaluator.cs`, `/price-alerts`)**: таргет цени (`Above`/`Below`) за акции (`Stocks`) и валути (`BNBRates`), проверявани автоматично от `ProactiveInsightsService` с Telegram + Push известяване.
  - **Годишен обзор (`SysFunctions/YearlyReviewCalculator.cs`, `/yearly-review`)**: годишен „Financial Wrapped“ — общ приход/разход, % спестявания, топ 5 категории и търговци, дивиденти, разходи за коли и промяна на Net Worth.
  - **Гаранции на покупки (`Transaction.WarrantyUntil`)**: опционална крайна дата на гаранция в `AddNewTransaction` (с бутони `+1 г.` / `+2 г.`), автоматично създаваща `Reminder` 30 дни преди изтичане + мониторинг в `ProactiveInsightsService`.
  - **Вградено Wiki (`/wiki`) & Контекстен мини-хелп (`PageDocumentationCatalog.cs`, `PageHelpPopover.razor`)**: централизирана документация за всички страници в `Web.ManagerV2` с търсене, филтри по група и контекстен бутон `?` в горната лента на всяка страница. **Правило**: всяка нова страница или функционалност задължително обновява `PageDocumentationCatalog.cs`.
