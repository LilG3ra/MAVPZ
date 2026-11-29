# Завдання №5 - Архітектура (Component Diagram)

**Дисципліна:** Компоненти програмної інженерії.  
**Тема проєкту:** Інформаційна система онлайн-магазину друкованих книг.

## Опис проєкту

Проєкт продовжує Завдання №1 (ER-модель), Завдання №2 (вимоги, Use Cases і Gherkin), Завдання №3 (Sequence Diagram) та Завдання №4 (Activity Diagram) і присвячений моделюванню архітектури онлайн-магазину друкованих книг. Покупець може переглядати каталог, шукати книги, отримувати інформацію про видання та оформлювати замовлення без обов'язкової реєстрації. Працівник магазину може переглядати та опрацьовувати замовлення.

## Мета завдання

Побудувати Component Diagram, визначити основні компоненти системи, їхні provided та required інтерфейси, залежності, межу системи та зовнішніх акторів. Перевірити відповідність архітектури функціональним і нефункціональним вимогам, бізнес-правилам та результатам попередніх завдань.

## Обрана архітектура

Для реалізації обрано монолітну архітектуру, оскільки вона має відносно просту структуру та відповідає масштабу проєкту. Усі серверні компоненти працюють у межах одного застосунку та використовують єдину базу даних. Для побудови діаграми використано Mermaid Flowchart.

[Component Diagram](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/diagrams/component-diagram.md)

Вихідний файл Mermaid: [component-diagram.mmd](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/diagrams/component-diagram.mmd).

## Основні компоненти

| Компонент | Призначення |
|---|---|
| CatalogUI | Перегляд каталогу, пошук та інформація про книги |
| OrderUI | Оформлення замовлення |
| StaffUI | Інтерфейс працівника магазину |
| BackendAPI | Приймання та маршрутизація запитів |
| CatalogService | Обробка запитів каталогу |
| OrderService | Валідація, створення та опрацювання замовлень |
| StockService | Перевірка складських залишків |
| DataAccess | Забезпечення доступу до бази даних |
| Database | Зберігання даних та виконання транзакційних операцій |

Зовнішні актори системи: Customer (покупець) та Staff (працівник магазину).

## Інтерфейси та залежності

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

Детальний опис інтерфейсів, операцій та залежностей наведено у файлі [interfaces.md](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/interfaces.md).

## Покриття сценаріїв використання

| Use Case | Призначення | Основні компоненти |
|---|---|---|
| UC-01 | Переглянути каталог | CatalogUI, CatalogService |
| UC-02 | Знайти книгу | CatalogUI, CatalogService |
| UC-03 | Переглянути інформацію про книгу | CatalogUI, CatalogService |
| UC-04 | Оформити замовлення | OrderUI, OrderService, StockService |
| UC-05 | Опрацювати замовлення | StaffUI, OrderService |

Взаємодія всіх інтерфейсів користувачів із серверними компонентами здійснюється через BackendAPI, а доступ сервісів до Database - через DataAccess.

## Основні бізнес-правила

- Замовлення можна оформити без обов'язкової реєстрації.
- Замовлення має містити щонайменше одну позицію.
- Кожна позиція ORDER_ITEM пов'язана з конкретним EDITION.
- Кількість примірників має бути не меншою за 1 і не перевищувати доступний залишок.
- Однакові видання групуються перед перевіркою залишків.
- Ціна фіксується під час оформлення замовлення.
- Створення ORDER та ORDER_ITEM, фіксація ціни й оновлення залишків виконуються в межах однієї транзакції.
- Після успішного виконання транзакції виконується commit(), а в разі помилки активної транзакції - rollback().
- Якщо під час транзакції виявлено недостатній залишок, після rollback() повторно отримується актуальна доступна кількість примірників.
- Прямий доступ інтерфейсів користувачів до бази даних не передбачений.
- Передавання контактних даних здійснюється через HTTPS із TLS 1.2 або вище.
- Усі серверні компоненти працюють у межах одного монолітного застосунку.

## Структура проєкту

```text
task-5-architecture/
├── adr/                     # Прийняті рішення та їх обґрунтування
├── ai/                      # Запити до ШІ та огляди результатів
├── diagrams/
│   ├── component-diagram.md  # Опис і графічне представлення діаграми
│   └── component-diagram.mmd # Вихідний код Mermaid
├── spec.md                  # Специфікація завдання
├── interfaces.md            # Компоненти, інтерфейси та залежності
├── traceability.md          # Матриця трасування
├── CHECKLIST.md             # Перевірка готовності
├── DEFENSE.md               # Матеріали для захисту та аудит розбіжностей
└── README.md                # Опис проєкту
```

## Документація

- [`spec.md`](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/spec.md) - специфікація завдання та критерії прийняття.
- [`diagrams/component-diagram.md`](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/diagrams/component-diagram.md) - опис і графічне представлення архітектури.
- [`diagrams/component-diagram.mmd`](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/diagrams/component-diagram.mmd) - вихідний код Mermaid.
- [`interfaces.md`](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/interfaces.md) - опис компонентів, інтерфейсів, операцій та залежностей.
- [`traceability.md`](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/traceability.md) - матриця трасування архітектури з результатами попередніх завдань.
- [`adr/`](https://github.com/LilG3ra/MAVPZ/tree/main/task-5-architecture/adr) - обґрунтування прийнятих архітектурних рішень.
- [`ai/`](https://github.com/LilG3ra/MAVPZ/tree/main/task-5-architecture/ai) - запити до ШІ, огляди та історія перевірок.
- [`CHECKLIST.md`](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/CHECKLIST.md) - чеклист готовності завдання.
- [`DEFENSE.md`](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/DEFENSE.md) - матеріали для підсумкового захисту, аудит трьох основних розбіжностей та результати їх виправлення.

## Джерела вимог

- [ER-модель Завдання №1](https://github.com/LilG3ra/MAVPZ/blob/main/task-1-domain-er/diagrams/er-model.md) - основа для визначення сутностей бази даних.
- [Use Cases Завдання №2](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/use-cases.md) - основа для визначення функціональності системи.
- [Функціональні вимоги EARS](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/requirements/functional.md).
- [Нефункціональні вимоги](https://github.com/LilG3ra/MAVPZ/tree/main/task-2-requirements-use-case/requirements).
- [Gherkin-сценарії UC-04](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/scenarios/UC-04-order-scenario.md).
- [Sequence Diagram Завдання №3](https://github.com/LilG3ra/MAVPZ/tree/main/task-3-sequence-diagram/diagrams) - основа для визначення компонентів та їхньої взаємодії.
- [Activity Diagram Завдання №4](https://github.com/LilG3ra/MAVPZ/blob/main/task-4-process-behavior/diagrams/UC-04-activity.md) - основа для визначення процесів, перевірок та бізнес-правил.
- [Матриця трасування Завдання №4](https://github.com/LilG3ra/MAVPZ/blob/main/task-4-process-behavior/traceability.md).

Документи попередніх завдань не копіюються до Завдання №5. Для зв'язку між ними використовується [матриця трасування архітектури](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/traceability.md).

## Перегляд діаграми

Component Diagram створено за допомогою Mermaid Flowchart. У Markdown-файлі на GitHub діаграма відображається безпосередньо з блоку `mermaid`, тому окреме зображення не потрібне. Для перегляду, редагування та перевірки Mermaid-коду можна використати [Mermaid Live](https://mermaid.live/). Provided та required інтерфейси представлені окремими елементами з відповідними підписами зв'язків. Для покращення читабельності використано кольорове розділення компонентів за їхнім призначенням.

## Межі роботи

Завдання охоплює лише моделювання архітектури системи. Реалізація вебзастосунку, фізичної бази даних та зовнішніх інтеграцій не передбачена. Payment, Delivery API, SMS/Email та OAuth/Identity представлені окремим блоком Out of Scope без активних залежностей із компонентами системи. Фактичне виконання нефункціональних вимог перевірятиметься після реалізації системи. 
