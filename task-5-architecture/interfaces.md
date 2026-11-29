# Компоненти та інтерфейси системи

## 1. Компоненти системи

| ID | Компонент | Призначення |
|---|---|---|
| CMP-01 | CatalogUI | Перегляд каталогу та пошук книг |
| CMP-02 | OrderUI | Оформлення замовлення |
| CMP-03 | StaffUI | Перегляд та опрацювання замовлень |
| CMP-04 | BackendAPI | Приймання та маршрутизація запитів |
| CMP-05 | CatalogService | Обробка запитів каталогу |
| CMP-06 | OrderService | Валідація, створення та опрацювання замовлень |
| CMP-07 | StockService | Перевірка складських залишків |
| CMP-08 | DataAccess | Доступ сервісів до бази даних |
| CMP-09 | Database | Зберігання даних та виконання транзакцій |

## 2. Provided та Required інтерфейси

Provided - інтерфейс, який компонент надає.
Required - інтерфейс, який компонент використовує.

| ID | Інтерфейс | Provided | Required |
|---|---|---|---|
| INT-01 | ICatalogAPI | BackendAPI | CatalogUI |
| INT-02 | IOrderAPI | BackendAPI | OrderUI |
| INT-03 | IStaffAPI | BackendAPI | StaffUI |
| INT-04 | ICatalogService | CatalogService | BackendAPI |
| INT-05 | IOrderService | OrderService | BackendAPI |
| INT-06 | IStockCheck | StockService | OrderService |
| INT-07 | IDataAccess | DataAccess | CatalogService, OrderService, StockService |
| INT-08 | IDatabase | Database | DataAccess |

## 3. Основні операції

| Інтерфейс | Операції |
|---|---|
| ICatalogAPI, ICatalogService | getCatalog(), searchBooks(), getBookDetails(), getEditionDetails() |
| IOrderAPI | submitOrder(contactData, items[]) |
| IStaffAPI | getOrders(), getOrderDetails(), updateOrderStatus() |
| IOrderService | submitOrder(), getOrders(), getOrderDetails(), updateOrderStatus() |
| IStockCheck | checkStock(editionId, totalQuantity) |
| IDataAccess, IDatabase | Читання каталогу, queryEditionStock(), createOrderAtomically(), читання замовлень та оновлення статусу |

Операції валідації залишаються внутрішніми операціями OrderService, а commit() та rollback() виконуються в Database у межах createOrderAtomically().

## 4. Залежності між компонентами

| ID | Використовує | Надає | Інтерфейс |
|---|---|---|---|
| DEP-01 | CatalogUI | BackendAPI | ICatalogAPI |
| DEP-02 | OrderUI | BackendAPI | IOrderAPI |
| DEP-03 | StaffUI | BackendAPI | IStaffAPI |
| DEP-04 | BackendAPI | CatalogService | ICatalogService |
| DEP-05 | BackendAPI | OrderService | IOrderService |
| DEP-06 | OrderService | StockService | IStockCheck |
| DEP-07 | CatalogService | DataAccess | IDataAccess |
| DEP-08 | OrderService | DataAccess | IDataAccess |
| DEP-09 | StockService | DataAccess | IDataAccess |
| DEP-10 | DataAccess | Database | IDatabase |

## 5. Узгодженість із попередніми завданнями

- UC-01–UC-03 та FR-01–FR-06 забезпечуються через CatalogUI і CatalogService.
- UC-04 та FR-07–FR-15 забезпечуються через OrderUI, OrderService і StockService.
- UC-05 та FR-16–FR-18 забезпечуються через StaffUI і OrderService.
- Database зберігає всі вісім сутностей ER-моделі Завдання №1.
- BackendAPI та DataAccess деталізують взаємодію компонентів із Завдань №3 та №4 без зміни бізнес-правил.
- Створення замовлення, фіксація ціни та оновлення залишків виконуються в межах однієї транзакції.
- У разі нестачі примірників під час транзакції виконується rollback(), після якого OrderService повторно отримує актуальні залишки через StockService.
- Прямий доступ UI до Database та зовнішні інтеграції не передбачені.

Визначено 9 компонентів, 8 програмних інтерфейсів та 10 залежностей. Документ є основою для побудови Component Diagram відповідно до [spec.md](https://github.com/LilG3ra/MAVPZ/blob/main/task-5-architecture/spec.md).
