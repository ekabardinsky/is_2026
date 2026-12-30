# Исобоев Умарджон Рустамджонович · student14

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/Multigeny/system-integration/tree/5736aa1369df31e76154f34f02ed038ec339979d) · [Исходники](repos/student14/) · `5736aa1369df`

## Как проходит синхронизация

n8n получает страницы CMS и вызывает merge_spares в PostgreSQL. SQL COPY выводит историю в UTF-8 с нужным разделителем. Перед отправкой проверяются состав и значения строк.

## Обоснование оценки за код

Для второго потока run.py сам вызывает SQL и готовит файл, а submit.json читает уже готовый CSV. Минус один за обход узла PostgreSQL на этапе выгрузки. Проверку содержимого перед отправкой стоит сохранить.

## Где проверить в коде

- `schema.sql` — [19](repos/student14/sql/schema.sql#L19) · [44](repos/student14/sql/schema.sql#L44)
- `report.sql` — [1](repos/student14/sql/report.sql#L1) · [6](repos/student14/sql/report.sql#L6)
- `run.py` — [170](repos/student14/run.py#L170) · [176](repos/student14/run.py#L176) · [182](repos/student14/run.py#L182)
- `workflows/submit.json` — [Получить токен](repos/student14/workflows/submit.json#L17), [Прочитать CSV](repos/student14/workflows/submit.json#L55), [Передать CSV](repos/student14/workflows/submit.json#L72)
- `workflows/sync.json` — [Страницы CMS](repos/student14/workflows/sync.json#L17), [Обновить историю](repos/student14/workflows/sync.json#L91)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
