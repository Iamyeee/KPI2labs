# Lab 4 — додавання треку до плейлиста (Activity Diagram)

## Діаграма процесу

![Activity Diagram — Додавання треку до плейлиста](activity.svg)

## Вихідний код PlantUML

<details>
<summary>Переглянути код діаграми</summary>

```plantuml
@startuml
title Додавання треку до плейлиста

|Registered User|
start
:Ініціювати додавання Track до Playlist
UC-07;

|UI/Controller|
:Передати запит addTrack(playlistId, trackId, userId)
SC-01, SC-02, SC-03;

|PlaylistService|
:Запросити дані Playlist у DB
SC-01, SC-02, SC-03;

|DB|
:Знайти Playlist за playlistId
SC-01, SC-02, SC-03;
:Повернути дані Playlist;

|PlaylistService|
:Запросити дані Track у DB
SC-01, SC-02, SC-03;

|DB|
:Знайти Track за trackId
SC-01, SC-02, SC-03;
:Повернути дані Track;

|PlaylistService|
:Перевірити власника Playlist
Playlist.user_id == userId
FR-02;

if (Playlist.user_id == userId?) then (так)

  :Створити новий запис Playlist_Track
FR-01, SC-01, SC-02;

  note right
    Повторне додавання того самого Track
    дозволене.
    Кожен запис має власний added_at.
  end note

  |DB|
  :Зберегти новий запис Playlist_Track
FR-01, SC-01, SC-02;
  :Повернути результат збереження;

  |PlaylistService|
  :Отримати результат збереження;
  :Повернути AddTrackResult(success)
SC-01, SC-02;

  |UI/Controller|
  :Отримати успішний результат;

  fork
    |UI/Controller|
    :Надіслати повідомлення користувачу
showAddTrackSuccess()
SC-01, SC-02;

    |Registered User|
    :Отримати повідомлення про успішне додавання;

  fork again
    |UI/Controller|
    :Оновити відображення Playlist
refreshPlaylistView();

  end fork

else (ні)

  :Відхилити операцію без зміни даних
FR-02, SC-03;
  :Повернути AddTrackResult(error: Access denied)
SC-03;

  |UI/Controller|
  :Отримати помилку;
  :Надіслати повідомлення про відмову
showAddTrackError()
SC-03;

  |Registered User|
  :Отримати повідомлення про відмову;

endif

stop
@enduml
```

</details>
