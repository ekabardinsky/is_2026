# Сопоставление исходных кодов

[Ведомость](students.md) · 39 доступных работ · 741 пара · 30 декабря 2026 года

Проценты в колонке «Уверенность» — экспертная оценка вероятности заимствования, а не измеренная доля совпавших строк или статистическая вероятность. Совпадение исходников проверяется отдельно от вывода об авторстве. Для случаев A–D дополнительно сопоставлены ранние версии семи работ на GitHub. В A и B самая ранняя версия найдена у Кирилла Мощенко. В C и D преподаватель признал Федора Медведева автором оригинала.

Преподаватель подтвердил плагиат в случаях A–E. Шесть участников получили итоговую 2. Маметову преподаватель в порядке исключения выставил 3. В случаях F–O отмечены подозрения на списывание без снижения оценки. Участие в разных случаях не переносит решение с одной пары на другую.

| Случай | studentId | Уверенность | Статус |
| --- | --- | ---: | --- |
| [A](#a) | [23](students/student23.md), [26](students/student26.md), [27](students/student27.md) | 99% | Маметов — 3. Морозов — 2. Мощенко — 4, отметка снята |
| [B](#b) | [9](students/student9.md), [23](students/student23.md), [26](students/student26.md), [27](students/student27.md) | 99% | Егоров и Морозов — 2. Маметов — 3. Мощенко — 4, отметка снята |
| [C](#c) | [5](students/student5.md), [24](students/student24.md) | 95% | Бикбаева — 2. Медведев — автор оригинала, итог 5 |
| [D](#d) | [5](students/student5.md), [15](students/student15.md) | 90% | Бикбаева и Калугина — 2. Автор оригинала — Медведев |
| [E](#e) | [1](students/student1.md), [40](students/student40.md) | 70% | Плагиат подтверждён преподавателем |
| [F](#f) | [32](students/student32.md), [33](students/student33.md) | 45% | Есть подозрения на списывание |
| [G](#g) | [6](students/student6.md), [7](students/student7.md) | 40% | Есть подозрения на списывание |
| [H](#h) | [19](students/student19.md), [30](students/student30.md) | 35% | Есть подозрения на списывание |
| [I](#i) | [18](students/student18.md), [29](students/student29.md) | 25% | Есть подозрения на списывание |
| [J](#j) | [7](students/student7.md), [11](students/student11.md) | 20% | Есть подозрения на списывание |
| [K](#k) | [39](students/student39.md), [1](students/student1.md), [40](students/student40.md) | 20% | Есть подозрения на списывание |
| [L](#l) | [29](students/student29.md), [19](students/student19.md), [30](students/student30.md) | 15% | Есть подозрения на списывание |
| [M](#m) | [28](students/student28.md), [9](students/student9.md), [23](students/student23.md), [26](students/student26.md), [27](students/student27.md) | 15% | Есть подозрения на списывание |
| [N](#n) | [25](students/student25.md), [5](students/student5.md), [15](students/student15.md), [24](students/student24.md) | 10% | Есть подозрения на списывание |
| [O](#o) | [13](students/student13.md), [32](students/student32.md) | Без оценки | Есть подозрения на списывание |

Сравнивались файлы по байтам и строкам, тела методов без пробельных символов, параметры и связи узлов n8n, маршруты Camel, SQL и фрагменты JavaScript. Для сравнения токенов применён SequenceMatcher с отключённым autojunk. Нормализация заменяет слова и числа общим обозначением, сохраняя основные ключевые слова и знаки. Это повышает сходство типовых решений. Файлы настроек, стандартные точки входа, примеры данных и порядок обязательных полей по отдельности основанием для двойки не служили.

В случаях B, K, L, M и N сравнивается первый указанный студент с остальными участниками строки.

## Координаты n8n

Сопоставлены 36 экспортов 27 студентов, всего 621 пар файлов разных авторов. Проверены точные позиции и совмещение единым сдвигом, без изменения масштаба. Отдельно сопоставлены типы, операции и направленные связи. Одинаковые координаты могут возникнуть при выравнивании. В [n8n](https://docs.n8n.io/build/keyboard-shortcuts.md) доступна команда Tidy up. По экспорту нельзя установить, как именно расставлялись узлы.

Все семь мест горизонтального ряда от (0, 0) до (1344, 0) с шагом 224 заняты хотя бы в одном процессе у 1, 5, 10, 24, 30, 33 и 40. Показательный пример случайного по смыслу совпадения — у 1 импорт первого периода и у 29 отправка отчёта занимают одинаковые пять позиций. Только начальный узел у них одного типа.

## A

**99% · Полное совпадение кода** · [23](students/student23.md), [26](students/student26.md), [27](students/student27.md)

**Самая ранняя версия в группе — у Кирилла Мощенко (student27).** В случаях A и B отметка о плагиате у него снята. Итог Мощенко — 4, Маметова — 3, Морозова — 2.

9 декабря 2026 года в 08:20 UTC в [первом коммите Мощенко](https://github.com/sshvch/stock-bridge-camel-student27/commit/ce04237d3) уже были все пять Java-файлов. В 09:21 UTC [Маметов добавил](https://github.com/Igor228717/Integracia/commit/2de07e5e9) те же пять файлов без изменений. [Морозов добавил проект](https://github.com/johncaston1k/IntegrationStudent26/commit/a46ae78f1) 16 декабря.

Первый коммит Маметова совпадает по Java-коду с версией Мощенко до [смены адреса API](https://github.com/sshvch/stock-bridge-camel-student27/commit/83bef0e18) в 08:35 UTC. Мощенко создал репозиторий на GitHub в 08:40 UTC. В обоих первых коммитах проект уже готов. По этим данным можно установить порядок коммитов, но нельзя доказать единоличное авторство или выяснить, кто кому передал код.

Все пять Java-файлов побайтно идентичны, включая оба маршрута Camel, клиент API, работу с БД и демонстрационный сервер. Совпадают также pom.xml, Dockerfile и compose.yaml. Отличия ограничены README, .env.example и у 27 ещё .gitignore.

- student23 — [Main.java, стр. 43](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/DemoServer.java#L49)
- student26 — [Main.java, стр. 43](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/DemoServer.java#L49)
- student27 — [Main.java, стр. 43](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L43), [Inventory.java, стр. 51](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Inventory.java#L51), [CourseApi.java, стр. 49](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/CourseApi.java#L49), [Part.java, стр. 8](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Part.java#L8), [DemoServer.java, стр. 49](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/DemoServer.java#L49)

## B

**99% · Совпадение исходной версии** · [9](students/student9.md), [23](students/student23.md), [26](students/student26.md), [27](students/student27.md)

**Самая ранняя версия общего кода — у Кирилла Мощенко (student27), 9 декабря.** Подробная хронология приведена в [случае A](#a). У Мощенко отметка снята, итог — 4. У Егорова и Морозова итог — 2, у Маметова — 3.

16 декабря в 15:53 UTC [Морозов добавил проект](https://github.com/johncaston1k/IntegrationStudent26/commit/a46ae78f1). В 16:54 UTC [Егоров загрузил](https://github.com/patrioooot/system-integration/commit/8970abbf8) побайтно совпадающие пять Java-файлов, Dockerfile, compose.yaml и pom.xml. [24 декабря](https://github.com/patrioooot/system-integration/commit/90e05294a) Егоров добавил восстановление данных. Ниже сопоставлены итоговые версии.

У 9 полностью совпадают CourseApi.java, Part.java и DemoServer.java с группой A. В Inventory.java сохранены все 135 строк исходного варианта и добавлено 70 строк. В Main.java совпадают 82 из 84 строк, включая маршруты collect и submit. У 9 добавлен restore. Итого совпадают 455 из 457 строк меньшей версии.

- student9 — [Main.java, стр. 43](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Inventory.java#L128)
- student23 — [Main.java, стр. 43](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Inventory.java#L128)
- student26 — [Main.java, стр. 43](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Inventory.java#L128)
- student27 — [Main.java, стр. 43](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L43), [Main.java, стр. 52](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Main.java#L52), [Inventory.java, стр. 128](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Inventory.java#L128)

## C

**95% · Решение по случаю C** · [5](students/student5.md), [24](students/student24.md)

**Оригинал принадлежит Федору Медведеву (student24).** Преподаватель пересмотрел решение по истории GitHub. Итог Медведева — 5, Бикбаевой — 2.

Версия Медведева от [4 октября](https://github.com/frontmany/Integration/commit/bf358c7b) и [первая версия Бикбаевой от 19 октября](https://github.com/nadia-bikbaeva/integration-n/commit/c3167c56) содержат два полностью идентичных блока JavaScript для синхронизации и формирования CSV. Совпадают также идентификатор процесса, `versionId` и UUID всех 13 узлов. [16 декабря](https://github.com/frontmany/Integration/commit/30a98030) Медведев переработал синхронизацию. Этим объясняются отличия в итоговых версиях.

**Расположение узлов.** У 5 и 24 совпадают 13 позиций, включая два старта в (−448, 0) и (−448, 200). На девяти позициях совпадают тип узла и операция. Особенно существенно совпадение UUID всех 13 узлов, которое нельзя объяснить шагом сетки.

Один идентификатор workflow и одинаковые UUID всех 13 узлов n8n, 11 одинаковых названий. Совпадают настройки расписания и конвертации CSV. Это сильный признак общего экспорта. У 24 запрос токена перенесён, отличаются SQL и проверка неполной выгрузки.

- student5 — [workflow.json, стр. 1](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/workflow.json#L1), [workflow.json, стр. 122](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/workflow.json#L122)
- student24 — [workflow.json, стр. 1](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L1), [workflow.json, стр. 113](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/workflow.json#L113)

## D

**Плагиат подтверждён преподавателем · Итог у обоих — 2** · [5](students/student5.md), [15](students/student15.md)

**Автор исходного кода обоих блоков JavaScript — Федор Медведев (student24).** Код из его версии от [4 октября](https://github.com/frontmany/Integration/commit/bf358c7b) сохранился у Бикбаевой без изменений. В [первой версии Калугиной от 21 ноября](https://github.com/Rinaze/IS/commit/b2cc798a) уже есть сходные блоки. По истории GitHub нельзя установить, из какого репозитория Калугина получила код.

[Посмотреть исходный код рядом с подсветкой отличий](case-D.html)

Два блока JavaScript сохраняют почти одну структуру при переименовании переменных. Сходство сравнения CMS с БД после нормализации составляет 95%, сборки CSV — 99,5%. Без замены слов, но после удаления комментариев и пробелов, сходство по токенам составляет 78,6% и 89,1%. В обоих решениях сравниваются семь полей в одном порядке, цена и количество приводятся к Number. Два цикла одинаково обрабатывают возврат и исчезновение позиции. В обоих нет проверки полноты набора перед расчётом удалений. Совпадает порядок построения двух Map, обработки вернувшихся деталей и вычисления удалений. В Docker Compose различаются только запись имени образа n8n и четыре строки комментариев. У 15 изменения БД объединены в один узел, UUID различаются.

- student5 — [workflow.json, стр. 122](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/workflow.json#L122), [workflow.json, стр. 229](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/workflow.json#L229), [docker-compose.yml, стр. 1](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/docker-compose.yml#L1)
- student15 — [Is_ar.json, стр. 132](https://github.com/Rinaze/IS/blob/2c7358361419bb50086555defb095bd679420266/Is_ar.json#L132), [Is_ar.json, стр. 167](https://github.com/Rinaze/IS/blob/2c7358361419bb50086555defb095bd679420266/Is_ar.json#L167), [docker-compose.yml, стр. 1](https://github.com/Rinaze/IS/blob/2c7358361419bb50086555defb095bd679420266/docker-compose.yml#L1)

## E

**Плагиат подтверждён преподавателем · Итог у обоих — 2** · [1](students/student1.md), [40](students/student40.md)

**Расположение узлов.** У 1 и 40 все семь узлов стоят на одной линии при Y = 0. Координаты X равны 0, 224, 448, 672, 896, 1120 и 1344. Совпали типы узлов, операции и шесть связей. Эти же семь мест заняты и в отдельных процессах 5, 10, 24, 30 и 33, но там состав или назначение узлов отличается.

Среди 36 экспортов n8n из 27 работ одинаковая последовательность семи узлов есть у 1, 39 и 40. У 39 CSV собирается на Python. Только у 1 и 40 в JavaScript одновременно встречаются `csvData` и `json[key]`. В обоих случаях поле с разделителем или переносом строки может нарушить структуру CSV.

| Этап | Сопоставление | Агаев | Хамраев |
|---|---|---|---|
| Запрос CMS | Равны все 9 значений параметров, включая Basic Auth, размер страницы 10 и завершение на пустом массиве. | [L109](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L109) | [L6](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L6) |
| Запись в БД | Одинаковые восемь выражений и ключ spare_code. Отличаются метаданные схемы и версии узла PostgreSQL. | [L150](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L150) | [L47](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L47) |
| Чтение БД | Оба выбирают все строки public.spares один раз. Параметры совпадают полностью. | [L17](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L17) | [L179](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L179) |
| Сборка CSV | Одинаковое вложенное преобразование строк и полей. Отличается обработка цены. | [L50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50) | [L212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212) |
| Токен | Равны все параметры запроса к /auth/token. У 40 узел назван POST /auth/login. | [L64](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L64) | [L226](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L226) |
| Отправка | В параметрах отличается только имя узла, из которого берётся csvData. | [L82](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L82) | [L244](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L244) |

**Агаев**

```javascript
const csvData = $input
  .all()
  .map(({ json }) =>
    fields
      .map((key) => {
        if (key === 'price' && json[key] !== null) {
          return String(Number(json[key]));
        }
        return json[key] ?? '';
      })
      .join(';')
  )
  .join('\n');

return [{ json: { csvData } }];
```

**Хамраев**

```javascript
const csvData = $input
  .all()
  .map(({ json }) => FIELDS.map((key) => json[key] ?? '').join(';'))
  .join('\n');

return [{ json: { csvData } }];
```

У Агаева цена хранится как `NUMERIC(10, 2)`, перед отправкой она проходит через `String(Number(...))`. У Хамраева цена хранится как `VARCHAR(50)` и передаётся без преобразования. Первый период у Агаева загружает отдельный процесс n8n, у Хамраева — скрипт PostgreSQL с `jsonb_to_recordset`. Общих UUID узлов нет.

В случае E преподаватель учёл совпадение позиций и связей, одинаковые параметры трёх узлов и сходный JavaScript. Порядок полей обусловлен заданием, а часть настроек создаёт n8n. По этим материалам нельзя установить источник совпадения.

- student1 — [Sync CMS and Send Report.json, стр. 50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212)

## F

**45% · Есть подозрения на списывание** · [32](students/student32.md), [33](students/student33.md)

После удаления пробелов полностью совпадает тело escapeCsv длиной 127 символов. Совпадают параметры запроса CMS, оба проекта используют один тип узла SQLite. У 33 есть нормализация полей, другая таблица и проверка результата. Функция короткая и допускает типовое решение.

- student32 — [Синхронизация CMS с SQLite (Петин).json, стр. 139](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L139)
- student33 — [Итоговый архив деталей CMS в SQLite - Пустовалова.json, стр. 148](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L148)

## G

**40% · Есть подозрения на списывание** · [6](students/student6.md), [7](students/student7.md)

В ReportRoute.java есть непрерывный совпадающий фрагмент из 158 токенов, включая сборку полей CSV. Похожи выборка истории и экранирование. Отличаются работа с датой, транспорт отправки и входящий маршрут. У 7 запись через Camel SQL, у 6 через JdbcTemplate. Порядок колонок задан API.

- student6 — [ReportRoute.java, стр. 44](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](https://github.com/miwens/integration/blob/647a621184865edc2c9bef798052ba9dfcc86512/src/main/java/ru/yana/integration/ReportRoute.java#L73)
- student7 — [ReportRoute.java, стр. 44](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L44), [ReportRoute.java, стр. 73](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/ReportRoute.java#L73)

## H

**35% · Есть подозрения на списывание** · [19](students/student19.md), [30](students/student30.md)

**Расположение узлов.** Четыре связанных шага отчёта у 19 и 30 совмещаются при сдвиге на 672 по X. Это выборка, сборка CSV, получение токена и отправка. У 19 есть дополнительная проверка результата, у 30 совмещены загрузка и отправка.

В запросе upsert совпадают 99 последовательных токенов, сходство всего запроса 98,1%. Сходство JavaScript выгрузки около 80% до нормализации. У 19 два процесса и проверка результата, у 30 один процесс с проверкой подключения. Запрос типовой для данной схемы.

- student19 — [sync-spares.json.json, стр. 63](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L63), [send-report.json, стр. 27](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/send-report.json#L27)
- student30 — [Obukhova integration n8n.json, стр. 86](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L86), [Obukhova integration n8n.json, стр. 186](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L186)

## I

**25% · Есть подозрения на списывание** · [18](students/student18.md), [29](students/student29.md)

Тела escapeCsv и escapeCsvValue идентичны без пробелов, 145 символов. Оба решения обходят список полей при формировании строк. У 18 SQLite и единый процесс, у 29 PostgreSQL и два процесса. Короткий типовой алгоритм слабо указывает на заимствование.

- student18 — [Синхронизация CMS (Корниенко).json, стр. 115](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L115)
- student29 — [Historical Spare Parts Export.json, стр. 38](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/Historical%20Spare%20Parts%20Export.json#L38)

## J

**20% · Есть подозрения на списывание** · [7](students/student7.md), [11](students/student11.md)

В CmsSyncRoute совпадают выражение loopDoWhile с exchangeProperty.hasMore, параметр page в toD и способ увеличения страницы. Сам DSL целиком различается. У 7 есть split и Camel SQL, у 11 обновление через JdbcTemplate. Паттерн пагинации стандартный.

- student7 — [CmsSyncRoute.java, стр. 70](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/CmsSyncRoute.java#L70), [CmsSyncRoute.java, стр. 154](https://github.com/llisitss/integration/blob/603eb33db021c7a1508f79ed4e0db29df113bc9a/src/main/java/ru/student7/integration/CmsSyncRoute.java#L154)
- student11 — [CmsSyncRoute.java, стр. 43](https://github.com/artemka-Zavyalov/integration/blob/f17d408d0085858704820034c8abb7bdf1aa9100/src/main/java/ru/artem/integration/CmsSyncRoute.java#L43), [CmsSyncRoute.java, стр. 134](https://github.com/artemka-Zavyalov/integration/blob/f17d408d0085858704820034c8abb7bdf1aa9100/src/main/java/ru/artem/integration/CmsSyncRoute.java#L134)

## K

**20% · Есть подозрения на списывание** · [39](students/student39.md), [1](students/student1.md), [40](students/student40.md)

**Расположение узлов.** Если сдвинуть процесс 39 на 528 вправо и 32 вниз, все семь узлов и шесть связей совместятся с 1 и 40 по расположению и типу. Внутри узла Code у 39 Python, у 1 и 40 JavaScript. Совпадение линейной раскладки не означает совпадения программ.

**Сопоставление кода.** У 39 нет общих UUID узлов и побайтно одинаковых непустых файлов с 1 или 40. Одинаковая привязка восьми полей к БД встречается также у 21 и 34. У 39 таблица historical_spares и целочисленная цена. Python-функция escape_csv экранирует кавычки, разделители и переносы строк. У 1 и 40 JavaScript соединяет поля без такой обработки. Совпадение схемы процесса не подтверждает идентичность кода.

У 39 та же последовательность семи типов узлов, что у 1 и 40, близко настроены поля upsert. Однако CSV формируется на Python вместо JavaScript, общих UUID нет. Оценка относится только к связи 39 с парой E.

- student39 — [integration_workflow_period2_public.json, стр. 217](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L217)
- student1 — [Sync CMS and Send Report.json, стр. 50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212)

## L

**15% · Есть подозрения на списывание** · [29](students/student29.md), [19](students/student19.md), [30](students/student30.md)

**Расположение узлов.** У 19 и 29 в обоих процессах совпали все восемь позиций работы 29 вместе с типами узлов и связями. В загрузке это три узла на X = 0, 224, 448. В отчёте это пять узлов на X = 0, 224, 448, 672, 896. Везде Y = 0. У 19 есть шестой шаг проверки результата. Оба используют транзакционный режим записи, но различаются настройки пагинации, обработка пустой БД и завершающий перенос строки CSV. У 30 четыре шага отчёта совпадают с 29 только после сдвига на 672 по X.

**Сопоставление кода.** При сравнении без пробелов в SQL-запросе записи совпали 96 токенов из 104 у 19 и 98 у 29 (95,0% по SequenceMatcher), из них 93 подряд. Список параметров совпадает и у 30. У 19 дополнительно обновляется last_seen_at и возвращается spare_code. В SELECT сходство 86,3%, в JavaScript выгрузки — 70,9%. У 29 есть проверка пустой выборки и завершающий перевод строки. Идентичных непустых файлов и общих UUID узлов у 19 и 29 не обнаружено.

Запрос upsert у 29 близок к 19 и 30 по токенам на 95–97%. Сходство сосредоточено в списке колонок, параметрах и ON CONFLICT. Это предсказуемая реализация одного контракта. Связь 19 с 30 разобрана отдельно в H.

- student29 — [CMS TO Postgres.json, стр. 64](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/CMS%20TO%20Postgres.json#L64)
- student19 — [sync-spares.json.json, стр. 63](https://github.com/extrickgirl/integration/blob/17d13e1720e1b012576de714894fdbcb52ab72bd/workflows/sync-spares.json.json#L63)
- student30 — [Obukhova integration n8n.json, стр. 86](https://github.com/kklisssy/integration-obukhova/blob/41289719ac214b1de21f1315f87c67ae35ff54bf/Obukhova%20integration%20n8n.json#L86)

## M

**15% · Есть подозрения на списывание** · [28](students/student28.md), [9](students/student9.md), [23](students/student23.md), [26](students/student26.md), [27](students/student27.md)

В Spare.parse и Part.from совпадает порядок проверок quantity, вызовы text и порядок полей. У 28 дополнительно проверяются тип, статус, цена и дата, иначе устроены маршруты, хранилище и тесты. Совпадение с группой A и 9 ограничено типовым разбором данных.

- student28 — [Spare.java, стр. 14](https://github.com/dydyvany11-max/warehouse-integration-student28/blob/d63d22a976a9e0896708ec268f2ef154e6ac2a52/src/main/java/ru/myasnikov/integration/Spare.java#L14)
- student9 — [Part.java, стр. 8](https://github.com/patrioooot/system-integration/blob/90e05294a7ba4443a4a6d637d01adec48b152439/src/main/java/course/stock/Part.java#L8)
- student23 — [Part.java, стр. 8](https://github.com/Igor228717/Integracia/blob/d67acf3b9ec6d1a1d8b4d6345c93fa5cde50b782/src/main/java/course/stock/Part.java#L8)
- student26 — [Part.java, стр. 8](https://github.com/johncaston1k/IntegrationStudent26/blob/51fd228b521e5eedd8cb08c0e05504727cf9e75d/src/main/java/course/stock/Part.java#L8)
- student27 — [Part.java, стр. 8](https://github.com/sshvch/stock-bridge-camel-student27/blob/c6a0da4d9a0a8e2c6e5eec56d2dd8dfdbc22e3a6/src/main/java/course/stock/Part.java#L8)

## N

**10% · Есть подозрения на списывание** · [25](students/student25.md), [5](students/student5.md), [15](students/student15.md), [24](students/student24.md)

У 25 сходство Docker Compose с остальными составляет 91–93% по токенам. В основном совпадает инфраструктура n8n и PostgreSQL. У 25 иной механизм синхронизации через единый запрос WITH incoming. Связь 25 с остальными слаба.

- student25 — [docker-compose.yml, стр. 1](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/docker-compose.yml#L1), [workflow.json, стр. 112](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L112)
- student5 — [docker-compose.yml, стр. 1](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/docker-compose.yml#L1)
- student15 — [docker-compose.yml, стр. 1](https://github.com/Rinaze/IS/blob/2c7358361419bb50086555defb095bd679420266/docker-compose.yml#L1)
- student24 — [docker-compose.yml, стр. 1](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/docker-compose.yml#L1)

## O

[Ильин](students/student13.md) · [Петин](students/student32.md)

**Сходство требует уточнения · Без снижения оценки**

У Ильина и Петина совпадают пять из восьми названий узлов, включая стандартное название запуска. Семь последних позиций совмещаются сдвигом на 48 по X и 16 по Y из схемы Петина в схему Ильина. В параметрах запроса CMS и отправки отчёта различаются только адреса. В обоих процессах отчёт берётся из узла «Формирование CSV-файла».

Общих UUID узлов и идентичных файлов нет. Ильин использует PostgreSQL и собственную функцию getVal для поиска полей, Петин — SQLite и фиксированный список колонок. Сходство JavaScript по токенам составляет около 40%. Возможен общий пример. Для уточнения стоит попросить объяснить выбор имён полей и показать обновление ранее загруженной детали. Заимствование не установлено.
