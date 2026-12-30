# Дудин Егор Васильевич · student8

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/oozy666/system-integration-utmn/tree/52087098743ef8a6829b7e78e1a3eb0b319559aa) · `52087098743e`

## Как проходит синхронизация

n8n получает страницы CMS, использует параметризованный upsert с обновлением по ключу и экспортирует все строки PostgreSQL.

## Обоснование оценки за код

Номер страницы хранится в общем состоянии workflow. Пересекающиеся запуски могут сбить счётчик друг друга. В CSV переводы строк заменяются пробелом, а разделитель внутри поля не обрабатывается. Счётчик лучше держать в данных одного запуска.

## Где проверить в коде

- `workflows/sync_cms_to_report.json` — [Init Pagination](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L29), [Fetch CMS Page](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L39), [Upsert Spare to Postgres](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L103), [Check Next Page](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L123), [Select All Historical Spares](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L163), [Build CSV](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L181), [Get Auth Token](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L191), [Upload CSV to Report API](https://github.com/oozy666/system-integration-utmn/blob/52087098743ef8a6829b7e78e1a3eb0b319559aa/workflows/sync_cms_to_report.json#L206)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
