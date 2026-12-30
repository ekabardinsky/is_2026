# Ужегов Матвей Алексеевич · student37

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/Shiramary1/intergration/tree/07fc5978e76784bd11e66ab7be120e3d1bf365bd) · [Исходники](repos/student37/) · `07fc5978e767`

## Как проходит синхронизация

Два процесса n8n проверяют записи, передают пакет параметром в PostgreSQL и обновляют только полученные коды. Экспорт включает исчезнувшие детали и отклоняет пустую БД. Есть тесты дублей и повторного запуска.

## Обоснование оценки за код

Отчёт можно повторить отдельно. Для эксплуатации полезно связать экспорт с номером последней успешной загрузки, чтобы исключить отправку старой версии.

## Где проверить в коде

- `history.mjs` — [50](repos/student37/tests/history.mjs#L50) · [52](repos/student37/tests/history.mjs#L52) · [55](repos/student37/tests/history.mjs#L55)
- `workflows/CourseReport0001.json` — [Прочитать историю из PostgreSQL](repos/student37/workflows/CourseReport0001.json#L17), [Собрать CSV без заголовка](repos/student37/workflows/CourseReport0001.json#L38), [Получить токен отчётности](repos/student37/workflows/CourseReport0001.json#L51), [Отправить CSV и получить результат](repos/student37/workflows/CourseReport0001.json#L76)
- `workflows/CourseSync000001.json` — [Прочитать все страницы CMS](repos/student37/workflows/CourseSync000001.json#L17), [Проверить детали и собрать записи](repos/student37/workflows/CourseSync000001.json#L79), [Добавить и обновить детали](repos/student37/workflows/CourseSync000001.json#L92)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
