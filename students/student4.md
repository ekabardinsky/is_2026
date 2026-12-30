# Белый Артём Евгеньевич · student4

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/wndslr/integration/tree/5582b50d35d9067c5043119e7ef9c86977442c3b) · `5582b50d35d9`

## Как проходит синхронизация

Есть защита от пустой CMS, удаление дублей, upsert и отметка исчезнувших деталей. В CSV входят и неактивные записи, специальные символы экранируются.

## Обоснование оценки за код

Два сетевых шага, обход CMS и получение токена, написаны вручную через this.helpers.httpRequest внутри Code. Снял балл за обход профильных узлов HTTP Request и их пагинации. PostgreSQL и отправка отчёта используют штатные узлы.

## Где проверить в коде

- `n8n-integration.json` — [Ensure History Table](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L50), [Fetch All CMS Pages](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L73), [Normalize Fields](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L86), [Upsert Parts](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L99), [Build Current Codes List](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L239), [Mark Parts Missing From CMS](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L252), [Select Current State](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L277), [Build CSV](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L299), [Request Access Token](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L312), [Send Report CSV](https://github.com/wndslr/integration/blob/5582b50d35d9067c5043119e7ef9c86977442c3b/n8n-integration.json#L325)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 39 доступных работ не выявлено. Сравнение не устанавливает авторство.
