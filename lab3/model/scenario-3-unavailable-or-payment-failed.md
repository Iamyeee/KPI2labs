# Сценарій 3: Простір недоступний або не пройшла оплата

```mermaid
sequenceDiagram
    autonumber
    actor Resident
    participant BookingService
    participant WorkspaceService
    participant PaymentService

    Resident->>+BookingService: bookSpace(residentId, workspaceId, slot)
    BookingService->>+WorkspaceService: checkAvailability(workspaceId, slot)
    WorkspaceService-->>-BookingService: isAvailable = true

    BookingService->>BookingService: createDraftBooking(residentId, workspaceId, slot)

    alt Простір став недоступним до оплати
        BookingService->>WorkspaceService: releaseSlot(workspaceId, slot)
        BookingService->>BookingService: cancelBooking(bookingId, reason = UNAVAILABLE)
        BookingService-->>Resident: bookingFailed(reason = UNAVAILABLE, slotReleased = true)
    else Оплата не пройшла або скасована
        BookingService->>+PaymentService: processPayment(bookingId, amount)
        PaymentService-->>-BookingService: paymentStatus = FAILED_OR_CANCELED
        BookingService->>WorkspaceService: releaseSlot(workspaceId, slot)
        BookingService->>BookingService: cancelBooking(bookingId, reason = PAYMENT_FAILED)
        BookingService-->>Resident: bookingFailed(reason = PAYMENT_FAILED, slotReleased = true)
    end

    deactivate BookingService
```
