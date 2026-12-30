# Корниенко Ксения Романовна · student18

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/kseniakornienko/cms-spares-integration/tree/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a) · `1eaf54ee4c9f`

## Как проходит синхронизация

n8n получает страницы CMS, обновляет SQLite по spareCode и один раз читает все строки. В приложенной БД spares проверено 100 записей. Отчёт экранирует поля, получает токен и отправляется через HTTP.

## Обоснование оценки за код

Оба потока прослеживаются до штатных узлов. Для запуска с пустого каталога полезно добавить создание таблицы в процесс и зафиксировать версию экспериментального SQLite-узла.

## Где проверить в коде

- `Синхронизация CMS (Корниенко).json` — [Получение деталей из CMS](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L15), [Сохранение деталей в SQLite](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L59), [Получение истории из SQLite](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L86), [Формирование CSV](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L113), [Получение токена Report API](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L126), [Отправка CSV-отчёта](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L144)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай I

**25% · Есть подозрения на списывание** · [18](student18.md), [29](student29.md)

Тела escapeCsv и escapeCsvValue идентичны без пробелов, 145 символов. Оба решения обходят список полей при формировании строк. У 18 SQLite и единый процесс, у 29 PostgreSQL и два процесса. Короткий типовой алгоритм слабо указывает на заимствование.

- student18 — [Синхронизация CMS (Корниенко).json, стр. 115](https://github.com/kseniakornienko/cms-spares-integration/blob/1eaf54ee4c9f4d153b29cb8d847800addf26ca7a/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%28%D0%9A%D0%BE%D1%80%D0%BD%D0%B8%D0%B5%D0%BD%D0%BA%D0%BE%29.json#L115)
- student29 — [Historical Spare Parts Export.json, стр. 38](https://github.com/yaanabi/integration-lab/blob/1cba442d6be899b64f31494649bae617471b4aeb/workflows/Historical%20Spare%20Parts%20Export.json#L38)
