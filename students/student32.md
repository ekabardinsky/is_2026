# Петин Роман Денисович · student32

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/Romaskaa/SystemIntegration_Petin/tree/d92bd98e3917ebab941ae6b579ee55353ae9b23d) · `d92bd98e3917`

## Как проходит синхронизация

Workflow создаёт таблицу при первом запуске, получает страницы CMS, выполняет upsert по spareCode и читает весь набор SQLite один раз. В приложенной таблице spares проверено 100 строк.

## Обоснование оценки за код

Экранирование CSV и отправка с токеном реализованы. Для воспроизводимости полезно проверить один сценарий с пустой БД и повторным поступлением ранее исчезнувшей детали.

## Где проверить в коде

- `Синхронизация CMS с SQLite (Петин).json` — [Инициализация базы данных](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L15), [Получить детали CMS](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L36), [Сохранение деталей в SQLite](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L84), [Получение всей истории из SQLite](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L110), [Формирование CSV-файла](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L137), [Получение токена](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L150), [Отправка CSV в Report API](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L182)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай F

**45% · Есть подозрения на списывание** · [32](student32.md), [33](student33.md)

После удаления пробелов полностью совпадает тело escapeCsv длиной 127 символов. Совпадают параметры запроса CMS, оба проекта используют один тип узла SQLite. У 33 есть нормализация полей, другая таблица и проверка результата. Функция короткая и допускает типовое решение.

- student32 — [Синхронизация CMS с SQLite (Петин).json, стр. 139](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L139)
- student33 — [Итоговый архив деталей CMS в SQLite - Пустовалова.json, стр. 148](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L148)

### Случай O

[Сравнение с Ильиным](../plagiarism.md#o) · [student13](student13.md)

**Сходство требует уточнения · Без снижения оценки**

У Ильина и Петина совпадают пять из восьми названий узлов, включая стандартное название запуска. Семь последних позиций совмещаются сдвигом на 48 по X и 16 по Y из схемы Петина в схему Ильина. В параметрах запроса CMS и отправки отчёта различаются только адреса. В обоих процессах отчёт берётся из узла «Формирование CSV-файла».

Общих UUID узлов и идентичных файлов нет. Ильин использует PostgreSQL и собственную функцию getVal для поиска полей, Петин — SQLite и фиксированный список колонок. Сходство JavaScript по токенам составляет около 40%. Возможен общий пример. Для уточнения стоит попросить объяснить выбор имён полей и показать обновление ранее загруженной детали. Заимствование не установлено.
