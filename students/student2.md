# Баймурзина Элина Данисовна · student2

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/elinakiztamum123-glitch/integration/tree/919786b37dabf92975d21da56a9dfbc60fff56d6) · `919786b37dab`

## Как проходит синхронизация

В корневом процессе есть получение токена, запись в PostgreSQL, выборка и отправка CSV. Во втором периоде пакет передаётся параметром, а поля CSV экранируются.

## Обоснование оценки за код

В корневом workflow первого периода есть все шесть этапов. Отдельный процесс в `period-2` заканчивается подготовкой CSV. За отсутствие отправки в этом дополнительном процессе балл не снимался.

Оценка за код — 4. В основном процессе значения CMS подставляются прямо в SQL. Апостроф в названии детали может нарушить запрос. В Build CSV поля соединяются через `join(';')` без экранирования. Рекомендуется перенести параметризованный запрос и обработку полей из второго процесса в основной.

[Схема первого процесса](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/workflow.jpg) · [Результат первого периода — 5, все 50 записей верны](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/result.jpg)

## Где проверить в коде

- `period-2/workflow.json` — [Load CMS Spares](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/period-2/workflow.json#L15), [Upsert History DB](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/period-2/workflow.json#L56), [Read All History](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/period-2/workflow.json#L75), [Prepare CSV File](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/period-2/workflow.json#L91)
- `workflow.json` — [Get Bearer Token](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/workflow.json#L16), [Fetch All CMS Pages](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/workflow.json#L31), [Upsert to PostgreSQL](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/workflow.json#L41), [Read All from DB](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/workflow.json#L59), [Build CSV](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/workflow.json#L77), [Upload CSV to Report API](https://github.com/elinakiztamum123-glitch/integration/blob/919786b37dabf92975d21da56a9dfbc60fff56d6/workflow.json#L87)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 39 доступных работ не выявлено. Сравнение не устанавливает авторство.
