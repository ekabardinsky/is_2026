# Запоточный Дмитрий Игоревич · student12

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/mudimka/integration/tree/d4347223812dc5fd91516b504f2d51818875e285) · `d4347223812d`

## Как проходит синхронизация

Решение проверяет пустую выгрузку, ограничивает число страниц, обновляет PostgreSQL и помечает неактивные позиции. Полная выборка для отчёта сохраняет историю.

## Обоснование оценки за код

Авторизация и запросы страниц выполняются через this.helpers.httpRequest в JavaScript. Снял один балл за замену узлов HTTP Request собственным циклом и логикой входа. Для БД и отправки используются профильные узлы.

## Где проверить в коде

- `n8n-workflow-spares-sync.json` — [Create Table](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L50), [Login](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L73), [Fetch CMS](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L86), [Upsert Spares](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L99), [Mark Missing Inactive](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L252), [Select All](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L275), [Build CSV](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L297), [Send to Report API](https://github.com/mudimka/integration/blob/d4347223812dc5fd91516b504f2d51818875e285/n8n-workflow-spares-sync.json#L310)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
