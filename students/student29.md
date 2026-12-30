# Нурдинов Наби Махаматович · student29

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/yaanabi/integration-lab/tree/1cba442d6be899b64f31494649bae617471b4aeb) · `1cba442d6be8`

## Как проходит синхронизация

Входящий процесс n8n обходит страницы по десять записей и выполняет параметризованный upsert в public.spares. Экспорт читает таблицу целиком, останавливается при пустой выборке и экранирует значения перед отправкой.

## Обоснование оценки за код

Сохранённые ранее коды остаются в отчёте. Для раздельных запусков полезно сохранять отметку завершения импорта и сверять её перед отправкой.

## Где проверить в коде

- `workflows/CMS TO Postgres.json` — [Fetch CMS parts](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/CMS%20TO%20Postgres.json#L15), [Upsert spare parts](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/CMS%20TO%20Postgres.json#L61)
- `workflows/Historical Spare Parts Export.json` — [Read Historical Parts](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/Historical%20Spare%20Parts%20Export.json#L15), [convert to CSV](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/Historical%20Spare%20Parts%20Export.json#L36), [get token](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/Historical%20Spare%20Parts%20Export.json#L49), [Upload CSV Report](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/Historical%20Spare%20Parts%20Export.json#L72)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай I

**25% · Есть подозрения на списывание** · [18](student18.md), [29](student29.md)

Тела escapeCsv и escapeCsvValue идентичны без пробелов, 145 символов. Оба решения обходят список полей при формировании строк. У 18 SQLite и единый процесс, у 29 PostgreSQL и два процесса. Короткий типовой алгоритм слабо указывает на заимствование.

- student18 — [Синхронизация CMS (Корниенко).json, стр. 115](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L115)
- student29 — [Historical Spare Parts Export.json, стр. 38](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/Historical%20Spare%20Parts%20Export.json#L38)

### Случай L

**15% · Есть подозрения на списывание** · [29](student29.md), [19](student19.md), [30](student30.md)

**Расположение узлов.** У 19 и 29 в обоих процессах совпали все восемь позиций работы 29 вместе с типами узлов и связями. В загрузке это три узла на X = 0, 224, 448. В отчёте это пять узлов на X = 0, 224, 448, 672, 896. Везде Y = 0. У 19 есть шестой шаг проверки результата. Оба используют транзакционный режим записи, но различаются настройки пагинации, обработка пустой БД и завершающий перенос строки CSV. У 30 четыре шага отчёта совпадают с 29 только после сдвига на 672 по X.

**Сопоставление кода.** При сравнении без пробелов в SQL-запросе записи совпали 96 токенов из 104 у 19 и 98 у 29 (95,0% по SequenceMatcher), из них 93 подряд. Список параметров совпадает и у 30. У 19 дополнительно обновляется last_seen_at и возвращается spare_code. В SELECT сходство 86,3%, в JavaScript выгрузки — 70,9%. У 29 есть проверка пустой выборки и завершающий перевод строки. Идентичных непустых файлов и общих UUID узлов у 19 и 29 не обнаружено.

Запрос upsert у 29 близок к 19 и 30 по токенам на 95–97%. Сходство сосредоточено в списке колонок, параметрах и ON CONFLICT. Это предсказуемая реализация одного контракта. Связь 19 с 30 разобрана отдельно в H.

- student29 — [CMS TO Postgres.json, стр. 64](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/CMS%20TO%20Postgres.json#L64)
- student19 — [sync-spares.json.json, стр. 63](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L63)
- student30 — [Obukhova integration n8n.json, стр. 86](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L86)
