# Spec — Завдання 5: Архітектура (Component Diagram)

## 1. Намір

Показати компонентну архітектуру музичного стримінгового сервісу: компоненти, їхню відповідальність, інтерфейси, залежності, межу системи та зовнішні системи.

Модель узгоджена з ER-моделлю (Lab1), вимогами та Use Cases (Lab2), Sequence Diagrams для UC-07 (Lab3) і Activity Diagram додавання треку до плейлиста (Lab4).

Інструмент: PlantUML `component` із provided/required-інтерфейсами.

## 2. Стиль

Модульний моноліт із логічними шарами: UI → API → сервіси → Data Access → БД.

Компоненти розділені за відповідальністю, але не передбачаються як окремо розгорнуті мікросервіси. У вимогах немає потреби в незалежному масштабуванні чи окремому деплої.

## 3. Компоненти

| Компонент | Що робить | Звідки |
|---|---|---|
| Web / Mobile UI | Інтерфейс для перегляду каталогу, пошуку, прослуховування музики та керування обліковим записом | UC-01–UC-15 |
| API Controller | Приймає запити від інтерфейсу та передає їх відповідним сервісам | Архітектурний шар API |
| Auth Service | Реєстрація, вхід, вихід та автентифікація користувачів | UC-04, UC-12; User |
| User Service | Керування профілем та видалення облікового запису | UC-05, UC-12; User |
| Catalog Service | Отримання інформації про треки, виконавців та релізи | UC-01; Track, Artist, Release, ReleaseTrack |
| Search Service | Пошук треків, релізів та виконавців | UC-02; Track, Artist, Release |
| Playback Service | Відтворення музики та перевірка доступних можливостей відповідно до типу підписки | UC-03; Track, Subscription |
| Playlist Service | Створення та керування плейлистами, перевірка власника та додавання треків | UC-06, UC-07, UC-15; Playlist, PlaylistTrack |
| Library Service | Керування улюбленими треками, підписками на виконавців та збереженими публічними плейлистами | UC-08, UC-09, UC-11; FavoriteTrack, SavedPlaylist |
| Listening History Service | Збереження та отримання історії прослуховувань | UC-10; ListeningHistory |
| Subscription Service | Керування Premium-підписками та взаємодія із зовнішнім платіжним сервісом | UC-13; Subscription |
| Download Service | Завантаження треків для офлайн-прослуховування та збереження на пристрої | UC-14; Track |
| Data Access Layer | Єдиний доступ сервісів до бази даних | ER-модель; Database |
| Database | Зберігання основних сутностей системи | ER-модель Lab1 |

## 4. Зовнішні системи (поза межею)

- **Payment Service** — обробка оплати Premium-підписки за запитом Subscription Service.
- **Object Storage / CDN** — зберігання аудіофайлів та обкладинок, надання медіаданих Playback Service, Catalog Service і Download Service.
- **Device Local Storage** — локальне збереження завантажених треків через Download Service.

## 5. Інтерфейси (provided → хто потребує)

- **IUserInterface**: Web / Mobile UI → Користувач.
- **IAPI**: API Controller → Web / Mobile UI.
- **IAuthentication**: Auth Service → API Controller.
- **IUserManagement**: User Service → API Controller.
- **ICatalog**: Catalog Service → API Controller.
- **ISearch**: Search Service → API Controller.
- **IPlayback**: Playback Service → API Controller.
- **IPlaylist** (`addTrack`, `findPlaylist`, `findTrack`, `createPlaylistTrack`): Playlist Service → API Controller.
- **ILibrary**: Library Service → API Controller.
- **IHistory**: Listening History Service → API Controller.
- **ISubscription**: Subscription Service → API Controller, Playback Service.
- **IDownload**: Download Service → API Controller.
- **IDataAccess**: Data Access Layer → Auth Service, User Service, Catalog Service, Search Service, Playback Service, Playlist Service, Library Service, Listening History Service, Subscription Service, Download Service.
- **IDatabase**: Database → Data Access Layer.
- **IPayment**: Payment Service → Subscription Service.
- **IMediaStorage**: Object Storage / CDN → Playback Service, Catalog Service, Download Service.
- **ILocalStorage**: Device Local Storage → Download Service.

### Операції Playlist API

Для реалізації UC-07 Playlist Service використовує такі операції:

- `addTrack(playlistId, trackId, userId)`
- `findPlaylist(playlistId)`
- `findTrack(trackId)`
- `createPlaylistTrack(playlistId, trackId, addedAt)`

Інші внутрішні операції компонентів не деталізуються, оскільки вони не є предметом основного сценарію цієї лабораторної роботи.

## 6. Рішення

1. Система реалізується як модульний моноліт із логічним поділом на шари. Окреме розгортання компонентів як мікросервісів не передбачається.

2. Auth Service відповідає за реєстрацію, вхід, вихід та автентифікацію. User Service відповідає за профіль користувача та видалення облікового запису.

3. Playlist Service керує власними плейлистами користувачів, перевіряє власника та додає треки. Library Service окремо керує улюбленими треками, підписками на виконавців і збереженими публічними плейлистами.

4. Playback Service отримує інформацію про тип підписки через Subscription Service, щоб визначати доступні можливості прослуховування.

5. Доступ до бази даних усіх сервісів здійснюється через Data Access Layer. Прямі залежності сервісів від Database не допускаються.

6. Оплата Premium-підписки виконується зовнішнім Payment Service. Subscription Service керує станом та періодом підписки, а Payment Service обробляє платіж.

7. Аудіофайли та обкладинки зберігаються поза основною базою даних у Object Storage / CDN. Playback Service, Catalog Service та Download Service використовують Media Storage API.

8. Download Service отримує аудіофайли з Object Storage / CDN та зберігає їх на пристрої через Device Local Storage.

9. Для UC-07 збережено операції з Sequence Diagram Lab3: `addTrack`, `findPlaylist`, `findTrack`, `createPlaylistTrack`. Перевірка власника плейлиста виконується в Playlist Service. Повторне додавання того самого треку дозволене.

10. Діаграма описує логічну архітектуру системи, а не фізичну інфраструктуру. Внутрішня реалізація сервісів та детальні контракти всіх операцій не розглядаються.

## 7. Поза обсягом

- Конкретні технології реалізації компонентів.
- Фізичне розгортання та інфраструктура системи.
- Внутрішня реалізація алгоритмів пошуку та рекомендацій.
- Внутрішня реалізація платіжної системи.
- Внутрішня реалізація Object Storage / CDN.
- Детальна реалізація користувацького інтерфейсу.
- Внутрішні класи та методи компонентів, крім операцій, необхідних для UC-07.
- Кешування, черги повідомлень та механізми транзакцій.

## 8. Критерії прийняття

1. Кожен компонент має визначену відповідальність та посилання на відповідні FR, UC, Sequence або сутності ER (§3).
2. Кожен required-інтерфейс має відповідного provider.
3. Операції `addTrack`, `findPlaylist`, `findTrack` та `createPlaylistTrack` відповідають Sequence Diagram Lab3.
4. Межа системи Music Streaming Service показана на діаграмі, зовнішні системи розташовані поза нею.
5. Компоненти взаємодіють через визначені інтерфейси.
6. Сервіси отримують доступ до бази даних лише через Data Access Layer.
7. Основні сутності ER-моделі Lab1 мають відповідні компоненти-власники або доступні через Data Access Layer.
8. Діаграма читабельна: provided-інтерфейси показані як lollipop, required-інтерфейси — як socket; підписи інтерфейсів не накладаються один на одного.
9. SVG отримано рендерингом PlantUML із `component.puml`; на ньому видно межу системи, компоненти, provided та required-інтерфейси.
10. Діаграма узгоджується з Use Cases Lab2, Sequence Diagrams Lab3 та Activity Diagram Lab4.
