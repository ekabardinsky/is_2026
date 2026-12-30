# Ильин Вячеслав Олегович · student13

[Ведомость](../students.md) · [Критерии](../students.md#критерии) · [Все этапы](../integration-check.md)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/IlinSlavik/Integration-Ilin/tree/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c) · `dee86d5a9b31`

## Как проходит синхронизация

В [сценарии n8n](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B9.jpg) восемь связанных узлов. Все шесть этапов реализованы.

| Этап | Что проверено |
| --- | --- |
| [Получение CMS](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20PostgreSQL%20%28%D0%98%D0%BB%D1%8C%D0%B8%D0%BD%29.json#L17) | Basic Auth, страницы по 10 записей, номер страницы задаёт $pageCount. |
| [Запись](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20PostgreSQL%20%28%D0%98%D0%BB%D1%8C%D0%B8%D0%BD%29.json#L163) | PostgreSQL создаёт таблицу с первичным ключом spareCode. INSERT с ON CONFLICT обновляет существующие записи. |
| [Чтение истории](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20PostgreSQL%20%28%D0%98%D0%BB%D1%8C%D0%B8%D0%BD%29.json#L186) | SELECT читает всю таблицу, включая детали, исчезнувшие из CMS. |
| [Подготовка CSV](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20PostgreSQL%20%28%D0%98%D0%BB%D1%8C%D0%B8%D0%BD%29.json#L65) | Восемь полей, разделитель `;`, обработка кавычек и переносов строк. |
| [Получение токена](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20PostgreSQL%20%28%D0%98%D0%BB%D1%8C%D0%B8%D0%BD%29.json#L79) | POST /auth/token выполняется после формирования CSV. |
| [Отправка](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20PostgreSQL%20%28%D0%98%D0%BB%D1%8C%D0%B8%D0%BD%29.json#L114) | POST /report/csv передаёт CSV с полученным Bearer-токеном. |

В [резервной копии](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/spares_backup.sql) проверено 50 строк с уникальными кодами и восемью полями. На снимках n8n за [первый период](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%A0%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82.jpg) указано 50 из 50 верных записей, за [второй период](https://github.com/IlinSlavik/Integration-Ilin/blob/dee86d5a9b31f952a64a98f5ef48cc02164bbf1c/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82.jpg) — 100 из 100. Это согласуется с ранее полученной оценкой API. Повторная отправка не выполнялась.

## Обоснование оценки за код

Снят один балл за хранение пароля в экспортированном процессе. Перенесите учётные данные в хранилище Credentials n8n и исключите их из экспорта. Если опубликован действующий пароль, смените его. Проверка не включала использование этих данных.

Рабочие данные поступают из CMS и PostgreSQL. Подмены отчёта фиксированным набором деталей и обхода интеграционных узлов не обнаружено.

## Сходство с другими работами

### Случай O

[Сравнение с Петином](../plagiarism.md#o) · [student32](student32.md)

**Сходство требует уточнения · Без снижения оценки**

У Ильина и Петина совпадают пять из восьми названий узлов, включая стандартное название запуска. Семь последних позиций совмещаются сдвигом на 48 по X и 16 по Y из схемы Петина в схему Ильина. В параметрах запроса CMS и отправки отчёта различаются только адреса. В обоих процессах отчёт берётся из узла «Формирование CSV-файла».

Общих UUID узлов и идентичных файлов нет. Ильин использует PostgreSQL и собственную функцию getVal для поиска полей, Петин — SQLite и фиксированный список колонок. Сходство JavaScript по токенам составляет около 40%. Возможен общий пример. Для уточнения стоит попросить объяснить выбор имён полей и показать обновление ранее загруженной детали. Заимствование не установлено.

У student30 также восемь узлов тех же типов в том же порядке. Первый SQL-запрос проверяет подключение, у Ильина он создаёт таблицу. Сходство JavaScript около 28%. Общей структуры недостаточно для вывода о заимствовании.
