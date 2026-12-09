# Сценарій 2: Конфлікт часу з уже існуючим бронюванням

```mermaid
sequenceDiagram
    autonumber
    actor Resident
    participant BookingService
    participant WorkspaceService

    Resident->>+BookingService: bookSpace(residentId, workspaceId, slot)
    BookingService->>+WorkspaceService: checkAvailability(workspaceId, slot)
    WorkspaceService-->>-BookingService: conflictFound = true

    alt Потрібно підібрати найближчі вільні слоти
        BookingService->>+WorkspaceService: findAlternativeSlots(workspaceId, slot)
        WorkspaceService-->>-BookingService: alternativeSlots[]
        BookingService-->>Resident: conflictError(conflictFound, alternativeSlots[])
    else Альтернативні слоти не підібрано або не запитувались
        BookingService-->>Resident: conflictError(conflictFound, [])
    end

    deactivate BookingService
```
