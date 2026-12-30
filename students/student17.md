# Кокшаров Владимир Михайлович · student17

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/FomkaST/cms-integration/tree/b5fec62aa1f80f79886442df32487c1eb8b00f92) · `b5fec62aa1f8`

## Как проходит синхронизация

Постраничный HTTP-запрос и PostgreSQL upsert обновляют время последнего наблюдения. Исчезнувшие позиции помечаются неактивными и остаются в выборке отчёта.

## Обоснование оценки за код

При построении CSV код соединяет необработанные значения. Разделитель или перевод строки в названии нарушит структуру отчёта. Нужна проверка формата до отправки.

## Где проверить в коде

- `workflow.json` — [Get Token](https://github.com/FomkaST/cms-integration/blob/b5fec62aa1f80f79886442df32487c1eb8b00f92/workflow.json#L4), [Upload CSV](https://github.com/FomkaST/cms-integration/blob/b5fec62aa1f80f79886442df32487c1eb8b00f92/workflow.json#L22), [Generate CSV](https://github.com/FomkaST/cms-integration/blob/b5fec62aa1f80f79886442df32487c1eb8b00f92/workflow.json#L93), [Fetch CMS Spare Parts](https://github.com/FomkaST/cms-integration/blob/b5fec62aa1f80f79886442df32487c1eb8b00f92/workflow.json#L117), [Upsert Spare Parts](https://github.com/FomkaST/cms-integration/blob/b5fec62aa1f80f79886442df32487c1eb8b00f92/workflow.json#L166), [Mark Inactive Spare Parts](https://github.com/FomkaST/cms-integration/blob/b5fec62aa1f80f79886442df32487c1eb8b00f92/workflow.json#L189), [Select All Spare Parts](https://github.com/FomkaST/cms-integration/blob/b5fec62aa1f80f79886442df32487c1eb8b00f92/workflow.json#L210)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 39 доступных работ не выявлено. Сравнение не устанавливает авторство.
