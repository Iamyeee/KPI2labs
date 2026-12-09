# Activity-діаграма — Забронювати простір

```mermaid
flowchart TD
    Start((Start)) --> Req["Resident подає запит на бронювання (spaceId, slot, amenity?)"]
    Req --> CheckConflict["BookingService через WorkspaceService перевіряє доступність слота"]
    CheckConflict --> HasConflict{"Є конфлікт часу?"}

    HasConflict -- "Так" --> AltSlots["WorkspaceService підбирає альтернативні слоти"]
    AltSlots --> SendConflict["BookingService надсилає повідомлення Resident про конфлікт"]
    SendConflict --> EndConflict((End))

    HasConflict -- "Ні" --> CreatePending["BookingService створює очікувальне бронювання"]
    CreatePending --> Fork(["=== Fork ==="])

    Fork --> AmenityBranch["Перевірка та резервування опції (AmenityService, якщо обрана)"]
    Fork --> PayBranch["Запит на оплату (PaymentService)"]

    AmenityBranch --> Join(["=== Join ==="])
    PayBranch --> Join

    Join --> CheckResult{"Оплата пройшла і простір доступний?"}

    CheckResult -- "Так" --> ConfirmBooking["BookingService підтверджує бронювання"]
    ConfirmBooking --> SendSuccess["BookingService надсилає повідомлення Resident про успіх"]
    SendSuccess --> EndSuccess((End))

    CheckResult -- "Ні або немає відповіді" --> ReleaseSlot["WorkspaceService звільняє слот (releaseSlot)"]
    ReleaseSlot --> CancelBooking["BookingService скасовує бронювання (cancelBooking)"]
    CancelBooking --> SendFail["BookingService надсилає повідомлення Resident про відмову/збій"]
    SendFail --> EndFail((End))
```
