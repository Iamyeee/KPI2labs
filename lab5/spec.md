# Архітектура (Component Diagram) — Сервіс бронювання коворкінгу

## Мета
Описати компонентну архітектуру сервісу бронювання коворкінгу: визначити межу системи, ключові компоненти (UI, API, сервіси, Data Access, БД), зовнішні інтеграції, provided/required-інтерфейси та залежності, узгоджені з логічною ER-моделлю, вимогами, взаємодією та процесом.

## Межа системи та ключові компоненти

### Клієнт та API
* **Resident / Admin UI** — клієнтський інтерфейс для пошуку робочих місць, оформлення та скасування бронювань, перегляду тарифів і оплат.
* **Backend API / Gateway** — приймає запити від UI, перевіряє автентифікацію/права доступу, маршрутизує команди та запити до доменних сервісів.

### Сервіси (бізнес-логіка)
* **BookingService** — керує життєвим циклом бронювань (`Booking`), перевіряє доступність просторів (`Workspace`) та застосовує активні тарифні плани (`TariffPlan`) і зручності (`Amenity`).
* **PaymentService** — координує створення, проведення та статус оплат (`Payment`) для резидентів (`Resident`).
* **NotificationService** — формує та надсилає сповіщення щодо підтвердження, зміни або скасування бронювання й оплати.

### Доступ до даних та сховище
* **Data Access Layer (Repositories)** — абстрагує роботу з даними (`BookingRepository`, `WorkspaceRepository`, `TariffRepository`, `PaymentRepository`, `ResidentRepository`).
* **Relational Database** — зберігає стан сутностей `Resident`, `Workspace`, `Booking`, `Amenity`, `Payment`, `TariffPlan`.

### Зовнішні системи та інтеграції (поза межею системи)
* **Payment Gateway** — зовнішній платіжний шлюз для проведення списань і статусів оплат.
* **SMS / Email / Push Provider** — зовнішній сервіс доставки повідомлень резидентам.
* **Identity / OAuth Provider** — зовнішній провайдер автентифікації та видачі токенів.

## Основні інтерфейси (Provided / Required)
* **Backend API**: *Provided* — `IBookingApi`, `IWorkspaceApi`, `IPaymentApi`; *Required* — `IBookingService`, `IPaymentService`, `ITokenVerifier`.
* **BookingService**: *Provided* — `IBookingService`; *Required* — `IBookingRepository`, `IWorkspaceRepository`, `ITariffRepository`, `IPaymentService`, `INotificationService`.
* **PaymentService**: *Provided* — `IPaymentService`; *Required* — `IPaymentRepository`, `IPaymentGatewayClient`, `INotificationService`.
* **NotificationService**: *Provided* — `INotificationService`; *Required* — `IMessagingClient`.
* **Data Access Layer**: *Provided* — `IBookingRepository`, `IWorkspaceRepository`, `ITariffRepository`, `IPaymentRepository`; *Required* — `IDbExecutor`.

## Out of Scope
* Детальна конфігурація кластерів Kubernetes, балансувальників навантаження та CI/CD-пайплайнів.
* Внутрішня реалізація сторонніх платіжних шлюзів та поштових/SMS-провайдерів.
* Фінансова бухгалтерська звітність поза межами статусів оплат у домені.

## Вимоги до діаграми та критерії прийому
1. Усі внутрішні компоненти згруповані всередині чіткої межі системи, а зовнішні інтеграції винесені за її межі.
2. Кожен компонент і залежність простежуються до попередніх моделей (ER-модель, вимоги, взаємодія, процес).
3. Для ключових компонентів чітко позначені `provided` та `required` інтерфейси й напрямок залежностей.
4. Декларативний опис діаграми (Mermaid / PlantUML) та її візуальний рендер узгоджені з цим `spec.md`.
