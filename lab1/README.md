# Лабораторна робота 1 — Логічна ER-модель сервісу бронювання коворкінгу

Модель спроєктована на основі специфікації у [`spec.md`](./spec.md) та історії ітерацій з ШІ у каталозі [`./ai/`](./ai/). Це логічна модель у 3НФ: без фізичних ключів (`PK`/`FK`/`UK`), індексів, SQL DDL та проміжної сутності `BookingAmenity`.

## Діаграма сутностей і зв'язків (ER)

```mermaid
erDiagram
    TariffPlan ||--o{ Resident : has
    Resident ||--o{ Booking : creates
    Workspace ||--o{ Booking : receives
    Booking }o--o{ Amenity : includes
    Booking ||--|| Payment : has

    Resident {
        int id
        string full_name
        string email
        string phone
        datetime registered_at
    }

    TariffPlan {
        int id
        string title
        decimal monthly_price
        int included_hours
    }

    Workspace {
        int id
        string code
        string type
        int capacity
        decimal hourly_rate
    }

    Booking {
        int id
        datetime start_time
        datetime end_time
        string status
        decimal total_cost
    }

    Amenity {
        int id
        string title
        decimal unit_price
    }

    Payment {
        int id
        decimal amount
        string method
        datetime paid_at
        string status
    }
