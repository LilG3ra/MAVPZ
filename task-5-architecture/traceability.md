# Матриця трасування архітектури

## 1. Мета

Перевірити відповідність компонентів та інтерфейсів архітектури результатам Завдань №1–4, функціональним і нефункціональним вимогам.

## 2. Трасування функціональних вимог

| Вимоги | Use Case | Компоненти | Інтерфейси |
|---|---|---|---|
| FR-01–FR-02 | UC-01 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | INT-01, INT-04, INT-07, INT-08 |
| FR-03–FR-04 | UC-02 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | INT-01, INT-04, INT-07, INT-08 |
| FR-05–FR-06 | UC-03 | CatalogUI, BackendAPI, CatalogService, DataAccess, Database | INT-01, INT-04, INT-07, INT-08 |
| FR-07–FR-09 | UC-04 | OrderUI, BackendAPI, OrderService | INT-02, INT-05 |
| FR-10–FR-11 | UC-04 | OrderUI, BackendAPI, OrderService, StockService, DataAccess, Database | INT-02, INT-05, INT-06, INT-07, INT-08 |
| FR-12 | UC-04 | OrderUI, BackendAPI, OrderService | INT-02, INT-05 |
| FR-13–FR-14 | UC-04 | OrderService, DataAccess, Database | INT-07, INT-08 |
| FR-15 | UC-04 | OrderService, BackendAPI, OrderUI | INT-05, INT-02 |
| FR-16–FR-18 | UC-05 | StaffUI, BackendAPI, OrderService, DataAccess, Database | INT-03, INT-05, INT-07, INT-08 |

## 3. Трасування сценаріїв UC-04

| Gherkin | Sequence Diagram | Activity Diagram | Основні компоненти |
|---|---|---|---|
| UC04-S01 | SC-01 | DB3–DB6, OS7, OK1–OK4 | OrderUI, BackendAPI, OrderService, StockService, DataAccess, Database |
| UC04-S02 | SC-02 | D5, E4, MSG3 | OrderUI, BackendAPI, OrderService, StockService, DataAccess, Database |
| UC04-S03 | SC-03 | D3, E3, MSG2 | OrderUI, BackendAPI, OrderService |
| UC04-S04 | SC-04 | D1, E1, MSG1 | OrderUI, BackendAPI, OrderService |
| FR-08 | - | D2, E2, MSG4 | OrderUI, BackendAPI, OrderService |
| Конфлікт залишків | - | D8, RB1, OS8, OS5, OS6, D14 | OrderService, StockService, DataAccess, Database |
| Технічна помилка | - | D0, D6, D9, D10, D12, E5, RB2, MSG5 | OrderUI, BackendAPI, OrderService, DataAccess, Database |

## 4. Трасування ER-моделі

| Сутність | Компоненти, які працюють із даними |
|---|---|
| BOOK | CatalogService, DataAccess, Database |
| AUTHOR | CatalogService, DataAccess, Database |
| GENRE | CatalogService, DataAccess, Database |
| EDITION | CatalogService, StockService, OrderService, DataAccess, Database |
| PUBLISHER | CatalogService, DataAccess, Database |
| USER | OrderService, DataAccess, Database |
| ORDER | OrderService, DataAccess, Database |
| ORDER_ITEM | OrderService, DataAccess, Database |

Зв'язок USER із замовленням залишається необов'язковим. Гостьове оформлення не потребує створення USER.

## 5. Трасування нефункціональних вимог

| Вимога | Компоненти | Призначення |
|---|---|---|
| NFR-01 | BackendAPI, CatalogService, DataAccess, Database | Швидке завантаження каталогу |
| NFR-02 | BackendAPI, CatalogService, DataAccess, Database | Швидкий пошук книг |
| NFR-03 | BackendAPI, OrderService, StockService, DataAccess, Database | Оперативне оформлення замовлення |
| NFR-04 | Monolithic Backend, Database | Стабільність та доступність системи |
| NFR-05 | OrderUI, BackendAPI | Захищене передавання контактних даних |
| NFR-06 | CatalogUI, OrderUI, StaffUI | Адаптивність інтерфейсів |
| NFR-07 | CatalogUI, OrderUI, StaffUI | Україномовний інтерфейс |

Числові критерії прийняття визначені в нефункціональних вимогах Завдання №2. 

## 6. Трасування залежностей

Залежності DEP-01–DEP-10 та відповідні інтерфейси INT-01–INT-08 визначено у файлі [interfaces.md](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/interfaces.md) та графічно представлено на [Component Diagram](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/diagrams/component-diagram.md).

## 7. Джерела

- [ER-модель Завдання №1](https://github.com/LilG3ra/MAVPZ/blob/main/task-1-domain-er/diagrams/er-model.md)
- [Use Cases Завдання №2](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/diagrams/UC.md)
- [Функціональні вимоги FR-01–FR-18](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/requirements/functional.md)
- [Нефункціональні вимоги Завдання №2](https://github.com/LilG3ra/MAVPZ/tree/main/task-2-requirements-use-case/requirements)
- [Gherkin UC04-S01–UC04-S04](https://github.com/LilG3ra/MAVPZ/blob/main/task-2-requirements-use-case/scenarios/UC-04-order-scenario.md)
- [Sequence Diagram Завдання №3](https://github.com/LilG3ra/MAVPZ/tree/main/task-3-sequence-diagram/diagrams)
- [Activity Diagram Завдання №4](https://github.com/LilG3ra/MAVPZ/blob/main/task-4-process-behavior/diagrams/UC-04-activity.md)
- [Специфікація Завдання №5](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/spec.md)
- [Компоненти та інтерфейси](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/interfaces.md)
- [Component Diagram](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/diagrams/component-diagram.md)

## 8. Висновок

На рівні архітектурної моделі забезпечено трасування всіх 18 функціональних вимог, 7 нефункціональних вимог, 5 сценаріїв використання, 4 основних сценаріїв UC-04 та 8 сутностей ER-моделі.BackendAPI та DataAccess деталізують попередні моделі без зміни бізнес-правил. 
