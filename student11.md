# Завьялов Артём Андреевич · student11

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/artemka-Zavyalov/integration/tree/f17d408d0085858704820034c8abb7bdf1aa9100) · [Исходники](repos/student11/) · `f17d408d0085`

## Как проходит синхронизация

Camel выполняет запросы страниц CMS, получает токен и отправляет CSV. В таблице spares используется ключ spare_code и обновление при конфликте.

## Обоснование оценки за код

Оба обращения к БД сделаны через JdbcTemplate внутри процессоров. Минус один за обход Camel SQL. При сборке строк через append также стоит проверить разделители и пустые значения.

## Где проверить в коде

- `CmsSyncRoute.java` — [59](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L59) · [87](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L87) · [101](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L101) · [142](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L142)
- `ReportRoute.java` — [44](repos/student11/src/main/java/ru/artem/integration/ReportRoute.java#L44) · [63](repos/student11/src/main/java/ru/artem/integration/ReportRoute.java#L63) · [81](repos/student11/src/main/java/ru/artem/integration/ReportRoute.java#L81) · [118](repos/student11/src/main/java/ru/artem/integration/ReportRoute.java#L118)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай J

**20% · На рассмотрении** · [7](student7.md), [11](student11.md)

В CmsSyncRoute совпадают выражение loopDoWhile с exchangeProperty.hasMore, параметр page в toD и способ увеличения страницы. Сам DSL целиком различается. У 7 есть split и Camel SQL, у 11 обновление через JdbcTemplate. Паттерн пагинации стандартный.

- student7 — [CmsSyncRoute.java, стр. 70](repos/student7/src/main/java/ru/student7/integration/CmsSyncRoute.java#L70), [CmsSyncRoute.java, стр. 154](repos/student7/src/main/java/ru/student7/integration/CmsSyncRoute.java#L154)
- student11 — [CmsSyncRoute.java, стр. 43](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L43), [CmsSyncRoute.java, стр. 134](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L134)
