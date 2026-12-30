# Лаптев Андрей Александрович · student20

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/Frozaxxx/integration-lab/tree/a6463bd48005dc657d78edef936ec5a38e20499c) · `a6463bd48005`

## Как проходит синхронизация

Python загружает страницы CMS и применяет изменения в транзакции SQLite. Для отчёта вызывается all_spares, пустая база обрабатывается явно. Есть тесты миграции и статуса исчезнувших позиций.

## Обоснование оценки за код

Минус один по условию о технологии. Оркестрация, доступ к SQLite и HTTP реализованы средствами Python без интеграционной платформы. Само хранение истории реализовано.

## Где проверить в коде

- `application.py` — [37](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/parts_sync/application.py#L37) · [45](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/parts_sync/application.py#L45)
- `sqlite_inventory.py` — [28](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/parts_sync/infrastructure/sqlite_inventory.py#L28) · [65](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/parts_sync/infrastructure/sqlite_inventory.py#L65) · [74](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/parts_sync/infrastructure/sqlite_inventory.py#L74)
- `course_api.py` — [68](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/parts_sync/infrastructure/course_api.py#L68) · [105](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/parts_sync/infrastructure/course_api.py#L105)
- `test_sync.py` — [68](https://github.com/Frozaxxx/integration-lab/blob/a6463bd48005dc657d78edef936ec5a38e20499c/test_sync.py#L68)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
