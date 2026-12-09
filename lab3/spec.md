# Завдання 3 — Взаємодія (Sequence Diagram)

## 1. Обраний прецедент та сценарії (із Завдання 2)
* **Прецедент:** `UC-1` — Оформлення бронювання робочого місця з оплатою.
* **Сценарій 1 (Основний потік):** Успішне бронювання робочого місця з опціональним додаванням послуги (`UC-3`) та підтвердженою оплатою.
* **Сценарій 2 (Альтернативний потік A1):** Конфлікт часу — обране робоче місце вже зайняте на вказаний інтервал.
* **Сценарій 3 (Альтернативний потік A2):** Помилка оплати (`UC-4`) — платіжний шлюз відхиляє транзакцію, резерв автоматично скасовується.

---

## 2. Учасники взаємодії (узгоджено з ER-моделлю Завдання 1)
* `Client` (Актор: Клієнт — Гість або Резидент, відповідає сутності `Resident`)
* `BookingController` (Контролер запитів бронювання)
* `WorkspaceService` (Сервіс робочих місць та додаткових опцій — сутності `Workspace`, `Amenity`)
* `BookingRepository` (Репозиторій бронювань — сутність `Booking`)
* `PaymentService` (Сервіс платежів — сутність `Payment`)
* `PaymentGateway` (Зовнішній актор: Платіжний сервіс)

---

## 3. Sequence-діаграми за сценаріями

### 3.1. Сценарій 1: Успішне бронювання робочого місця з оплатою
```mermaid
sequenceDiagram
    actor Client
    participant BookingController
    participant WorkspaceService
    participant BookingRepository
    participant PaymentService
    actor PaymentGateway

    Client->>BookingController: submitBookingRequest(workspaceId, startTime, endTime, amenityId?)
    activate BookingController

    BookingController->>WorkspaceService: checkAvailability(workspaceId, startTime, endTime)
    activate WorkspaceService
    WorkspaceService->>BookingRepository: findOverlappingBookings(workspaceId, startTime, endTime)
    activate BookingRepository
    BookingRepository-->>WorkspaceService: emptyList()
    deactivate BookingRepository
    WorkspaceService->>WorkspaceService: calculateBasePrice(workspaceId, startTime, endTime)
    WorkspaceService-->>BookingController: availabilityConfirmed(basePrice)
    deactivate WorkspaceService

    opt Додано додаткову послугу (UC-3: Amenity)
        BookingController->>WorkspaceService: attachAmenity(amenityId)
        activate WorkspaceService
        WorkspaceService-->>BookingController: updatedTotalPrice(totalPrice)
        deactivate WorkspaceService
    end

    BookingController->>BookingRepository: createPendingBooking(residentId, workspaceId, startTime, endTime, totalPrice)
    activate BookingRepository
    BookingRepository-->>BookingController: bookingCreated(bookingId, status="PENDING")
    deactivate BookingRepository

    BookingController->>PaymentService: initiatePayment(bookingId, totalPrice)
    activate PaymentService
    PaymentService->>PaymentGateway: chargeCard(bookingId, totalPrice)
    activate PaymentGateway
    PaymentGateway-->>PaymentService: paymentSucceeded(transactionId)
    deactivate PaymentGateway
    PaymentService->>PaymentService: savePaymentRecord(bookingId, transactionId, status="PAID")
    PaymentService-->>BookingController: paymentConfirmed(paymentId)
    deactivate PaymentService

    BookingController->>BookingRepository: updateBookingStatus(bookingId, "CONFIRMED")
    activate BookingRepository
    BookingRepository-->>BookingController: bookingConfirmed(bookingId)
    deactivate BookingRepository

    BookingController-->>Client: returnBookingConfirmation(bookingId, "CONFIRMED")
    deactivate BookingController
