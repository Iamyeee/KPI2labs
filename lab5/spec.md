# Специфікація архітектури (Component Model) — Сервіс бронювання коворкінгу

## 1. Призначення та межа системи
Система забезпечує бронювання робочих місць і просторів у коворкінгу, керування тарифами та додатковими зручностями, а також проведення оплат і сповіщень резидентів.

- **Всередині межі системи:** веб/клієнтський інтерфейс (UI), публічний API-шар (API Gateway / Backend API), прикладні та доменні сервіси (`BookingService`, `WorkspaceCatalogService`, `PaymentService`, `NotificationDispatcher`), шар доступу до даних (`Data Access`) та реляційна база даних (`Database`).
- **Зовні межі системи (зовнішні інтеграції):** платіжний шлюз (`Payment Gateway`), провайдер SMS/Email/Push (`Notification Provider`), сервіс ідентифікації/авторизації (`Identity / OAuth Provider`).

## 2. Компоненти за шарами та інтерфейси
- **UI (`Web / Resident Client`)**
  - *Required interfaces:* `IBookingApi`, `IWorkspaceCatalogApi`, `IAuthApi`
- **API (`Backend API / Controller Layer`)**
  - *Provided interfaces:* `IBookingApi`, `IWorkspaceCatalogApi`, `IAuthApi`
  - *Required interfaces:* `IBookingCommandService`, `IAvailabilityQueryService`, `IPaymentOrchestrationService`, `IIdentityTokenVerifier`
- **Сервіси (`Domain & Application Services`)**
  - `BookingService` — перевірка доступності, створення/скасування бронювань, застосування тарифів і зручностей (`Provided: IBookingCommandService, IAvailabilityQueryService`; `Required: IBookingRepository, IWorkspaceRepository, ITariffRepository, IPaymentOrchestrationService, INotificationService`)
  - `PaymentService` — ініціалізація та підтвердження оплат (`Provided: IPaymentOrchestrationService`; `Required: IPaymentRepository, IPaymentGatewayClient, INotificationService`)
  - `NotificationService` — формування й відправка сповіщень (`Provided: INotificationService`; `Required: IMessagingGatewayClient`)
- **Data Access (`Repositories / ORM Layer`)**
  - `BookingRepository`, `WorkspaceRepository`, `TariffRepository`, `PaymentRepository` (`Provided: IBookingRepository, IWorkspaceRepository, ITariffRepository, IPaymentRepository`; `Required: IDbConnection / QueryExecutor`)
- **БД (`Relational Database`)**
  - Зберігає сутності та стани домену (`Resident`, `Workspace`, `Amenity`, `TariffPlan`, `Booking`, `Payment`).
- **Зовнішні інтеграції**
  - `PaymentGatewayClient` -> зовнішній платіжний шлюз
  - `MessagingGatewayClient` -> зовнішній SMS/Email провайдер
  - `IdentityClient` -> зовнішній OAuth/Identity провайдер

## 3. Трасування до попередніх моделей
- **Модель даних (ER):** сутності `Resident`, `Workspace`, `Amenity`, `TariffPlan`, `Booking`, `Payment` відображаються на відповідні репозиторії `Data Access` та таблиці/схему `Database`.
- **Вимоги:** сценарії пошуку вільного місця, бронювання з вибором зручностей/тарифу та оплати розподілені між `UI`, `API`, `BookingService` і `PaymentService`.
- **Взаємодія та процес:** послідовність кроків (перевірка доступності -> резервування -> оплата -> підтвердження/сповіщення) реалізована залежностями між `API`, `BookingService`, `PaymentService`, `NotificationService` та зовнішніми адаптерами.

## 4. Критерії якості та перевірки
1. Усі внутрішні модулі згруповані у чітку межу системи, зовнішні сервіси винесені за межу.
2. Кожен компонент має явно визначені `provided` та `required` інтерфейси й залежності без циклів.
3. Усі ключові сутності, процеси та вимоги з попередніх лаб мають простежувану точку в архітектурі.
4. Декларативна діаграма та її рендер повністю відповідають цьому `spec.md`.
