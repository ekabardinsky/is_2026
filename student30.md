# Обухова Алиса Алексеевна · student30

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/kklisssy/integration-obukhova/tree/41289719ac214b1de21f1315f87c67ae35ff54bf) · `41289719ac21`

## Как проходит синхронизация

Процесс проверяет подключение к БД, обходит CMS до пустой страницы и параметризованно обновляет public.spares. Отдельный SELECT читает всю таблицу один раз. Для пустой выборки предусмотрена ошибка.

## Обоснование оценки за код

CSV собирается в явном порядке с экранированием. Полезно добавить ограничение на повтор одной и той же страницы, если CMS перестанет учитывать параметр page.

## Где проверить в коде

- `Obukhova integration n8n.json` — [Подключение БД](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L15), [Получение данных CMS](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L36), [Сохранение данных в БД](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L83), [Чтение данных из БД](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L106), [Получение токена](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L128), [Отправка отчета](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L156), [CSV](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L184)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай H

**35% · На рассмотрении** · [19](student19.md), [30](student30.md)

В запросе upsert совпадают 99 последовательных токенов, сходство всего запроса 98,1%. Сходство JavaScript выгрузки около 80% до нормализации. У 19 два процесса и проверка результата, у 30 один процесс с проверкой подключения. Запрос типовой для данной схемы.

- student19 — [sync-spares.json.json, стр. 63](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L63), [send-report.json, стр. 27](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L27)
- student30 — [Obukhova integration n8n.json, стр. 86](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L86), [Obukhova integration n8n.json, стр. 186](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L186)

### Случай L

**15% · На рассмотрении** · [29](student29.md), [19](student19.md), [30](student30.md)

Запрос upsert у 29 близок к 19 и 30 по токенам на 95–97%. Сходство сосредоточено в списке колонок, параметрах и ON CONFLICT. Это предсказуемая реализация одного контракта. Связь 19 с 30 разобрана отдельно в H.

- student29 — [CMS TO Postgres.json, стр. 64](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/CMS%20TO%20Postgres.json#L64)
- student19 — [sync-spares.json.json, стр. 63](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L63)
- student30 — [Obukhova integration n8n.json, стр. 86](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L86)
