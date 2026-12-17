# Prompt 2 — генерація Sequence-діаграм (GPT)

## Промпт

Побудуй три окремі Sequence-діаграми для Завдання 3 (музичний стримінговий сервіс) строго за моєю специфікацією.

Інструмент: PlantUML.

Ось специфікація `Lab3/spec.md`:

**Обраний Use Case:**

UC-07 «Додавання треку до плейлиста».

**Сценарії:**

- SC-01 — успішне додавання треку до власного плейлиста.
- SC-02 — повторне додавання того самого треку до власного плейлиста.
- SC-03 — спроба додавання треку до чужого плейлиста.

**Учасники:**

| Учасник | Тип | Відповідність ER |
|---|---|---|
| Registered User | Актор | User |
| UI/Controller | Інтерфейс / контролер | Технічний компонент |
| PlaylistService | Сервіс | Playlist, Playlist_Track, Track |
| DB | Сховище | User, Playlist, Playlist_Track, Track |

**Основна послідовність взаємодії:**

1. Registered User викликає `addTrackToPlaylist(playlistId, trackId)` через UI/Controller.
2. UI/Controller передає запит до PlaylistService через `addTrack(playlistId, trackId, userId)`.
3. PlaylistService звертається до DB через `findPlaylist(playlistId)`.
4. DB повертає `playlist`.
5. PlaylistService звертається до DB через `findTrack(trackId)`.
6. DB повертає `track`.
7. Перевіряються існування плейлиста, існування треку та право користувача змінювати плейлист.
8. Якщо умови виконані, створюється запис через `createPlaylistTrack(playlistId, trackId, addedAt)`.
9. Користувач отримує результат операції.

**SC-01 — успішне додавання:**

Передумова: зареєстрований користувач має власний плейлист, а трек існує в каталозі.

Умова успішної операції:

`playlist exists AND track exists AND playlist.userId = userId`

Результат:
- Створюється новий запис Playlist_Track.
- Новий трек додається в кінець плейлиста.
- Користувач отримує повідомлення про успішне додавання.

**SC-02 — повторне додавання:**

Передумова: власний плейлист уже містить цей трек.

Умова:

`playlist exists AND track exists AND playlist.userId = userId`

Результат:
- Створюється окремий новий запис Playlist_Track.
- Попередній запис залишається без змін.
- Повторне додавання дозволене.

**SC-03 — додавання до чужого плейлиста:**

Передумова: зареєстрований користувач намагається додати трек до плейлиста іншого користувача.

Умова відмови:

`playlist exists AND track exists AND playlist.userId != userId`

Результат:
- Повертається помилка `Access denied`.
- Запис у Playlist_Track не створюється.
- Чужий плейлист залишається без змін.

**Особливості ER-моделі:**

- `Playlist` має поле `user_id`, яке визначає власника.
- `Playlist_Track` є окремою асоціативною сутністю з власним первинним ключем.
- `Playlist_Track` містить `added_at`.
- Повторні записи одного треку в одному плейлисті дозволені.

**Критерії прийняття:**

1. Для кожного сценарію створено окрему Sequence-діаграму.
2. Учасники відповідають специфікації та ER-моделі.
3. Повідомлення відповідають послідовності дій сценарію.
4. Return-повідомлення позначаються пунктирними стрілками.
5. Використовуються activation bars.
6. Кожна діаграма містить щонайменше один комбінований фрагмент (`opt`, `alt`, `loop` або `par`).
7. Активації UI/Controller і PlaylistService охоплюють відповідні умовні фрагменти.
8. Діаграми не повинні вводити нові бізнес-правила.

**Припущення та поза обсягом:**

- Користувач уже авторизований.
- `userId` отримується з контексту авторизації.
- Перевірка існування та власника виконується в PlaylistService.
- Створення плейлистів, видалення треків і ручне змінення порядку треків не входять до вибраного Use Case.

Завдання:

1. Створи три окремі PlantUML Sequence-діаграми: SC-01, SC-02, SC-03.
2. Кожну діаграму подай в окремому блоці `plantuml`.
3. Використовуй тільки визначених учасників, повідомлення, параметри та умови.
4. Пунктирні стрілки використовуй для повернення результатів.
5. Додай activation bars та комбіновані фрагменти.
6. Після діаграм зроби таблицю самоперевірки за критеріями 1–8.
7. Якщо виявиш неоднозначності, переліч їх окремо. Не змінюй специфікацію самостійно.

## Відповідь GPT (оригінальні діаграми)

### SC-01 — Успішне додавання треку до власного плейлиста

```plantuml
@startuml
title SC-01 — Успішне додавання треку до власного плейлиста

actor "Registered User" as User
participant "UI/Controller" as UI
participant "PlaylistService" as PS
database DB

activate User
User -> UI: addTrackToPlaylist(playlistId, trackId)
activate UI

UI -> PS: addTrack(playlistId, trackId, userId)
activate PS

PS -> DB: findPlaylist(playlistId)
activate DB
DB --> PS: playlist
deactivate DB

PS -> DB: findTrack(trackId)
activate DB
DB --> PS: track
deactivate DB

opt playlist exists AND track exists AND playlist.userId = userId
    PS -> DB: createPlaylistTrack(playlistId, trackId, addedAt)
    activate DB
    DB --> PS: playlistTrack
    deactivate DB

    PS --> UI: AddTrackResult(success)
    UI --> User: showAddTrackSuccess()
end

deactivate PS
deactivate UI
deactivate User
@enduml
```

### SC-02 — Повторне додавання того самого треку

```plantuml
@startuml
title SC-02 — Повторне додавання того самого треку

actor "Registered User" as User
participant "UI/Controller" as UI
participant "PlaylistService" as PS
database DB

activate User
User -> UI: addTrackToPlaylist(playlistId, trackId)
activate UI

UI -> PS: addTrack(playlistId, trackId, userId)
activate PS

PS -> DB: findPlaylist(playlistId)
activate DB
DB --> PS: playlist
deactivate DB

PS -> DB: findTrack(trackId)
activate DB
DB --> PS: track
deactivate DB

opt playlist exists AND track exists AND playlist.userId = userId
    Note over PS,DB: Трек уже є у плейлисті

    PS -> DB: createPlaylistTrack(playlistId, trackId, addedAt)
    activate DB
    DB --> PS: newPlaylistTrack
    deactivate DB

    PS --> UI: AddTrackResult(success)
    UI --> User: showAddTrackSuccess()
end

deactivate PS
deactivate UI
deactivate User
@enduml
```

### SC-03 — Відмова при додаванні треку до чужого плейлиста

```plantuml
@startuml
title SC-03 — Відмова при додаванні треку до чужого плейлиста

actor "Registered User" as User
participant "UI/Controller" as UI
participant "PlaylistService" as PS
database DB

activate User
User -> UI: addTrackToPlaylist(playlistId, trackId)
activate UI

UI -> PS: addTrack(playlistId, trackId, userId)
activate PS

PS -> DB: findPlaylist(playlistId)
activate DB
DB --> PS: playlist
deactivate DB

PS -> DB: findTrack(trackId)
activate DB
DB --> PS: track
deactivate DB

opt playlist exists AND track exists AND playlist.userId != userId
    PS --> UI: AddTrackResult(error: "Access denied")
    UI --> User: showAddTrackError("Access denied")
end

deactivate PS
deactivate UI
deactivate User
@enduml
```

## Таблиця самоперевірки

| Критерій | Виконано | Що перевірено |
|---|---|---|
| 1. Окрема діаграма для кожного сценарію | Так | SC-01, SC-02 та SC-03 мають окремі діаграми. |
| 2. Відповідність учасників ER | Так | User, Playlist, Playlist_Track та Track відображені через визначених учасників. |
| 3. Відповідність послідовності сценаріям | Так | Відображено запит користувача, перевірки та результат операції. |
| 4. Return-повідомлення | Так | Повернення з DB та PlaylistService позначені пунктирними стрілками. |
| 5. Activation bars | Так | Активації учасників відкриваються та закриваються. |
| 6. Комбіновані фрагменти | Так | У кожній діаграмі використано `opt`. |
| 7. Охоплення умовних фрагментів активаціями | Так | Активації User, UI та PlaylistService охоплюють відповідні фрагменти. |
| 8. Відсутність нових бізнес-правил | Так | Використано визначені правила власності та повторного додавання. |

## Виявлені неоднозначності

1. У SC-01 потрібно чітко зафіксувати, що доданий трек потрапляє в кінець плейлиста.
2. У SC-02 важливо явно зазначити, що повторне додавання створює новий запис, а попередній залишається без змін.
3. У SC-03 потрібно перевірити, що відмова не створює запис у Playlist_Track.
4. У всіх діаграмах потрібно перевірити, чи достатньо явно показана перевірка власника плейлиста.

## Мій фідбек та результати перевірки

Під час подальшого аналізу діаграм було уточнено такі моменти:

1. SC-01: потрібно явно показати, що новий трек додається в кінець плейлиста. Для цього додано примітку біля створення запису Playlist_Track.
2. SC-02: потрібно явно зафіксувати, що попередній запис не змінюється. Додано примітку про збереження попереднього запису.
3. SC-03: потрібно явно зафіксувати, що при відмові запис у Playlist_Track не створюється. Додано відповідну примітку.
4. Умови `opt` залишено окремими для кожного сценарію, оскільки кожна діаграма описує один конкретний результат.

## Підсумок

За результатами генерації отримано три окремі PlantUML-діаграми для UC-07. Після перевірки до них додано примітки, які уточнюють бізнес-правила повторного додавання, порядок додавання треку та відмову при спробі змінити чужий плейлист.
