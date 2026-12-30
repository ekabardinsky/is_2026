# Запоточный Дмитрий Игоревич · student12

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/mudimka/integration/tree/d4347223812dc5fd91516b504f2d51818875e285) · [Исходники](repos/student12/) · `d4347223812d`

## Как проходит синхронизация

Решение проверяет пустую выгрузку, ограничивает число страниц, обновляет PostgreSQL и помечает неактивные позиции. Полная выборка для отчёта сохраняет историю.

## Обоснование оценки за код

Авторизация и запросы страниц выполняются через this.helpers.httpRequest в JavaScript. Снял один балл за замену узлов HTTP Request собственным циклом и логикой входа. Для БД и отправки используются профильные узлы.

## Где проверить в коде

- `n8n-workflow-spares-sync.json` — [Create Table](repos/student12/n8n-workflow-spares-sync.json#L50), [Login](repos/student12/n8n-workflow-spares-sync.json#L73), [Fetch CMS](repos/student12/n8n-workflow-spares-sync.json#L86), [Upsert Spares](repos/student12/n8n-workflow-spares-sync.json#L99), [Mark Missing Inactive](repos/student12/n8n-workflow-spares-sync.json#L252), [Select All](repos/student12/n8n-workflow-spares-sync.json#L275), [Build CSV](repos/student12/n8n-workflow-spares-sync.json#L297), [Send to Report API](repos/student12/n8n-workflow-spares-sync.json#L310)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
