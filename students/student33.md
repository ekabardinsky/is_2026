# Пустовалова Юлия Владимировна · student33

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/yuppppppppp/Integr/tree/66d293b4b0148bacfcde5c831f95ffa9031f6dc4) · `66d293b4b014`

## Как проходит синхронизация

В итоговом процессе n8n создаётся spares_history, данные приводятся к схеме БД и обновляются по spare_code. В приложенной SQLite проверено 100 строк. Выгрузка читает все записи и после отправки запрашивает результат.

## Обоснование оценки за код

Версии для двух периодов разделены. Для упрощения сопровождения можно вынести адрес API в настройку и оставить один параметризованный процесс.

## Где проверить в коде

- `Итоговый архив деталей CMS в SQLite - Пустовалова.json` — [Создание таблицы Истории](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L15), [Получение всех страниц CMS](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L36), [Нормализация полей](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L84), [Обновление или запись данных](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L97), [Получение всей истории из SQLite3](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L124), [Формирование CSV](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L146), [Отправка CSV отчета](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L159), [Проверка результата](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L187), [Получение токена](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L201)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай F

**45% · Есть подозрения на списывание** · [32](student32.md), [33](student33.md)

После удаления пробелов полностью совпадает тело escapeCsv длиной 127 символов. Совпадают параметры запроса CMS, оба проекта используют один тип узла SQLite. У 33 есть нормализация полей, другая таблица и проверка результата. Функция короткая и допускает типовое решение.

- student32 — [Синхронизация CMS с SQLite (Петин).json, стр. 139](https://github.com/Romaskaa/SystemIntegration_Petin/blob/d92bd98e3917ebab941ae6b579ee55353ae9b23d/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D1%81%20SQLite%20%28%D0%9F%D0%B5%D1%82%D0%B8%D0%BD%29.json#L139)
- student33 — [Итоговый архив деталей CMS в SQLite - Пустовалова.json, стр. 148](https://github.com/yuppppppppp/Integr/blob/66d293b4b0148bacfcde5c831f95ffa9031f6dc4/%D0%98%D1%82%D0%BE%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B0%D1%80%D1%85%D0%B8%D0%B2%20%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D0%B5%D0%B9%20CMS%20%D0%B2%20SQLite%20-%20%D0%9F%D1%83%D1%81%D1%82%D0%BE%D0%B2%D0%B0%D0%BB%D0%BE%D0%B2%D0%B0.json#L148)
