# Мясников Иван Сергеевич · student28

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/dydyvany11-max/warehouse-integration-student28/tree/d63d22a976a9e0896708ec268f2ef154e6ac2a52) · [Исходники](repos/student28/) · `d63d22a976a9`

## Как проходит синхронизация

Camel управляет страницами, запросом токена и отправкой результата. Store хранит снимки по запускам, блокирует параллельную запись и читает данные для экспорта. Есть интеграционные тесты.

## Обоснование оценки за код

Минус один за прямой JDBC в Store, который вызывается из persistAndExport. Код маршрута использует HTTP-компонент, но операции с PostgreSQL идут вне Camel SQL.

## Где проверить в коде

- `IntegrationRoutes.java` — [37](repos/student28/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L37) · [41](repos/student28/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L41) · [50](repos/student28/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L50) · [122](repos/student28/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L122)
- `Store.java` — [17](repos/student28/src/main/java/ru/myasnikov/integration/Store.java#L17) · [50](repos/student28/src/main/java/ru/myasnikov/integration/Store.java#L50) · [57](repos/student28/src/main/java/ru/myasnikov/integration/Store.java#L57) · [77](repos/student28/src/main/java/ru/myasnikov/integration/Store.java#L77)
- `IntegrationTest.java` — [38](repos/student28/src/test/java/ru/myasnikov/integration/IntegrationTest.java#L38) · [44](repos/student28/src/test/java/ru/myasnikov/integration/IntegrationTest.java#L44)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай M

**15% · На рассмотрении** · [28](student28.md), [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

В Spare.parse и Part.from совпадает порядок проверок quantity, вызовы text и порядок полей. У 28 дополнительно проверяются тип, статус, цена и дата, иначе устроены маршруты, хранилище и тесты. Совпадение с группой A и 9 ограничено типовым разбором данных.

- student28 — [Spare.java, стр. 14](repos/student28/src/main/java/ru/myasnikov/integration/Spare.java#L14)
- student9 — [Part.java, стр. 8](repos/student9/src/main/java/course/stock/Part.java#L8)
- student23 — [Part.java, стр. 8](repos/student23/src/main/java/course/stock/Part.java#L8)
- student26 — [Part.java, стр. 8](repos/student26/src/main/java/course/stock/Part.java#L8)
- student27 — [Part.java, стр. 8](repos/student27/src/main/java/course/stock/Part.java#L8)
