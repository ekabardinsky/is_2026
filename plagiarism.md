# Сопоставление исходных кодов

[Ведомость](students.md) · 38 доступных работ · 703 пары · 30 декабря 2026 года

Проценты в колонке «Уверенность» — экспертная оценка вероятности заимствования, а не измеренная доля совпавших строк или статистическая вероятность. Совпадение исходников проверяется отдельно от вывода об авторстве. История Git и сведения о разрешённых шаблонах недоступны. Направление заимствования не определялось.

Преподаватель подтвердил плагиат в A, C и D. Все участники этих трёх групп получили итоговую 2. Остальные случаи ожидают решения. Участие в разных случаях не переносит решение с одной пары на другую.

| Случай | studentId | Уверенность | Статус |
| --- | --- | ---: | --- |
| [A](#a) | [23](student23.md), [26](student26.md), [27](student27.md) | 99% | Подтверждено преподавателем по критерию полного совпадения |
| [B](#b) | [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md) | 99% | На рассмотрении |
| [C](#c) | [5](student5.md), [24](student24.md) | 95% | Плагиат подтверждён преподавателем |
| [D](#d) | [5](student5.md), [15](student15.md) | 90% | Плагиат подтверждён преподавателем |
| [E](#e) | [1](student1.md), [40](student40.md) | 70% | На рассмотрении |
| [F](#f) | [32](student32.md), [33](student33.md) | 45% | На рассмотрении |
| [G](#g) | [6](student6.md), [7](student7.md) | 40% | На рассмотрении |
| [H](#h) | [19](student19.md), [30](student30.md) | 35% | На рассмотрении |
| [I](#i) | [18](student18.md), [29](student29.md) | 25% | На рассмотрении |
| [J](#j) | [7](student7.md), [11](student11.md) | 20% | На рассмотрении |
| [K](#k) | [39](student39.md), [1](student1.md), [40](student40.md) | 20% | На рассмотрении |
| [L](#l) | [29](student29.md), [19](student19.md), [30](student30.md) | 15% | На рассмотрении |
| [M](#m) | [28](student28.md), [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md) | 15% | На рассмотрении |
| [N](#n) | [25](student25.md), [5](student5.md), [15](student15.md), [24](student24.md) | 10% | На рассмотрении |

Сравнивались файлы по байтам и строкам, тела методов без пробельных символов, параметры и связи узлов n8n, маршруты Camel, SQL и фрагменты JavaScript. Для сравнения токенов применён SequenceMatcher с отключённым autojunk. Нормализация заменяет слова и числа общим обозначением, сохраняя основные ключевые слова и знаки. Это повышает сходство типовых решений. Файлы настроек, стандартные точки входа, примеры данных и порядок обязательных полей по отдельности основанием для двойки не служили.

В случаях B, K, L, M и N сравнивается первый указанный студент с остальными участниками строки.

## A

**99% · Подтверждено преподавателем по критерию полного совпадения** · [23](student23.md), [26](student26.md), [27](student27.md)

Все пять Java-файлов побайтно идентичны, включая оба маршрута Camel, клиент API, работу с БД и демонстрационный сервер. Совпадают также pom.xml, Dockerfile и compose.yaml. Отличия ограничены README, .env.example и у 27 ещё .gitignore.

- student23 — [Main.java, стр. 43](repos/student23/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](repos/student23/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](repos/student23/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](repos/student23/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](repos/student23/src/main/java/course/stock/DemoServer.java#L49)
- student26 — [Main.java, стр. 43](repos/student26/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](repos/student26/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](repos/student26/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](repos/student26/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](repos/student26/src/main/java/course/stock/DemoServer.java#L49)
- student27 — [Main.java, стр. 43](repos/student27/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](repos/student27/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](repos/student27/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](repos/student27/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](repos/student27/src/main/java/course/stock/DemoServer.java#L49)

## B

**99% · На рассмотрении** · [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

У 9 полностью совпадают CourseApi.java, Part.java и DemoServer.java с группой A. В Inventory.java сохранены все 135 строк исходного варианта и добавлено 70 строк. В Main.java совпадают 82 из 84 строк, включая маршруты collect и submit. У 9 добавлен restore. Итого совпадают 455 из 457 строк меньшей версии. Решение требуется только по 9.

- student9 — [Main.java, стр. 43](repos/student9/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student9/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student9/src/main/java/course/stock/Inventory.java#L128)
- student23 — [Main.java, стр. 43](repos/student23/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student23/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student23/src/main/java/course/stock/Inventory.java#L128)
- student26 — [Main.java, стр. 43](repos/student26/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student26/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student26/src/main/java/course/stock/Inventory.java#L128)
- student27 — [Main.java, стр. 43](repos/student27/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](repos/student27/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](repos/student27/src/main/java/course/stock/Inventory.java#L128)

## C

**95% · Плагиат подтверждён преподавателем** · [5](student5.md), [24](student24.md)

Один идентификатор workflow и одинаковые UUID всех 13 узлов n8n, 11 одинаковых названий. Совпадают настройки расписания и конвертации CSV. Это сильный признак общего экспорта. У 24 запрос токена перенесён, отличаются SQL и проверка неполной выгрузки.

- student5 — [workflow.json, стр. 1](repos/student5/workflow.json#L1), [workflow.json, стр. 122](repos/student5/workflow.json#L122)
- student24 — [workflow.json, стр. 1](repos/student24/workflow.json#L1), [workflow.json, стр. 113](repos/student24/workflow.json#L113)

## D

**Плагиат подтверждён преподавателем · Итог у обоих — 2** · [5](student5.md), [15](student15.md)

[Посмотреть исходный код рядом с подсветкой отличий](case-D.html)

Два блока JavaScript сохраняют почти одну структуру при переименовании переменных. Сходство сравнения CMS с БД после нормализации составляет 95%, сборки CSV — 99,5%. Без замены слов, но после удаления комментариев и пробелов, сходство по токенам составляет 78,6% и 89,1%. В обоих решениях сравниваются семь полей в одном порядке, цена и количество приводятся к Number. Два цикла одинаково обрабатывают возврат и исчезновение позиции. В обоих нет проверки полноты набора перед расчётом удалений. Совпадает порядок построения двух Map, обработки вернувшихся деталей и вычисления удалений. В Docker Compose различаются только запись имени образа n8n и четыре строки комментариев. У 15 изменения БД объединены в один узел, UUID различаются.

- student5 — [workflow.json, стр. 122](repos/student5/workflow.json#L122), [workflow.json, стр. 229](repos/student5/workflow.json#L229), [docker-compose.yml, стр. 1](repos/student5/docker-compose.yml#L1)
- student15 — [Is_ar.json, стр. 132](repos/student15/Is_ar.json#L132), [Is_ar.json, стр. 167](repos/student15/Is_ar.json#L167), [docker-compose.yml, стр. 1](repos/student15/docker-compose.yml#L1)

## E

**70% · На рассмотрении** · [1](student1.md), [40](student40.md)

Совпадает последовательность семи узлов n8n. Полностью одинаковы параметры запроса CMS, получения токена и чтения PostgreSQL. Обе реализации формируют csvData через вложенный map и join без экранирования. У 1 отдельно преобразуется цена, различаются импорт начального снимка и идентификаторы узлов.

- student1 — [Sync CMS and Send Report.json, стр. 50](repos/student1/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](repos/student40/n8n/workflow.json#L212)

## F

**45% · На рассмотрении** · [32](student32.md), [33](student33.md)

После удаления пробелов полностью совпадает тело escapeCsv длиной 127 символов. Совпадают параметры запроса CMS, оба проекта используют один тип узла SQLite. У 33 есть нормализация полей, другая таблица и проверка результата. Функция короткая и допускает типовое решение.

- student32 — [Синхронизация CMS с SQLite (Петин).json, стр. 139](repos/student32/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L139)
- student33 — [Итоговый архив деталей CMS в SQLite - Пустовалова.json, стр. 148](repos/student33/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L148)

## G

**40% · На рассмотрении** · [6](student6.md), [7](student7.md)

В ReportRoute.java есть непрерывный совпадающий фрагмент из 158 токенов, включая сборку полей CSV. Похожи выборка истории и экранирование. Отличаются работа с датой, транспорт отправки и входящий маршрут. У 7 запись через Camel SQL, у 6 через JdbcTemplate. Порядок колонок задан API.

- student6 — [ReportRoute.java, стр. 44](repos/student6/src/main/java/ru/yana/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](repos/student6/src/main/java/ru/yana/integration/ReportRoute.java#L73)
- student7 — [ReportRoute.java, стр. 44](repos/student7/src/main/java/ru/student7/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](repos/student7/src/main/java/ru/student7/integration/ReportRoute.java#L73)

## H

**35% · На рассмотрении** · [19](student19.md), [30](student30.md)

В запросе upsert совпадают 99 последовательных токенов, сходство всего запроса 98,1%. Сходство JavaScript выгрузки около 80% до нормализации. У 19 два процесса и проверка результата, у 30 один процесс с проверкой подключения. Запрос типовой для данной схемы.

- student19 — [sync-spares.json.json, стр. 63](repos/student19/workflows/sync-spares.json.json#L63), [send-report.json, стр. 27](repos/student19/workflows/send-report.json#L27)
- student30 — [Obukhova integration n8n.json, стр. 86](repos/student30/Obukhova%20integration%20n8n.json#L86), [Obukhova integration n8n.json, стр. 186](repos/student30/Obukhova%20integration%20n8n.json#L186)

## I

**25% · На рассмотрении** · [18](student18.md), [29](student29.md)

Тела escapeCsv и escapeCsvValue идентичны без пробелов, 145 символов. Оба решения обходят список полей при формировании строк. У 18 SQLite и единый процесс, у 29 PostgreSQL и два процесса. Короткий типовой алгоритм слабо указывает на заимствование.

- student18 — [Синхронизация CMS (Корниенко).json, стр. 115](repos/student18/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L115)
- student29 — [Historical Spare Parts Export.json, стр. 38](repos/student29/workflows/Historical%20Spare%20Parts%20Export.json#L38)

## J

**20% · На рассмотрении** · [7](student7.md), [11](student11.md)

В CmsSyncRoute совпадают выражение loopDoWhile с exchangeProperty.hasMore, параметр page в toD и способ увеличения страницы. Сам DSL целиком различается. У 7 есть split и Camel SQL, у 11 обновление через JdbcTemplate. Паттерн пагинации стандартный.

- student7 — [CmsSyncRoute.java, стр. 70](repos/student7/src/main/java/ru/student7/integration/CmsSyncRoute.java#L70), [CmsSyncRoute.java, стр. 154](repos/student7/src/main/java/ru/student7/integration/CmsSyncRoute.java#L154)
- student11 — [CmsSyncRoute.java, стр. 43](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L43), [CmsSyncRoute.java, стр. 134](repos/student11/src/main/java/ru/artem/integration/CmsSyncRoute.java#L134)

## K

**20% · На рассмотрении** · [39](student39.md), [1](student1.md), [40](student40.md)

У 39 та же последовательность семи типов узлов, что у 1 и 40, близко настроены поля upsert. Однако CSV формируется на Python вместо JavaScript, общих UUID нет. Оценка относится только к связи 39 с парой E.

- student39 — [integration_workflow_period2_public.json, стр. 217](repos/student39/integration_workflow_period2_public.json#L217)
- student1 — [Sync CMS and Send Report.json, стр. 50](repos/student1/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](repos/student40/n8n/workflow.json#L212)

## L

**15% · На рассмотрении** · [29](student29.md), [19](student19.md), [30](student30.md)

Запрос upsert у 29 близок к 19 и 30 по токенам на 95–97%. Сходство сосредоточено в списке колонок, параметрах и ON CONFLICT. Это предсказуемая реализация одного контракта. Связь 19 с 30 разобрана отдельно в H.

- student29 — [CMS TO Postgres.json, стр. 64](repos/student29/workflows/CMS%20TO%20Postgres.json#L64)
- student19 — [sync-spares.json.json, стр. 63](repos/student19/workflows/sync-spares.json.json#L63)
- student30 — [Obukhova integration n8n.json, стр. 86](repos/student30/Obukhova%20integration%20n8n.json#L86)

## M

**15% · На рассмотрении** · [28](student28.md), [9](student9.md), [23](student23.md), [26](student26.md), [27](student27.md)

В Spare.parse и Part.from совпадает порядок проверок quantity, вызовы text и порядок полей. У 28 дополнительно проверяются тип, статус, цена и дата, иначе устроены маршруты, хранилище и тесты. Совпадение с группой A и 9 ограничено типовым разбором данных.

- student28 — [Spare.java, стр. 14](repos/student28/src/main/java/ru/myasnikov/integration/Spare.java#L14)
- student9 — [Part.java, стр. 8](repos/student9/src/main/java/course/stock/Part.java#L8)
- student23 — [Part.java, стр. 8](repos/student23/src/main/java/course/stock/Part.java#L8)
- student26 — [Part.java, стр. 8](repos/student26/src/main/java/course/stock/Part.java#L8)
- student27 — [Part.java, стр. 8](repos/student27/src/main/java/course/stock/Part.java#L8)

## N

**10% · На рассмотрении** · [25](student25.md), [5](student5.md), [15](student15.md), [24](student24.md)

У 25 сходство Docker Compose с остальными составляет 91–93% по токенам. В основном совпадает инфраструктура n8n и PostgreSQL. У 25 иной механизм синхронизации через единый запрос WITH incoming. Связь 25 с остальными слаба.

- student25 — [docker-compose.yml, стр. 1](repos/student25/docker-compose.yml#L1), [workflow.json, стр. 112](repos/student25/workflow.json#L112)
- student5 — [docker-compose.yml, стр. 1](repos/student5/docker-compose.yml#L1)
- student15 — [docker-compose.yml, стр. 1](repos/student15/docker-compose.yml#L1)
- student24 — [docker-compose.yml, стр. 1](repos/student24/docker-compose.yml#L1)
