# Component Diagram - Архітектура онлайн-магазину друкованих книг

## Опис

Діаграма представляє монолітну архітектуру онлайн-магазину друкованих книг. Вона відображає основні компоненти системи, їхні інтерфейси, залежності, зовнішніх акторів та межу системи. Архітектура охоплює всі п'ять сценаріїв використання UC-01–UC-05 та враховує результати попередніх завдань №1–4.

## Діаграма

```mermaid
flowchart TD
    Customer(["Customer"])
    Staff(["Staff"])

    subgraph System["Онлайн-магазин друкованих книг"]

        subgraph UI["User Interface"]
            CatalogUI["«component»<br/>CatalogUI"]
            OrderUI["«component»<br/>OrderUI"]
            StaffUI["«component»<br/>StaffUI"]
        end

        subgraph Backend["Monolithic Backend"]
            API["«component»<br/>BackendAPI"]
            Catalog["«component»<br/>CatalogService"]
            Order["«component»<br/>OrderService"]
            Stock["«component»<br/>StockService"]
            Data["«component»<br/>DataAccess"]
        end

        DB[("«database»<br/>Database")]

    end

    Customer --> CatalogUI
    Customer --> OrderUI
    Staff --> StaffUI

    CatalogUI -.->|ICatalogAPI| API
    OrderUI -.->|IOrderAPI| API
    StaffUI -.->|IStaffAPI| API

    API -.->|ICatalogService| Catalog
    API -.->|IOrderService| Order

    Order -.->|IStockCheck| Stock

    Catalog -.->|IDataAccess| Data
    Order -.->|IDataAccess| Data
    Stock -.->|IDataAccess| Data

    Data -.->|IDatabase| DB

    classDef actor fill:#fff7ed,stroke:#fb923c,color:#333333;
    classDef ui fill:#e8f1ff,stroke:#4777a8,color:#16324e;
    classDef api fill:#eaf7f7,stroke:#4f8f90,color:#173d40;
    classDef service fill:#f1f0fb,stroke:#8175b4,color:#312852;
    classDef database fill:#f1f4f7,stroke:#687b8d,color:#263746;

    class Customer,Staff actor;
    class CatalogUI,OrderUI,StaffUI ui;
    class API,Data api;
    class Catalog,Order,Stock service;
    class DB database;

    style System fill:#fafafa,stroke:#64748b,stroke-width:2px,color:#333333;
    style UI fill:#f0f7ff,stroke:#4777a8,color:#16324e;
    style Backend fill:#f8f5ff,stroke:#8175b4,color:#312852;
```

[Вихідний код Mermaid](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/diagrams/component-diagram.mmd) · [Mermaid Live](https://mermaid.live/) · [Компоненти та інтерфейси](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/interfaces.md)

## Компоненти та позначення

- Customer - покупець, який переглядає каталог та оформлює замовлення.
- Staff - працівник магазину, який переглядає та опрацьовує замовлення.
- CatalogUI - інтерфейс перегляду каталогу та пошуку книг.
- OrderUI - інтерфейс оформлення замовлення.
- StaffUI - інтерфейс працівника магазину.
- BackendAPI - приймання та маршрутизація запитів.
- CatalogService - обробка запитів каталогу.
- OrderService - валідація, створення та опрацювання замовлень.
- StockService - перевірка складських залишків.
- DataAccess - забезпечення доступу сервісів до бази даних.
- Database - зберігання даних та виконання транзакційних операцій.

## Покриття сценаріїв

| Сценарій | Основні компоненти | Результат |
|---|---|---|
| UC-01 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | Перегляд каталогу книг |
| UC-02 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | Пошук книг |
| UC-03 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | Перегляд інформації про книги та видання |
| UC-04 | OrderUI, BackendAPI, OrderService, StockService, DataAccess, Database | Оформлення замовлення та обробка помилкових сценаріїв |
| UC-05 | StaffUI, BackendAPI, OrderService, DataAccess, Database | Перегляд та опрацювання замовлень |

BackendAPI та DataAccess деталізують взаємодію між компонентами попередніх завдань без зміни їхніх бізнес-правил. Усі серверні компоненти працюють у межах одного монолітного застосунку та використовують єдину базу даних. 
