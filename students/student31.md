# Павленко Андрей Викторович · student31

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/AdminVDST/IntegraSystems/tree/ad3e35e946013510dbc6955de75918ecdb13052e) · `ad3e35e94601`

## Как проходит синхронизация

Штатные узлы n8n загружают страницы и обновляют PostgreSQL. Файл строится из данных БД через string_agg, преобразуется в текст и отправляется как бинарное тело.

## Обоснование оценки за код

В concat_ws необработанные текстовые поля соединяются разделителем. Описание с точкой с запятой или переносом строки нарушит разметку. Стоит проверять значения до агрегации и добавить тест на такие поля.

## Где проверить в коде

- `n8n/workflow.json` — [CMS: загрузить все детали](https://github.com/AdminVDST/IntegraSystems/blob/ad3e35e946013510dbc6955de75918ecdb13052e/n8n/workflow.json#L18), [БД истории: сохранить детали](https://github.com/AdminVDST/IntegraSystems/blob/ad3e35e946013510dbc6955de75918ecdb13052e/n8n/workflow.json#L66), [Report API: получить токен](https://github.com/AdminVDST/IntegraSystems/blob/ad3e35e946013510dbc6955de75918ecdb13052e/n8n/workflow.json#L108), [БД истории: выбрать все детали](https://github.com/AdminVDST/IntegraSystems/blob/ad3e35e946013510dbc6955de75918ecdb13052e/n8n/workflow.json#L135), [Сформировать CSV-отчёт](https://github.com/AdminVDST/IntegraSystems/blob/ad3e35e946013510dbc6955de75918ecdb13052e/n8n/workflow.json#L154), [Report API: загрузить CSV](https://github.com/AdminVDST/IntegraSystems/blob/ad3e35e946013510dbc6955de75918ecdb13052e/n8n/workflow.json#L171)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
