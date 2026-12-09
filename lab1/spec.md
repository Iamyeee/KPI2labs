# Специфікація моделі даних (ER) — Сервіс бронювання коворкінгу

## 1. Намір та обсяг (Scope)
Спроєктувати логічну ER-модель для системи бронювання робочих місць та переговорних кімнат у коворкінгу.
**Поза обсягом (Out of scope):** фізична схема БД (SQL DDL), індекси, тригери, бухгалтерський облік та управління персоналом.

## 2. Сутності та атрибути
- **Resident (Резидент):** `id`, `full_name`, `email`, `phone`, `registered_at`.
- **TariffPlan (Тарифний план):** `id`, `title`, `monthly_price`, `included_hours`.
- **Workspace (Простір):** `id`, `code`, `type` (open_space, dedicated_desk, meeting_room), `capacity`, `hourly_rate`.
- **Booking (Бронювання):** `id`, `start_time`, `end_time`, `status`, `total_cost`.
- **Amenity (Додаткова опція):** `id`, `title`, `unit_price`.
- **Payment (Оплата):** `id`, `amount`, `method`, `paid_at`, `status`.

## 3. Зв'язки
- Один `Resident` може мати декілька `Booking` (1:N).
- Один `Resident` може оформити один активний `TariffPlan`, а один `TariffPlan` може бути обраний багатьма `Resident` (1:N).
- Одне `Booking` стосується одного `Workspace`, а `Workspace` бере участь у багатьох `Booking` (1:N).
- Одне `Booking` може містити багато `Amenity`, і одна `Amenity` може додаватися до багатьох `Booking` (M:N).
- Кожне `Booking` має одну `Payment` (1:1).

## 4. Критерії прийняття (Acceptance Criteria)
1. Модель подана декларативно у форматі Mermaid `erDiagram` без SQL DDL та зовнішніх ключів.
2. Усі сутності та атрибути відповідають розділу 2 цієї специфікації.
3. Модель приведена до третьої нормальної форми (3НФ), без транзитивних залежностей.
