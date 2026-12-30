# Нурдинов Наби Махаматович · student29

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/yaanabi/integration-lab/tree/1cba442d6be899b64f31494649bae617471b4aeb) · [Исходники](repos/student29/) · `1cba442d6be8`

## Как проходит синхронизация

Входящий процесс n8n обходит страницы по десять записей и выполняет параметризованный upsert в public.spares. Экспорт читает таблицу целиком, останавливается при пустой выборке и экранирует значения перед отправкой.

## Обоснование оценки за код

Сохранённые ранее коды остаются в отчёте. Для раздельных запусков полезно сохранять отметку завершения импорта и сверять её перед отправкой.

## Где проверить в коде

- `workflows/CMS TO Postgres.json` — [Fetch CMS parts](repos/student29/workflows/CMS%20TO%20Postgres.json#L15), [Upsert spare parts](repos/student29/workflows/CMS%20TO%20Postgres.json#L61)
- `workflows/Historical Spare Parts Export.json` — [Read Historical Parts](repos/student29/workflows/Historical%20Spare%20Parts%20Export.json#L15), [convert to CSV](repos/student29/workflows/Historical%20Spare%20Parts%20Export.json#L36), [get token](repos/student29/workflows/Historical%20Spare%20Parts%20Export.json#L49), [Upload CSV Report](repos/student29/workflows/Historical%20Spare%20Parts%20Export.json#L72)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай I

**25% · На рассмотрении** · [18](student18.md), [29](student29.md)

Тела escapeCsv и escapeCsvValue идентичны без пробелов, 145 символов. Оба решения обходят список полей при формировании строк. У 18 SQLite и единый процесс, у 29 PostgreSQL и два процесса. Короткий типовой алгоритм слабо указывает на заимствование.

- student18 — [Синхронизация CMS (Корниенко).json, стр. 115](repos/student18/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L115)
- student29 — [Historical Spare Parts Export.json, стр. 38](repos/student29/workflows/Historical%20Spare%20Parts%20Export.json#L38)

### Случай L

**15% · На рассмотрении** · [29](student29.md), [19](student19.md), [30](student30.md)

Запрос upsert у 29 близок к 19 и 30 по токенам на 95–97%. Сходство сосредоточено в списке колонок, параметрах и ON CONFLICT. Это предсказуемая реализация одного контракта. Связь 19 с 30 разобрана отдельно в H.

- student29 — [CMS TO Postgres.json, стр. 64](repos/student29/workflows/CMS%20TO%20Postgres.json#L64)
- student19 — [sync-spares.json.json, стр. 63](repos/student19/workflows/sync-spares.json.json#L63)
- student30 — [Obukhova integration n8n.json, стр. 86](repos/student30/Obukhova%20integration%20n8n.json#L86)
