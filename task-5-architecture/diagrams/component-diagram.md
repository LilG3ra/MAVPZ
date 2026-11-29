# Component Diagram - Архітектура онлайн-магазину друкованих книг

## Опис

Діаграма представляє монолітну архітектуру онлайн-магазину друкованих книг. Вона відображає дев'ять основних компонентів системи, вісім provided та required інтерфейсів, десять міжкомпонентних залежностей, зовнішніх акторів та межу системи. Архітектура охоплює всі п'ять сценаріїв використання UC-01–UC-05 та враховує результати попередніх завдань №1–4.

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

        ICatalog(("ICatalogAPI"))
        IOrder(("IOrderAPI"))
        IStaff(("IStaffAPI"))
        ICatalogSvc(("ICatalogService"))
        IOrderSvc(("IOrderService"))
        IStock(("IStockCheck"))
        IData(("IDataAccess"))
        IDB(("IDatabase"))

    end

    Customer --> CatalogUI
    Customer --> OrderUI
    Staff --> StaffUI

    CatalogUI -.->|required| ICatalog
    OrderUI -.->|required<br/>HTTPS / TLS 1.2+| IOrder
    StaffUI -.->|required| IStaff

    ICatalog ---|provided| API
    IOrder ---|provided| API
    IStaff ---|provided| API

    API -.->|required| ICatalogSvc
    API -.->|required| IOrderSvc

    ICatalogSvc ---|provided| Catalog
    IOrderSvc ---|provided| Order

    Order -.->|required| IStock
    IStock ---|provided| Stock

    Catalog -.->|required| IData
    Order -.->|required| IData
    Stock -.->|required| IData

    IData ---|provided| Data

    Data -.->|required| IDB
    IDB ---|provided| DB

    subgraph External["External Integrations - Out of Scope"]
        Payment["Payment"]
        Notification["SMS / Email"]
        Identity["OAuth / Identity"]
        Delivery["Delivery API"]
    end

    classDef actor fill:#fff7ed,stroke:#fb923c,color:#333333;
    classDef ui fill:#e8f1ff,stroke:#4777a8,color:#16324e;
    classDef api fill:#eaf7f7,stroke:#4f8f90,color:#173d40;
    classDef service fill:#f1f0fb,stroke:#8175b4,color:#312852;
    classDef database fill:#f1f4f7,stroke:#687b8d,color:#263746;
    classDef interface fill:#ffffff,stroke:#64748b,stroke-width:2px,color:#263746;
    classDef external fill:#f5f5f5,stroke:#94a3b8,stroke-dasharray:5 5,color:#64748b;

    class Customer,Staff actor;
    class CatalogUI,OrderUI,StaffUI ui;
    class API,Data api;
    class Catalog,Order,Stock service;
    class DB database;
    class ICatalog,IOrder,IStaff,ICatalogSvc,IOrderSvc,IStock,IData,IDB interface;
    class Payment,Notification,Identity,Delivery external;

    style System fill:#fafafa,stroke:#64748b,stroke-width:2px,color:#333333;
    style UI fill:#f0f7ff,stroke:#4777a8,color:#16324e;
    style Backend fill:#f8f5ff,stroke:#8175b4,color:#312852;
    style External fill:#fafafa,stroke:#94a3b8,stroke-dasharray:5 5,color:#64748b;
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

## Інтерфейси компонентів

| Інтерфейс | Provided | Required |
|---|---|---|
| ICatalogAPI | BackendAPI | CatalogUI |
| IOrderAPI | BackendAPI | OrderUI |
| IStaffAPI | BackendAPI | StaffUI |
| ICatalogService | CatalogService | BackendAPI |
| IOrderService | OrderService | BackendAPI |
| IStockCheck | StockService | OrderService |
| IDataAccess | DataAccess | CatalogService, OrderService, StockService |
| IDatabase | Database | DataAccess |

Детальний опис операцій та залежностей наведено у файлі [interfaces.md](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/interfaces.md).

## Покриття сценаріїв

| Сценарій | Основні компоненти | Результат |
|---|---|---|
| UC-01 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | Перегляд каталогу книг |
| UC-02 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | Пошук книг |
| UC-03 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | Перегляд інформації про книги та видання |
| UC-04 | OrderUI, BackendAPI, OrderService, StockService, DataAccess, Database | Оформлення замовлення та обробка помилкових сценаріїв |
| UC-05 | StaffUI, BackendAPI, OrderService, DataAccess, Database | Перегляд та опрацювання замовлень |

## Врахування нефункціональних вимог

| Вимога | Врахування в архітектурі |
|---|---|
| NFR-01 | CatalogService відповідає за отримання каталогу |
| NFR-02 | CatalogService відповідає за пошук книг |
| NFR-03 | OrderService координує оформлення замовлення |
| NFR-04 | Доступність монолітного застосунку та бази даних |
| NFR-05 | Передавання контактних даних через HTTPS із TLS 1.2 або вище |
| NFR-06 | Адаптивність CatalogUI та OrderUI |
| NFR-07 | Українська мова інтерфейсів CatalogUI, OrderUI та StaffUI |

## Зовнішні інтеграції

| Інтеграція | Статус | Причина |
|---|---|---|
| Payment | Out of Scope | Онлайн-оплата не передбачена |
| SMS / Email | Out of Scope | Зовнішні сповіщення не передбачені |
| OAuth / Identity | Out of Scope | Повноцінна авторизація не передбачена |
| Delivery API | Out of Scope | Інформація про доставку зберігається в ORDER |

Зовнішні інтеграції представлені окремим блоком за межами системи та не мають активних залежностей із її компонентами.

## Джерела та межі

- [ER-модель Завдання №1](https://github.com/LilG3ra/MAVPZ/blob/main/task-1-domain-er/diagrams/er-model.md)
- [Use Cases Завдання №2](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/diagrams/UC.md)
- [Функціональні вимоги FR-01–FR-18](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/requirements/functional.md)
- [Gherkin UC04-S01–UC04-S04](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/scenarios/UC-04-order-scenario.md)
- [Sequence Diagram Завдання №3](https://github.com/LilG3ra/MAVPZ/tree/main/task-3-sequence-diagram/diagrams)
- [Activity Diagram Завдання №4](https://github.com/LilG3ra/MAVPZ/blob/main/task-4-process-behavior/diagrams/UC-04-activity.md)
- [Специфікація Завдання №5](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/spec.md)
- [Компоненти та інтерфейси](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/interfaces.md)

BackendAPI та DataAccess деталізують взаємодію між компонентами попередніх завдань без зміни бізнес-правил. Створення ORDER та ORDER_ITEM, фіксація ціни й оновлення залишків виконуються в межах однієї транзакції. За помилки активної транзакції виконується rollback(). Усі серверні компоненти працюють у межах одного монолітного застосунку та використовують єдину базу даних. 

## Висновок

Компонентна діаграма відображає дев'ять компонентів, вісім програмних інтерфейсів, десять міжкомпонентних залежностей та двох зовнішніх акторів. Архітектура враховує функціональні та нефункціональні вимоги, бізнес-правила й обмеження попередніх завдань.
