# Запит 1

**Мій запит:**

Роблю лабу по ER-моделюванню, домен — бронювання коворкінгу. Ось накидав у spec.md основні сутності та зв'язки:
Далі сутності такі:
- Resident: id, full_name, email, phone, registered_at
- TariffPlan: id, title, monthly_price, included_hours
- Workspace: id, code, type (open_space, dedicated_desk, meeting_room), capacity, hourly_rate
- Booking: id, start_time, end_time, status, total_cost
- Amenity: id, title, unit_price
- Payment: id, amount, method, paid_at, status

Зв'язки такі:
- Resident -> Booking (1:N)
- TariffPlan -> Resident (1:N, у резидента один активний тариф)
- Workspace -> Booking (1:N)
- Booking <-> Amenity (M:N)
- Booking - Payment (1:1)

Глянь, чого тут не вистачає або що може бути неоднозначно (напиши 3 короткі уточнювальні питання), і накидай за цим описом першу версію ER-діаграми на Mermaid (erDiagram).

---

**Відповідь AI:**

Уточнювальні питання:
1. Чи потрібно зберігати історію зміни тарифів резидента, чи достатньо лише поточного тарифу?
2. Чи може бронювання існувати без оплати, а також чи допускається часткова оплата?
3. Чи можна додавати до одного бронювання декілька одиниць однакової додаткової послуги (Amenity)?

Перша версія ER-діаграми:

```mermaid
erDiagram
    TariffPlan {
        int id PK
        string title
        decimal monthly_price
        int included_hours
    }
    Resident {
        int id PK
        int tariff_plan_id FK
        string full_name
        string email UK
        string phone
        datetime registered_at
    }
    Booking {
        int id PK
        int resident_id FK
        int workspace_id FK
        datetime start_time
        datetime end_time
        string status
        decimal total_cost
    }
    Workspace {
        int id PK
        string code UK
        string type
        int capacity
        decimal hourly_rate
    }
    BookingAmenity {
        int booking_id PK,FK
        int amenity_id PK,FK
        int quantity
    }
    Amenity {
        int id PK
        string title
        decimal unit_price
    }
    Payment {
        int id PK
        int booking_id FK,UK
        decimal amount
        string method
        datetime paid_at
        string status
    }

    TariffPlan ||--o{ Resident : has
    Resident ||--o{ Booking : creates
    Workspace ||--o{ Booking : receives
    Booking ||--o{ BookingAmenity : includes
    Amenity ||--o{ BookingAmenity : provides
    Booking ||--o| Payment : has
