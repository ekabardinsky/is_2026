# Егоров Вадим Антонович · student9

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 2**

[Версия на GitHub](https://github.com/patrioooot/system-integration/tree/90e05294a7ba4443a4a6d637d01adec48b152439) · `90e05294a7ba`

По решению преподавателя за подтверждённый плагиат в случае B выставлена итоговая 2. Оценки API и кода сохранены.

## Как проходит синхронизация

CMS читается постранично. Inventory выполняет пакетный upsert в PostgreSQL и отдельную выборку истории. Дополнительная команда restore читает снимок, основной маршрут обращается к CMS.

## Обоснование оценки за код

В Camel объявлены direct-маршруты с процессорами. Работа с БД отдана JDBC, сетевые вызовы вынесены в CourseApi. Минус один за обход компонентов интеграции.

## Где проверить в коде

- `Main.java` — [43](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Main.java#L43) · [52](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Main.java#L52) · [61](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Main.java#L61)
- `Inventory.java` — [51](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Inventory.java#L51) · [78](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Inventory.java#L78) · [129](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Inventory.java#L129)
- `CourseApi.java` — [49](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/CourseApi.java#L49) · [72](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/CourseApi.java#L72)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай B

**99% · Совпадение исходной версии** · [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

**Самая ранняя версия общего кода — у Кирилла Мощенко (student27), 9 декабря.** Подробная хронология приведена в [случае A](../plagiarism.md#a). У Мощенко отметка снята, итог — 4. У Егорова и Морозова итог — 2, у Маметова — 3.

16 декабря в 15:53 UTC [Морозов добавил проект](https://github.com/johncaston1k/IntegrationStudent26/commit/a46ae78f1). В 16:54 UTC [Егоров загрузил](https://github.com/patrioooot/system-integration/commit/8970abbf8) побайтно совпадающие пять Java-файлов, Dockerfile, compose.yaml и pom.xml. [24 декабря](https://github.com/patrioooot/system-integration/commit/90e05294a) Егоров добавил восстановление данных. Ниже сопоставлены итоговые версии.

У 9 полностью совпадают CourseApi.java, Part.java и DemoServer.java с группой A. В Inventory.java сохранены все 135 строк исходного варианта и добавлено 70 строк. В Main.java совпадают 82 из 84 строк, включая маршруты collect и submit. У 9 добавлен restore. Итого совпадают 455 из 457 строк меньшей версии.

- student9 — [Main.java, стр. 43](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Inventory.java#L128)
- student23 — [Main.java, стр. 43](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Inventory.java#L128)
- student26 — [Main.java, стр. 43](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Inventory.java#L128)
- student27 — [Main.java, стр. 43](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Inventory.java#L128)

### Случай M

**15% · Есть подозрения на списывание** · [28](student28.md), [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

В Spare.parse и Part.from совпадает порядок проверок quantity, вызовы text и порядок полей. У 28 дополнительно проверяются тип, статус, цена и дата, иначе устроены маршруты, хранилище и тесты. Совпадение с группой A и 9 ограничено типовым разбором данных.

- student28 — [Spare.java, стр. 14](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Spare.java#L14)
- student9 — [Part.java, стр. 8](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Part.java#L8)
- student23 — [Part.java, стр. 8](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Part.java#L8)
- student26 — [Part.java, стр. 8](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Part.java#L8)
- student27 — [Part.java, стр. 8](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Part.java#L8)
