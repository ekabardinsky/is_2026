# Бровкина Яна Викторовна · student6

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/miwens/integration/tree/647a621184865edc2c9bef798052ba9dfcc86512) · `647a62118486`

## Как проходит синхронизация

Синхронизация обходит страницы, обновляет spares_history по уникальному коду и архивирует пропавшие позиции. Отчёт читает всю таблицу и экранирует значения.

## Обоснование оценки за код

Camel запускает обработчики по Quartz. Запись и чтение выполняются JdbcTemplate, отправка CSV реализована через Java HTTP. Минус один за обход компонентов Camel SQL и HTTP.

## Где проверить в коде

- `CmsSyncRoute.java` — [37](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/CmsSyncRoute.java#L37) · [52](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/CmsSyncRoute.java#L52) · [108](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/CmsSyncRoute.java#L108) · [136](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/CmsSyncRoute.java#L136)
- `ReportRoute.java` — [33](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L33) · [44](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L44) · [66](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L66)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай G

**40% · Есть подозрения на списывание** · [6](student6.md), [7](student7.md)

В ReportRoute.java есть непрерывный совпадающий фрагмент из 158 токенов, включая сборку полей CSV. Похожи выборка истории и экранирование. Отличаются работа с датой, транспорт отправки и входящий маршрут. У 7 запись через Camel SQL, у 6 через JdbcTemplate. Порядок колонок задан API.

- student6 — [ReportRoute.java, стр. 44](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L73)
- student7 — [ReportRoute.java, стр. 44](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L73)
