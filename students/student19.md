# Курбацкий Максим Андреевич · student19

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/extrickgirl/integration/tree/17d13e1720e1b012576de714894fdbcb52ab72bd) · `17d13e1720e1`

## Как проходит синхронизация

В первом процессе n8n страницы CMS записываются через параметризованный INSERT с обновлением при конфликте. Второй процесс самостоятельно читает всю историю, экранирует поля CSV и проверяет результат после отправки.

## Обоснование оценки за код

Разделение позволяет повторить отправку без новой загрузки CMS. Для автоматического запуска стоит контролировать время последней успешной синхронизации, чтобы не отправить устаревший снимок.

## Где проверить в коде

- `workflows/send-report.json` — [Read Spares](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L4), [Generate CSV](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L25), [Get Auth Token](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L38), [Send CSV Report](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L66), [Check Result](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L105)
- `workflows/sync-spares.json.json` — [Получение деталей](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L15), [Синхронизация БД](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L60)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай H

**35% · Есть подозрения на списывание** · [19](student19.md), [30](student30.md)

**Расположение узлов.** Четыре связанных шага отчёта у 19 и 30 совмещаются при сдвиге на 672 по X. Это выборка, сборка CSV, получение токена и отправка. У 19 есть дополнительная проверка результата, у 30 совмещены загрузка и отправка.

В запросе upsert совпадают 99 последовательных токенов, сходство всего запроса 98,1%. Сходство JavaScript выгрузки около 80% до нормализации. У 19 два процесса и проверка результата, у 30 один процесс с проверкой подключения. Запрос типовой для данной схемы.

- student19 — [sync-spares.json.json, стр. 63](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L63), [send-report.json, стр. 27](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L27)
- student30 — [Obukhova integration n8n.json, стр. 86](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L86), [Obukhova integration n8n.json, стр. 186](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L186)

### Случай L

**15% · Есть подозрения на списывание** · [29](student29.md), [19](student19.md), [30](student30.md)

**Расположение узлов.** У 19 и 29 в обоих процессах совпали все восемь позиций работы 29 вместе с типами узлов и связями. В загрузке это три узла на X = 0, 224, 448. В отчёте это пять узлов на X = 0, 224, 448, 672, 896. Везде Y = 0. У 19 есть шестой шаг проверки результата. Оба используют транзакционный режим записи, но различаются настройки пагинации, обработка пустой БД и завершающий перенос строки CSV. У 30 четыре шага отчёта совпадают с 29 только после сдвига на 672 по X.

**Сопоставление кода.** При сравнении без пробелов в SQL-запросе записи совпали 96 токенов из 104 у 19 и 98 у 29 (95,0% по SequenceMatcher), из них 93 подряд. Список параметров совпадает и у 30. У 19 дополнительно обновляется last_seen_at и возвращается spare_code. В SELECT сходство 86,3%, в JavaScript выгрузки — 70,9%. У 29 есть проверка пустой выборки и завершающий перевод строки. Идентичных непустых файлов и общих UUID узлов у 19 и 29 не обнаружено.

Запрос upsert у 29 близок к 19 и 30 по токенам на 95–97%. Сходство сосредоточено в списке колонок, параметрах и ON CONFLICT. Это предсказуемая реализация одного контракта. Связь 19 с 30 разобрана отдельно в H.

- student29 — [CMS TO Postgres.json, стр. 64](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/CMS%20TO%20Postgres.json#L64)
- student19 — [sync-spares.json.json, стр. 63](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L63)
- student30 — [Obukhova integration n8n.json, стр. 86](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L86)
