# Фомин Егор Павлович · student38

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/klaviature/cms-report-integration/tree/218b67b196b57a8c3b1093793ef22fae0b20d17a) · [Исходники](repos/student38/) · `218b67b196b5`

## Как проходит синхронизация

Camel управляет страницами CMS, авторизацией, сериализацией CSV и отправкой. В Kotlin реализованы транзакционный upsert и чтение всех строк без удаления отсутствующих деталей.

## Обоснование оценки за код

Минус один за прямое использование Exposed. Маршрут вызывает SpareStorage, а upsert и selectAll выполняются вне SQL-компонента Camel.

## Где проверить в коде

- `CmsRoute.kt` — [45](repos/student38/src/main/kotlin/route/CmsRoute.kt#L45) · [103](repos/student38/src/main/kotlin/route/CmsRoute.kt#L103)
- `SparesStorage.kt` — [16](repos/student38/src/main/kotlin/persistence/SparesStorage.kt#L16) · [33](repos/student38/src/main/kotlin/persistence/SparesStorage.kt#L33)
- `ReportRoute.kt` — [29](repos/student38/src/main/kotlin/route/ReportRoute.kt#L29) · [47](repos/student38/src/main/kotlin/route/ReportRoute.kt#L47) · [76](repos/student38/src/main/kotlin/route/ReportRoute.kt#L76)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
