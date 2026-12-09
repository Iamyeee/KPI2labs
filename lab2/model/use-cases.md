flowchart LR
    Resident(["Резидент"])
    Admin(["Адміністратор коворкінгу"])

    Admin -. "узагальнення актора" .-> Resident

    subgraph System["Сервіс бронювання коворкінгу"]
        UC1(["Переглянути доступні простори"])
        UC2(["Забронювати простір"])
        UC4(["Обрати додаткові опції"])
        UC5(["Скасувати бронювання"])
        UC6(["Перевірити вільні слоти простору"])
    end

    Resident --> UC1
    Resident --> UC2
    Resident --> UC5
    Admin --> UC2

    UC2 -. "&lt;&lt;include&gt;&gt;" .-> UC6
    UC4 -. "&lt;&lt;extend&gt;&gt;" .-> UC2
