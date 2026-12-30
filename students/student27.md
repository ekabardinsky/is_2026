# Мощенко Кирилл Александрович · student27

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/sshvch/stock-bridge-camel-student27/tree/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6) · `c6a0da4d9a0a`

**Вероятный оригинал** · [A](../plagiarism.md#a), [B](../plagiarism.md#b)

У Кирилла Мощенко найден самый ранний коммит с кодом, который встречается также в работах Маметова, Морозова и Егорова. История Git не показывает, как код попал в другие работы. Отметка о плагиате у Мощенко снята.

## Как проходит синхронизация

Приложение получает страницы CMS через CourseApi, сохраняет каталог в PostgreSQL и формирует CSV после чтения таблицы. При повторной отправке данные читаются заново.

## Обоснование оценки за код

Минус один за обход Camel. Пакетная запись и выборка реализованы через prepareStatement, а маршрут ограничен вызовом обработчика Java.

## Где проверить в коде

- `Main.java` — [43](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L43) · [52](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L52)
- `Inventory.java` — [27](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Inventory.java#L27) · [63](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Inventory.java#L63) · [78](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Inventory.java#L78)
- `CourseApi.java` — [49](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/CourseApi.java#L49) · [72](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/CourseApi.java#L72)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай A

**99% · Полное совпадение кода** · [23](student23.md), [26](student26.md), [27](student27.md)

**Самая ранняя версия в группе — у Кирилла Мощенко (student27).** В случаях A и B отметка о плагиате у него снята. Итог Мощенко — 4, Маметова — 3, Морозова — 2.

9 декабря 2026 года в 08:20 UTC в [первом коммите Мощенко](https://github.com/sshvch/stock-bridge-camel-student27/commit/ce04237d3) уже были все пять Java-файлов. В 09:21 UTC [Маметов добавил](https://github.com/Igor228717/Integracia/commit/2de07e5e9) те же пять файлов без изменений. [Морозов добавил проект](https://github.com/johncaston1k/IntegrationStudent26/commit/a46ae78f1) 16 декабря.

Первый коммит Маметова совпадает по Java-коду с версией Мощенко до [смены адреса API](https://github.com/sshvch/stock-bridge-camel-student27/commit/83bef0e18) в 08:35 UTC. Мощенко создал репозиторий на GitHub в 08:40 UTC. В обоих первых коммитах проект уже готов. По этим данным можно установить порядок коммитов, но нельзя доказать единоличное авторство или выяснить, кто кому передал код.

Все пять Java-файлов побайтно идентичны, включая оба маршрута Camel, клиент API, работу с БД и демонстрационный сервер. Совпадают также pom.xml, Dockerfile и compose.yaml. Отличия ограничены README, .env.example и у 27 ещё .gitignore.

- student23 — [Main.java, стр. 43](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/DemoServer.java#L49)
- student26 — [Main.java, стр. 43](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/DemoServer.java#L49)
- student27 — [Main.java, стр. 43](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/DemoServer.java#L49)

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

**Случай M касается сходства работы Мясникова с группой. У Мощенко плагиат не выявлен.** · [28](student28.md), [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

В Spare.parse и Part.from совпадает порядок проверок quantity, вызовы text и порядок полей. У 28 дополнительно проверяются тип, статус, цена и дата, иначе устроены маршруты, хранилище и тесты. Совпадение с группой A и 9 ограничено типовым разбором данных.

- student28 — [Spare.java, стр. 14](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Spare.java#L14)
- student9 — [Part.java, стр. 8](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Part.java#L8)
- student23 — [Part.java, стр. 8](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Part.java#L8)
- student26 — [Part.java, стр. 8](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Part.java#L8)
- student27 — [Part.java, стр. 8](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Part.java#L8)
