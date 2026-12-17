# Lab 5 — Архітектура: Component Diagram

Музичний стримінговий сервіс. UML Component Diagram у PlantUML: компоненти, provided/required-інтерфейси, залежності, межа системи та зовнішні системи.

## Структура

| Файл | Призначення |
|---|---|
| `spec.md` | Специфікація: компоненти, інтерфейси, архітектурні рішення, критерії прийняття |
| `model/component.puml` | Джерело діаграми (PlantUML) |
| `model/component.svg` | Рендер діаграми |
| `adr/ADR-0001.md` | Обґрунтування вибору архітектурного стилю |
| `ai/` | Промпти й відповіді AI |
| `DEFENSE.md` | Захист: розбіжності, ключові рішення та перевірка |

## Як відрендерити

SVG створюється з `model/component.puml` рушієм PlantUML через Kroki:

```powershell
curl.exe -X POST -H "Content-Type: text/plain" --data-binary "@lab5/model/component.puml" https://kroki.io/plantuml/svg -o lab5/model/component.svg
```

Локально:

```powershell
java -jar plantuml.jar -tsvg lab5/model/component.puml
```

Для локального рендерингу потрібні Java 11+ і Graphviz.

## Зв'язок з попередніми роботами

- Lab 1: ER-модель — USER, ARTIST, TRACK, RELEASE, PLAYLIST, PLAYLIST_TRACK, FAVORITE_TRACK, SAVED_PLAYLIST, LISTENING_HISTORY, SUBSCRIPTION та інші зв'язки.
- Lab 2: UC-01–UC-15, функціональні вимоги FR-01–FR-03 і сценарії SC-01–SC-03.
- Lab 3: Sequence-діаграми SC-01–SC-03 — взаємодія Registered User, UI/Controller, PlaylistService та DB.
- Lab 4: Activity Diagram — процес додавання треку до плейлиста (UC-07), перевірка власника та паралельне виконання дій після успішного додавання.
- Lab 5: компонентна архітектура музичного стримінгового сервісу з розподілом відповідальності між компонентами та визначенням їхніх інтерфейсів.
