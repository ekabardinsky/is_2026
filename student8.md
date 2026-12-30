# Дудин Егор Васильевич · student8

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/oozy666/system-integration-utmn/tree/52087098743ef8a6829b7e78e1a3eb0b319559aa) · [Исходники](repos/student8/) · `52087098743e`

## Как проходит синхронизация

n8n получает страницы CMS, использует параметризованный upsert с обновлением по ключу и экспортирует все строки PostgreSQL.

## Обоснование оценки за код

Номер страницы хранится в общем состоянии workflow. Пересекающиеся запуски могут сбить счётчик друг друга. В CSV переводы строк заменяются пробелом, а разделитель внутри поля не обрабатывается. Счётчик лучше держать в данных одного запуска.

## Где проверить в коде

- `workflows/sync_cms_to_report.json` — [Init Pagination](repos/student8/workflows/sync_cms_to_report.json#L29), [Fetch CMS Page](repos/student8/workflows/sync_cms_to_report.json#L39), [Upsert Spare to Postgres](repos/student8/workflows/sync_cms_to_report.json#L103), [Check Next Page](repos/student8/workflows/sync_cms_to_report.json#L123), [Select All Historical Spares](repos/student8/workflows/sync_cms_to_report.json#L163), [Build CSV](repos/student8/workflows/sync_cms_to_report.json#L181), [Get Auth Token](repos/student8/workflows/sync_cms_to_report.json#L191), [Upload CSV to Report API](repos/student8/workflows/sync_cms_to_report.json#L206)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
