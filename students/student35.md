# Репин Даниил Юрьевич · student35

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/great-yhwh/integration_system_23_01_redan/tree/153da7012901d683e3dbb625001043017d756b80) · `153da7012901`

## Как проходит синхронизация

Camel связывает синхронизацию и отправку. SyncProcessor сохраняет новые и изменённые детали, а ReportRoute читает все записи и передаёт подготовленный CSV через компонент HTTP. Есть тесты маршрутов.

## Обоснование оценки за код

Минус один за работу с БД через Spring Data. Вызовы save и findAll заменяют компонент доступа к данным Camel. Запросы страниц CMS также реализованы отдельным клиентом.

## Где проверить в коде

- `PartRepository.java` — [17](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/repository/PartRepository.java#L17)
- `CmsSyncRoute.java` — [53](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/routes/CmsSyncRoute.java#L53) · [63](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/routes/CmsSyncRoute.java#L63)
- `SyncProcessor.java` — [54](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/processor/SyncProcessor.java#L54) · [59](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/processor/SyncProcessor.java#L59) · [93](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/processor/SyncProcessor.java#L93)
- `ReportRoute.java` — [97](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/routes/ReportRoute.java#L97) · [111](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/routes/ReportRoute.java#L111)
- `CmsClient.java` — [65](https://github.com/great-yhwh/integration_system_23_01_redan/blob/153da7012901d683e3dbb625001043017d756b80/src/main/java/ru/student35/sync/service/CmsClient.java#L65)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
