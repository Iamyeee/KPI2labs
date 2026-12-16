
# Промпт 3 — ListeningHistory, SavedPlaylist та уточнення зв'язків (spec v3 = spec.md)

## Промпт

spec оновлено: уточнено правило створення записів `ListeningHistory` після 30 секунд прослуховування; збереження чужих публічних `Playlist` винесено в окрему сутність `SavedPlaylist`; уточнено зв'язок `Playlist–Track` та інші вимоги за результатами аудиту prompt-2. Згенеруй діаграму ще раз, врахуй усі критерії.

(повний текст — `spec.md` цього репозиторію)

## Відповідь AI

```mermaid
erDiagram
    USER {
        UUID id PK
        string email
        string username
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
        string release_type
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
        string visibility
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
    }

    USER ||--o{ PLAYLIST : creates
    USER ||--o{ SAVED_PLAYLIST : saves
    PLAYLIST ||--o{ SAVED_PLAYLIST : saved_by

    USER }o--o{ ARTIST : follows

    USER ||--o{ LISTENING_HISTORY : has
    TRACK ||--o{ LISTENING_HISTORY : appears_in

    ARTIST }o--o{ TRACK : performs
    ARTIST }o--o{ RELEASE : participates_in

    RELEASE ||--|{ RELEASE_TRACK : contains
    TRACK ||--o{ RELEASE_TRACK : included_in

    PLAYLIST ||--o{ PLAYLIST_TRACK : contains
    TRACK ||--o{ PLAYLIST_TRACK : added_to

    USER ||--o| SUBSCRIPTION : has
```

## Аудит

Виправлення за результатами prompt-1/2 внесено:

1. Збереження чужих Playlist винесено в окрему сутність `SavedPlaylist`, що відокремлює його від авторства Playlist.
2. `ListeningHistory` доповнено посиланнями на User і Track та часом прослуховування `played_at`. Правило створення запису після 30 секунд прослуховування зафіксовано у специфікації.
3. Для зв'язку Playlist–Track використовується `PlaylistTrack` з атрибутом `added_at`, який дозволяє визначати порядок додавання треків.
4. `ReleaseTrack` зберігає `track_number`, що визначає позицію Track у конкретному Release.

Остаточна перевірка відповідності критеріям та аналіз залишкових розбіжностей — у `prompt-4.md`.
