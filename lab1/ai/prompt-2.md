
# Промпт 2 — уточнення ключів та зв'язку Playlist–Track (spec v2)

## Промпт

Перша версія ER-діаграми має кілька недоліків. Перегенеруй модель, врахувавши такі уточнення:

1. Усі поля `id` повинні бути позначені як `PK`.
2. Зв'язки 1:N повинні бути правильно відображені. Для реалізації моделі зовнішні ключі мають розташовуватися на стороні «багато» та позначатися як `FK`.
3. Зв'язок Playlist–Track повинен враховувати порядок додавання треків. Користувач не може вручну змінювати порядок треків у плейлисті. Необхідно зберігати інформацію про момент додавання Track до Playlist.
4. Зв'язок Release–Track повинен залишатися асоціативною сутністю `ReleaseTrack`, оскільки має атрибут `track_number`.
5. Зв'язки Artist–Track та Artist–Release повинні залишатися окремими N:M зв'язками, оскільки виконавці релізу можуть відрізнятися від виконавців окремих треків.
6. Авторство Playlist та збереження публічних Playlist іншими користувачами повинні бути окремими зв'язками.
7. Необхідно зберегти всі функціональні та бізнес-вимоги зі Spec v1.

## Критерії прийняття

1. Формат моделі — Mermaid `erDiagram`.
2. Усі основні сутності повинні бути представлені в ER-діаграмі.
3. Усі поля `id` повинні мати позначку `PK`.
4. Зовнішні ключі у зв'язках 1:N повинні бути позначені `FK` та розташовані на стороні «багато».
5. Зв'язки N:M відображаються без сполучних сутностей, якщо зв'язок не має власних атрибутів.
6. `ReleaseTrack` повинен містити `track_number`.
7. `track_number` повинен бути унікальним у межах одного Release.
8. Один Track може входити до декількох Release.
9. Один Release може містити декількох Artist.
10. Один Track може мати декількох Artist.
11. Авторство Playlist та збереження чужих публічних Playlist повинні бути окремими зв'язками.
12. Зв'язок Playlist–Track повинен зберігати момент додавання Track до Playlist.
13. Один User може створити максимум 5 власних Playlist.
14. Playlist підтримує значення `public` та `private`.
15. Приватний Playlist доступний лише автору.
16. Не передбачати завантаження музики звичайними користувачами.
17. Premium-користувач може завантажувати окремі Track для офлайн-прослуховування.
18. Модель повинна відображати ListeningHistory та підписки User на Artist.
19. Модель повинна зберігати всі вимоги Spec v1 щодо пошуку та відтворення музики.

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

    LISTENING_HISTORY {
        UUID id PK
        UUID user_id FK
        UUID track_id FK
    }

    SUBSCRIPTION {
        UUID id PK
        UUID user_id FK
        string type
    }

    USER ||--o{ PLAYLIST : creates
    USER }o--o{ PLAYLIST : saves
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

Після повторної генерації частину проблем першої версії виправлено:

1. **PK та FK:** усі `id` позначені як первинні ключі, а зовнішні ключі додані до сутностей на стороні «багато».
2. **Playlist–Track:** створено асоціативну сутність `PLAYLIST_TRACK`, яка зберігає `added_at`. Це дозволяє визначати порядок треків за моментом додавання без ручного переміщення.
3. **Release–Track:** зв'язок реалізований через `RELEASE_TRACK`, де зберігається `track_number`.
4. **Artist–Track та Artist–Release:** зв'язки залишаються окремими, що враховує можливість різного складу виконавців на рівні релізу та окремого треку.

Залишилися питання для наступної ітерації:

1. **Збереження Playlist:** зв'язок `USER–PLAYLIST` залишається N:M, але необхідно чітко зафіксувати, що зберігати можна лише публічні Playlist і не можна зберігати власний Playlist як чужий.
2. **ListeningHistory:** поки що не визначено, чи потрібно зберігати час прослуховування та інші характеристики запису.
3. **Subscription:** потрібно уточнити, чи достатньо зберігати поточний тип підписки, чи потрібні додаткові атрибути.
4. **Обмеження кількості Playlist:** максимум 5 Playlist на одного User не виражається самою кардинальністю ER-діаграми та потребує окремої перевірки бізнес-правил.
