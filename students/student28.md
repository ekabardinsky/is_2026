# Мясников Иван Сергеевич · student28

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/dydyvany11-max/warehouse-integration-student28/tree/d63d22a976a9e0896708ec268f2ef154e6ac2a52) · `d63d22a976a9`

## Как проходит синхронизация

Camel управляет страницами, запросом токена и отправкой результата. Store хранит снимки по запускам, блокирует параллельную запись и читает данные для экспорта. Есть интеграционные тесты.

## Обоснование оценки за код

Минус один за прямой JDBC в Store, который вызывается из persistAndExport. Код маршрута использует HTTP-компонент, но операции с PostgreSQL идут вне Camel SQL.

## Где проверить в коде

- `IntegrationRoutes.java` — [37](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L37) · [41](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L41) · [50](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L50) · [122](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/IntegrationRoutes.java#L122)
- `Store.java` — [17](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Store.java#L17) · [50](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Store.java#L50) · [57](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Store.java#L57) · [77](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Store.java#L77)
- `IntegrationTest.java` — [38](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/test/java/ru/myasnikov/integration/IntegrationTest.java#L38) · [44](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/test/java/ru/myasnikov/integration/IntegrationTest.java#L44)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай M

**15% · Есть подозрения на списывание** · [28](student28.md), [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

В Spare.parse и Part.from совпадает порядок проверок quantity, вызовы text и порядок полей. У 28 дополнительно проверяются тип, статус, цена и дата, иначе устроены маршруты, хранилище и тесты. Совпадение с группой A и 9 ограничено типовым разбором данных.

- student28 — [Spare.java, стр. 14](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Spare.java#L14)
- student9 — [Part.java, стр. 8](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Part.java#L8)
- student23 — [Part.java, стр. 8](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Part.java#L8)
- student26 — [Part.java, стр. 8](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Part.java#L8)
- student27 — [Part.java, стр. 8](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Part.java#L8)
