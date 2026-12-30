# Жуйкова Татьяна Ивановна · student10

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/zhuikovatanya/integration-course/tree/24b6871e1867e2144e54bc1a1093a635b18597bb) · [Исходники](repos/student10/) · `24b6871e1867`

## Как проходит синхронизация

Два процесса n8n сохраняют версии и обновляют текущие записи. Выгрузка использует PostgreSQL, экранирует поля и отправляет файл через HTTP Request.

## Обоснование оценки за код

В обоих запросах CMS включено ограничение числа страниц без явно заданного максимума. При достижении лимита частичная выборка может попасть в расчёт удалений. Также нужен порядок обновления Bearer-токена, который сейчас берётся из готовых credentials.

## Где проверить в коде

- `workflows/CMS Spares Sync.json` — [Convert to File](repos/student10/workflows/CMS%20Spares%20Sync.json#L4), [Upsert Current Spares](repos/student10/workflows/CMS%20Spares%20Sync.json#L22), [Get Spares for Export](repos/student10/workflows/CMS%20Spares%20Sync.json#L156), [Build CSV Content](repos/student10/workflows/CMS%20Spares%20Sync.json#L196), [Upload CSV Report](repos/student10/workflows/CMS%20Spares%20Sync.json#L209), [Fetch CMS Spares](repos/student10/workflows/CMS%20Spares%20Sync.json#L255)
- `workflows/CMS TO Postgres History.json` — [Create History Index](repos/student10/workflows/CMS%20TO%20Postgres%20History.json#L4), [Prepare CMS Data](repos/student10/workflows/CMS%20TO%20Postgres%20History.json#L25), [Save Spare History](repos/student10/workflows/CMS%20TO%20Postgres%20History.json#L71), [Mark Deleted Spares](repos/student10/workflows/CMS%20TO%20Postgres%20History.json#L94), [Update Current Spares](repos/student10/workflows/CMS%20TO%20Postgres%20History.json#L117), [Fetch CMS Spares](repos/student10/workflows/CMS%20TO%20Postgres%20History.json#L151)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
