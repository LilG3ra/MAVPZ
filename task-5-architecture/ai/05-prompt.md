# ШІ взаємодія 05 - Визначення інтерфейсів та залежностей

## Інструмент

ChatGPT.

## Оригінальний запит користувача

На основі восьми компонентів, які я обрала, визнач provided та required інтерфейси, залежності між компонентами та поясни, як вони будуть взаємодіяти. Врахуй мої попередні завдання №1–4, щоб не було розбіжностей між діаграмами. Результат представ у вигляді таблиці та не додавай зайвих інтерфейсів.

## Контекст звернення

Після визначення восьми компонентів системи потрібно було визначити інтерфейси та залежності між ними з урахуванням обраної монолітної архітектури.

## Результат звернення

ШІ запропонував сім програмних інтерфейсів:

| ID | Інтерфейс | Provided | Required |
|---|---|---|---|
| INT-01 | ICatalogAPI | BackendAPI | CatalogUI |
| INT-02 | IOrderAPI | BackendAPI | OrderUI |
| INT-03 | IStaffAPI | BackendAPI | StaffUI |
| INT-04 | ICatalogService | CatalogService | BackendAPI |
| INT-05 | IOrderService | OrderService | BackendAPI |
| INT-06 | IStockCheck | StockService | OrderService |
| INT-07 | IDataAccess | Database | CatalogService, OrderService, StockService |

Для кожного інтерфейсу було визначено основні операції, компоненти, які його надають та використовують, а також відповідність функціональним вимогам. ШІ запропонував дев'ять залежностей між компонентами:

- CatalogUI -> BackendAPI.
- OrderUI -> BackendAPI.
- StaffUI -> BackendAPI.
- BackendAPI -> CatalogService.
- BackendAPI -> OrderService.
- OrderService -> StockService.
- CatalogService -> Database.
- OrderService -> Database.
- StockService -> Database.

Було збережено основні операції submitOrder(), checkStock(), queryEditionStock() та createOrderAtomically() з попередніх завдань. Операції валідації залишено внутрішніми операціями OrderService, а commit() та rollback() залишено внутрішніми операціями Database. IDataAccess запропоновано використовувати як інтерфейс доступу до даних без створення окремого програмного компонента.

## Статус

Сформовано попередній перелік із семи програмних інтерфейсів та дев'яти міжкомпонентних залежностей. Отриману інформацію я використаю під час підготовки специфікації та побудови Component Diagram.
