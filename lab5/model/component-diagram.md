# Компонентна діаграма — Сервіс бронювання коворкінгу

Діаграма узгоджена з `lab5/spec.md` та попередніми артефактами (ER-модель, вимоги, взаємодія, процес).

```mermaid
flowchart TB
    subgraph External["Зовнішні системи (поза межею системи)"]
        IdentityExt["Identity / OAuth Provider"]
        PaymentExt["Payment Gateway"]
        NotifyExt["SMS / Email / Push Provider"]
    end

    subgraph SystemBoundary["Межа системи: Сервіс бронювання коворкінгу"]
        UI["Resident / Admin UI<br/>(req: IBookingApi, IWorkspaceApi, IPaymentApi)"]
        API["Backend API / Gateway<br/>(prov: IBookingApi, IWorkspaceApi, IPaymentApi<br/>req: IBookingService, IPaymentService, ITokenVerifier)"]

        subgraph Services["Сервіси (бізнес-логіка)"]
            BookingSvc["BookingService<br/>(prov: IBookingService<br/>req: IBookingRepository, IWorkspaceRepository, ITariffRepository, IPaymentService, INotificationService)"]
            PaymentSvc["PaymentService<br/>(prov: IPaymentService<br/>req: IPaymentRepository, IPaymentGatewayClient, INotificationService)"]
            NotifySvc["NotificationService<br/>(prov: INotificationService<br/>req: IMessagingClient)"]
        end

        subgraph DataLayer["Доступ до даних та сховище"]
            DAL["Data Access Layer (Repositories)<br/>(prov: IBookingRepository, IWorkspaceRepository, ITariffRepository, IPaymentRepository<br/>req: IDbExecutor)"]
            DB[("Relational Database<br/>Resident, Workspace, Booking,<br/>Amenity, Payment, TariffPlan")]
        end

        IdentityClient["Identity / Token Adapter<br/>(req: ITokenVerifier)"]
        PaymentClient["Payment Gateway Adapter<br/>(req: IPaymentGatewayClient)"]
        NotifyClient["Messaging Adapter<br/>(req: IMessagingClient)"]
    end

    UI -->|"IBookingApi / IWorkspaceApi / IPaymentApi"| API
    API -->|"ITokenVerifier"| IdentityClient
    IdentityClient -.->|"OAuth / OIDC"| IdentityExt

    API -->|"IBookingService"| BookingSvc
    API -->|"IPaymentService"| PaymentSvc

    BookingSvc -->|"IBookingRepository / IWorkspaceRepository / ITariffRepository"| DAL
    BookingSvc -->|"IPaymentService"| PaymentSvc
    BookingSvc -->|"INotificationService"| NotifySvc

    PaymentSvc -->|"IPaymentRepository"| DAL
    PaymentSvc -->|"IPaymentGatewayClient"| PaymentClient
    PaymentSvc -->|"INotificationService"| NotifySvc

    NotifySvc -->|"IMessagingClient"| NotifyClient
    PaymentClient -.->|"Payment API"| PaymentExt
    NotifyClient -.->|"SMS / Email / Push"| NotifyExt

    DAL -->|"IDbExecutor"| DB
```
