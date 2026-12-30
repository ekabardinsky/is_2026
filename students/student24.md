# Медведев Федор Евгеньевич · student24

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/frontmany/Integration/tree/e7a33000edd55e417f3f466daf179a9bad438646) · `e7a33000edd5`

**Оригинал** · [C](../plagiarism.md#c), [D](../plagiarism.md#d)

Преподаватель признал Федора Медведева автором исходной версии. В работе Бикбаевой оба блока JavaScript совпадают с его октябрьской версией, в работе Калугиной они переработаны. Снижение оценки отменено.

## Как проходит синхронизация

n8n проверяет завершённость выгрузки, наличие ключей и повторяющиеся коды до изменения БД. Отдельные параметризованные операции добавляют, обновляют и помечают выбывшие детали. CSV формируется из всей истории.

## Обоснование оценки за код

Проверки защищают от ложного массового удаления при неполной выдаче. Следующее улучшение — объединить изменения в транзакцию, чтобы ошибка между узлами не оставляла промежуточное состояние.

## Где проверить в коде

- `workflow.json` — [Get CMS Spares](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L35), [Get DB Spares](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L88), [Compare Spares](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L111), [Insert New Spares](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L124), [Update Changed Spares](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L148), [Soft Delete Spares](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L172), [Get Token](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L196), [Select History For Report](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L215), [Build CSV Lines](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L237), [Convert to CSV](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L250), [Send CSV Report](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L269)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай C

**95% · Решение по случаю C** · [5](student5.md), [24](student24.md)

**Оригинал принадлежит Федору Медведеву (student24).** Преподаватель пересмотрел решение по истории GitHub. Итог Медведева — 5, Бикбаевой — 2.

Версия Медведева от [4 октября](https://github.com/frontmany/Integration/commit/bf358c7b) и [первая версия Бикбаевой от 19 октября](https://github.com/nadia-bikbaeva/integration-n/commit/c3167c56) содержат два полностью идентичных блока JavaScript для синхронизации и формирования CSV. Совпадают также идентификатор процесса, `versionId` и UUID всех 13 узлов. [16 декабря](https://github.com/frontmany/Integration/commit/30a98030) Медведев переработал синхронизацию. Этим объясняются отличия в итоговых версиях.

**Расположение узлов.** У 5 и 24 совпадают 13 позиций, включая два старта в (−448, 0) и (−448, 200). На девяти позициях совпадают тип узла и операция. Особенно существенно совпадение UUID всех 13 узлов, которое нельзя объяснить шагом сетки.

Один идентификатор workflow и одинаковые UUID всех 13 узлов n8n, 11 одинаковых названий. Совпадают настройки расписания и конвертации CSV. Это сильный признак общего экспорта. У 24 запрос токена перенесён, отличаются SQL и проверка неполной выгрузки.

- student5 — [workflow.json, стр. 1](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/workflow.json#L1), [workflow.json, стр. 122](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/workflow.json#L122)
- student24 — [workflow.json, стр. 1](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L1), [workflow.json, стр. 113](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L113)

### Случай N

**10% · Есть подозрения на списывание** · [25](student25.md), [5](student5.md), [15](student15.md), [24](student24.md)

У 25 сходство Docker Compose с остальными составляет 91–93% по токенам. В основном совпадает инфраструктура n8n и PostgreSQL. У 25 иной механизм синхронизации через единый запрос WITH incoming. Связь 25 с остальными слаба.

- student25 — [docker-compose.yml, стр. 1](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/docker-compose.yml#L1), [workflow.json, стр. 112](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L112)
- student5 — [docker-compose.yml, стр. 1](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/docker-compose.yml#L1)
- student15 — [docker-compose.yml, стр. 1](https://github.com/Rinaze/IS/blob/2c7358361419bb50086555defb095bd679420266/docker-compose.yml#L1)
- student24 — [docker-compose.yml, стр. 1](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/docker-compose.yml#L1)
