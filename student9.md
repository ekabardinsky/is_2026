# Егоров Вадим Антонович · student9

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/patrioooot/system-integration/tree/90e05294a7ba4443a4a6d637d01adec48b152439) · [Исходники](repos/student9/) · `90e05294a7ba`

## Как проходит синхронизация

CMS читается постранично. Inventory выполняет пакетный upsert в PostgreSQL и отдельную выборку истории. Дополнительная команда restore читает снимок, основной маршрут обращается к CMS.

## Обоснование оценки за код

В Camel объявлены direct-маршруты с процессорами. Работа с БД отдана JDBC, сетевые вызовы вынесены в CourseApi. Минус один за обход компонентов интеграции.

## Где проверить в коде

- `Main.java` — [43](repos/student9/src/main/java/course/stock/Main.java#L43) · [52](repos/student9/src/main/java/course/stock/Main.java#L52) · [61](repos/student9/src/main/java/course/stock/Main.java#L61)
- `Inventory.java` — [51](repos/student9/src/main/java/course/stock/Inventory.java#L51) · [78](repos/student9/src/main/java/course/stock/Inventory.java#L78) · [129](repos/student9/src/main/java/course/stock/Inventory.java#L129)
- `CourseApi.java` — [49](repos/student9/src/main/java/course/stock/CourseApi.java#L49) · [72](repos/student9/src/main/java/course/stock/CourseApi.java#L72)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай B

**99% · На рассмотрении** · [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

У 9 полностью совпадают CourseApi.java, Part.java и DemoServer.java с группой A. В Inventory.java сохранены все 135 строк исходного варианта и добавлено 70 строк. В Main.java совпадают 82 из 84 строк, включая маршруты collect и submit. У 9 добавлен restore. Итого совпадают 455 из 457 строк меньшей версии. Решение требуется только по 9.

- student9 — [Main.java, стр. 43](repos/student9/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student9/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student9/src/main/java/course/stock/Inventory.java#L128)
- student23 — [Main.java, стр. 43](repos/student23/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student23/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student23/src/main/java/course/stock/Inventory.java#L128)
- student26 — [Main.java, стр. 43](repos/student26/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student26/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student26/src/main/java/course/stock/Inventory.java#L128)
- student27 — [Main.java, стр. 43](repos/student27/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student27/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student27/src/main/java/course/stock/Inventory.java#L128)

### Случай M

**15% · На рассмотрении** · [28](student28.md), [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

В Spare.parse и Part.from совпадает порядок проверок quantity, вызовы text и порядок полей. У 28 дополнительно проверяются тип, статус, цена и дата, иначе устроены маршруты, хранилище и тесты. Совпадение с группой A и 9 ограничено типовым разбором данных.

- student28 — [Spare.java, стр. 14](repos/student28/src/main/java/ru/myasnikov/integration/Spare.java#L14)
- student9 — [Part.java, стр. 8](repos/student9/src/main/java/course/stock/Part.java#L8)
- student23 — [Part.java, стр. 8](repos/student23/src/main/java/course/stock/Part.java#L8)
- student26 — [Part.java, стр. 8](repos/student26/src/main/java/course/stock/Part.java#L8)
- student27 — [Part.java, стр. 8](repos/student27/src/main/java/course/stock/Part.java#L8)
