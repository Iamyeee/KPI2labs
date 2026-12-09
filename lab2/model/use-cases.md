```mermaid
flowchart LR
    Resident["Резидент"]
    Admin["Адміністратор коворкінгу"]

    subgraph System["Сервіс бронювання коворкінгу"]
        UC1["Переглянути доступні простори"]
        UC2["Забронювати простір"]
        UC4["Обрати додаткові опції"]
        UC5["Скасувати бронювання"]
        UC6["Перевірити вільні слоти простору"]
    end

    Admin -. "узагальнення актора" .-> Resident
    Resident --> UC1
    Resident --> UC2
    Resident --> UC5
    Admin --> UC2

    UC2 -. "<<include>>" .-> UC6
    UC4 -. "<<extend>>" .-> UC2
```
