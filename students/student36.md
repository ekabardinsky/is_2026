# Репин Никита Александрович · student36

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 3 · Проверка кода — 5 · Итог — 3**

[Версия на GitHub](https://github.com/nikitarepin1UTMN/integration-systems/tree/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1) · `b1d93ca12cb7`

## Как проходит синхронизация

n8n собирает страницы, проверяет пустой набор, устраняет дубли и обновляет PostgreSQL с сохранением выбывших позиций. Отчёт читает всю историю. Есть журнал запуска и тестовый сценарий двух периодов.

## Обоснование оценки за код

Код поддерживает оба периода. API выставил 3, поэтому итог ограничен фактическим результатом. Для упрощения SQL стоит передавать пакет как параметр вместо вставки текста с проверкой разделителя $cms$.

## Где проверить в коде

- `n8n/workflows/cms-sync.json` — [Шаг 1. Забрать детали из CMS](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L38), [Шаг 2. Собрать и почистить](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L92), [Шаг 3. Записать в историю (БД)](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L105), [Шаг 4. Прочитать всю историю](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L126), [Шаг 5. Собрать CSV](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L147), [Шаг 6. Получить токен](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L160), [Шаг 7. Отправить отчёт](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L183), [Шаг 8. Записать лог прогона](https://github.com/nikitarepin1UTMN/integration-systems/blob/b1d93ca12cb726a8acf1b6abb12b68bcd8e58eb1/n8n/workflows/cms-sync.json#L216)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 39 доступных работ не выявлено. Сравнение не устанавливает авторство.
