# Запит 2

**Мій запит:**

Онови ER-діаграму в Mermaid (erDiagram) за моїми уточненнями:
1. Це логічна модель, тому без PK, FK, UK та зайвих полів *_id.
2. Без проміжної сутності BookingAmenity — зв'язок Booking та Amenity зроби напряму як M:N.
3. Зв'язок між Booking та Payment зроби 1:1.
4. Усі сутності та атрибути залиш ті самі: Resident, TariffPlan, Workspace, Booking, Amenity, Payment.

Дай лише оновлений код erDiagram.

---

**Відповідь AI:**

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
```
Перевірив: прибрав зайву сутність, кардинальності тепер збігаються зі спекою, але потрібно ще перенести схему в README
