# Музичний стрімінговий сервіс

Проєкт моделює дані музичного стрімінгового сервісу. Користувачі можуть переглядати музичний каталог (виконавці, треки, релізи), створювати плейлисти, зберігати публічні плейлисти інших користувачів, додавати треки до улюбленого, стежити за виконавцями та переглядати історію прослуховувань. Також передбачено підписки Free та Premium.

Обсяг завдання 1: лише ER-модель (Mermaid `erDiagram`), без SQL DDL та ORM.

## Структура
- `spec.md` — сутності, атрибути, зв'язки, критерії прийняття
- `model/music-streaming.mmd` — ER-модель (джерело)
- `ai/` — повний слід промптів і аудит виходу AI
- `adr/` — архітектурні рішення (ADR)
- `DEFENSE.md` — пояснення домену, ключових рішень та перевірки моделі

## ER-діаграма

```mermaid
erDiagram
    USER {
        UUID id PK
        string email UK
        string username
        timestamp created_at
    }

    ARTIST {
        UUID id PK
        string name
    }

    TRACK {
        UUID id PK
        string title
    }

    RELEASE {
        UUID id PK
        string title
        string type
        timestamp release_date
    }

    RELEASE_TRACK {
        UUID id PK
        UUID release_id FK
        UUID track_id FK
        int track_number
    }

    PLAYLIST {
        UUID id PK
        UUID user_id FK
        string name
        string cover
        boolean is_public
    }

    PLAYLIST_TRACK {
        UUID id PK
        UUID playlist_id FK
        UUID track_id FK
        timestamp added_at
    }

    SAVED_PLAYLIST {
        UUID id PK
        UUID user_id FK
        UUID playlist_id FK
        timestamp saved_at
    }

    FAVORITE_TRACK {
        UUID id PK
        UUID user_id FK
        UUID track_id FK
        timestamp added_at
    }

    LISTENING_HISTORY {
        UUID id PK
        UUID user_id FK
        UUID track_id FK
        timestamp played_at
    }

    SUBSCRIPTION {
        UUID id PK
        UUID user_id FK
        string type
        timestamp start_date
        timestamp end_date
    }

    USER ||--o{ PLAYLIST : creates
    USER ||--o{ SUBSCRIPTION : has
    USER ||--o{ SAVED_PLAYLIST : saves
    PLAYLIST ||--o{ SAVED_PLAYLIST : saved_by

    USER ||--o{ FAVORITE_TRACK : favorites
    TRACK ||--o{ FAVORITE_TRACK : added_to

    USER ||--o{ LISTENING_HISTORY : has
    TRACK ||--o{ LISTENING_HISTORY : appears_in

    USER }o--o{ ARTIST : follows

    ARTIST }o--o{ TRACK : performs
    ARTIST }o--o{ RELEASE : participates_in

    RELEASE ||--|{ RELEASE_TRACK : contains
    TRACK ||--o{ RELEASE_TRACK : included_in

    PLAYLIST ||--o{ PLAYLIST_TRACK : contains
    TRACK ||--o{ PLAYLIST_TRACK : added_to
```

## Основні правила
- Один користувач може мати декілька записів Subscription за різні періоди.
- Користувач може створити максимум 5 власних плейлистів.
- Зберігати можна лише публічні плейлисти інших користувачів.
- Один користувач може додати конкретний трек до улюбленого лише один раз.
- Запис ListeningHistory створюється після щонайменше 30 секунд прослуховування.
- Допустимі типи підписки: Free та Premium.
- Один трек може входити до декількох релізів, а його позиція визначається через ReleaseTrack.
- Видалення плейлиста видаляє пов'язані записи SavedPlaylist.
- Видалення користувача видаляє всі пов'язані з ним дані.

