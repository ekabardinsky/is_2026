# Бушмакина Римма Михайловна · student7

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/llisitss/integration/tree/603eb33db021c7a1508f79ed4e0db29df113bc9a) · `603eb33db021`

## Как проходит синхронизация

Входящий маршрут использует динамический HTTP endpoint, split и Camel SQL для upsert и отметки неактивных деталей. Отчёт включает всю историю.

## Обоснование оценки за код

В ReportRoute выборка выполняется через jdbcTemplate.queryForList. За обход SQL-компонента на втором потоке снят один балл. Отправка через toD реализована в Camel.

## Где проверить в коде

- `CmsSyncRoute.java` — [81](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/CmsSyncRoute.java#L81) · [130](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/CmsSyncRoute.java#L130) · [168](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/CmsSyncRoute.java#L168)
- `ReportRoute.java` — [61](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L61) · [73](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L73) · [94](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L94)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай G

**40% · Есть подозрения на списывание** · [6](student6.md), [7](student7.md)

В ReportRoute.java есть непрерывный совпадающий фрагмент из 158 токенов, включая сборку полей CSV. Похожи выборка истории и экранирование. Отличаются работа с датой, транспорт отправки и входящий маршрут. У 7 запись через Camel SQL, у 6 через JdbcTemplate. Порядок колонок задан API.

- student6 — [ReportRoute.java, стр. 44](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L73)
- student7 — [ReportRoute.java, стр. 44](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L73)

### Случай J

**20% · Есть подозрения на списывание** · [7](student7.md), [11](student11.md)

В CmsSyncRoute совпадают выражение loopDoWhile с exchangeProperty.hasMore, параметр page в toD и способ увеличения страницы. Сам DSL целиком различается. У 7 есть split и Camel SQL, у 11 обновление через JdbcTemplate. Паттерн пагинации стандартный.

- student7 — [CmsSyncRoute.java, стр. 70](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/CmsSyncRoute.java#L70), [CmsSyncRoute.java, стр. 154](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/CmsSyncRoute.java#L154)
- student11 — [CmsSyncRoute.java, стр. 43](https://github.com/artemka-Zavyalov/integration/blob/f17d408d0085858704820034c8abb7bdf1aa9100/src/main/java/ru/artem/integration/CmsSyncRoute.java#L43), [CmsSyncRoute.java, стр. 134](https://github.com/artemka-Zavyalov/integration/blob/f17d408d0085858704820034c8abb7bdf1aa9100/src/main/java/ru/artem/integration/CmsSyncRoute.java#L134)
