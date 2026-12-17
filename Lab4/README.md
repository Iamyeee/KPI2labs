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
:Ініціювати додавання Track до Playlist\nUC-07;

|UI/Controller|
:Передати запит addTrack(playlistId, trackId, userId)\nSC-01, SC-02, SC-03;

|PlaylistService|
:Отримати дані Playlist\nSC-01, SC-02, SC-03;

|DB|
:Знайти Playlist за playlistId\nSC-01, SC-02, SC-03;
:Повернути дані Playlist;

|PlaylistService|
:Отримати дані Track;

|DB|
:Знайти Track за trackId;
:Повернути дані Track;

|PlaylistService|
:Перевірити власника Playlist\nFR-02;

if (Playlist.userId == userId?) then (так)

  :Створити новий запис Playlist_Track\nSC-01, SC-02, FR-01;
  note right
    Повторне додавання того самого Track
    дозволене та створює окремий запис.
  end note

  :Повернути AddTrackResult(success);

  |UI/Controller|
  :Отримати успішний результат;

  fork
    |UI/Controller|
    :Надіслати повідомлення користувачу\nshowAddTrackSuccess()\nSC-01, SC-02;
    |Registered User|
    :Отримати повідомлення про успішне додавання;
  fork again
    |UI/Controller|
    :Оновити відображення Playlist\nrefreshPlaylistView();
  end fork

else (ні)

  :Відхилити операцію\nFR-02, SC-03;
  :Повернути AddTrackResult(error: Access denied);

  |UI/Controller|
  :Отримати помилку;
  :Повідомити користувача про відмову\nshowAddTrackError()\nSC-03;

  |Registered User|
  :Отримати повідомлення про відмову;

endif

stop
@enduml
```

</details>
