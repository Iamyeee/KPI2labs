# Сценарій 1: Успішне бронювання простору з опцією та оплатою

```mermaid
sequenceDiagram
    autonumber
    actor Resident
    participant BookingService
    participant WorkspaceService
    participant AmenityService
    participant PaymentService

    Resident->>+BookingService: bookSpace(residentId, workspaceId, slot, amenityId?)
    BookingService->>+WorkspaceService: checkAvailability(workspaceId, slot)
    WorkspaceService-->>-BookingService: isAvailable = true

    opt Обрано додаткову опцію (Amenity)
        BookingService->>+AmenityService: checkAndReserveAmenity(amenityId, slot)
        AmenityService-->>-BookingService: amenityPrice / reserved
    end

    BookingService->>BookingService: createPendingBooking(residentId, workspaceId, slot, totalAmount)
    BookingService->>+PaymentService: processPayment(bookingId, totalAmount)
    PaymentService-->>-BookingService: paymentStatus = PAID

    BookingService->>BookingService: confirmBooking(bookingId)
    BookingService-->>-Resident: bookingConfirmed(bookingId, status = CONFIRMED)
```
