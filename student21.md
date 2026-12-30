# Лузин Александр Сергеевич · student21

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/zazzzaz/integration/tree/d562751bdc66cb9dba5571bf6edd2ec1c77d603c) · [Исходники](repos/student21/) · `d562751bdc66`

## Как проходит синхронизация

Пагинация завершается на короткой странице. Узел PostgreSQL обновляет историю и отдельным запросом получает все строки для отправки в Report API.

## Обоснование оценки за код

При построении csvContent значения соединяются без обработки разделителя и перевода строки. Нужен тест с описанием из нескольких строк и проверка числа полей.

## Где проверить в коде

- `workflow.json` — [Get Token](repos/student21/workflow.json#L15), [Get CMS Spares](repos/student21/workflow.json#L33), [Upsert Postgres](repos/student21/workflow.json#L79), [Select All](repos/student21/workflow.json#L203), [Code in JavaScript](repos/student21/workflow.json#L225), [Send CSV](repos/student21/workflow.json#L238)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
