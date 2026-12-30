# Белый Артём Евгеньевич · student4

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/wndslr/integration/tree/5582b50d35d9067c5043119e7ef9c86977442c3b) · [Исходники](repos/student4/) · `5582b50d35d9`

## Как проходит синхронизация

Есть защита от пустой CMS, удаление дублей, upsert и отметка исчезнувших деталей. В CSV входят и неактивные записи, специальные символы экранируются.

## Обоснование оценки за код

Два сетевых шага, обход CMS и получение токена, написаны вручную через this.helpers.httpRequest внутри Code. Снял балл за обход профильных узлов HTTP Request и их пагинации. PostgreSQL и отправка отчёта используют штатные узлы.

## Где проверить в коде

- `n8n-integration.json` — [Ensure History Table](repos/student4/n8n-integration.json#L50), [Fetch All CMS Pages](repos/student4/n8n-integration.json#L73), [Normalize Fields](repos/student4/n8n-integration.json#L86), [Upsert Parts](repos/student4/n8n-integration.json#L99), [Build Current Codes List](repos/student4/n8n-integration.json#L239), [Mark Parts Missing From CMS](repos/student4/n8n-integration.json#L252), [Select Current State](repos/student4/n8n-integration.json#L277), [Build CSV](repos/student4/n8n-integration.json#L299), [Request Access Token](repos/student4/n8n-integration.json#L312), [Send Report CSV](repos/student4/n8n-integration.json#L325)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
