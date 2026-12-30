# Метелягин Михаил Александрович · student25

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/mmagistra/integration/tree/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7) · `4a8e36936f9a`

## Как проходит синхронизация

Пакет CMS передаётся в PostgreSQL как параметр JSON. Один SQL-запрос обновляет записи и архивирует исчезнувшие коды. Далее читается весь каталог, поля экранируются, а результат отправки проверяется через API.

## Обоснование оценки за код

Изменения согласованы в пределах одного SQL-запроса. Для дополнительной защиты стоит отклонять пакет, если после фильтрации не осталось корректных кодов.

## Где проверить в коде

- `workflow.json` — [Получение токена](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L35), [Загрузка деталей из CMS](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L53), [Подготовка пакета данных](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L96), [Синхронизация с БД](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L109), [Выборка актуальных деталей](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L131), [Формирование строк CSV](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L151), [Конвертация в файл CSV](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L164), [Отправка CSV в Report API](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L183), [Проверка оценки в системе](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L214), [Итог выполнения](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L228)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай N

**10% · Есть подозрения на списывание** · [25](student25.md), [5](student5.md), [15](student15.md), [24](student24.md)

У 25 сходство Docker Compose с остальными составляет 91–93% по токенам. В основном совпадает инфраструктура n8n и PostgreSQL. У 25 иной механизм синхронизации через единый запрос WITH incoming. Связь 25 с остальными слаба.

- student25 — [docker-compose.yml, стр. 1](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/docker-compose.yml#L1), [workflow.json, стр. 112](https://github.com/mmagistra/integration/blob/4a8e36936f9ade0caf6ac7280da9a97a121b0bd7/workflow.json#L112)
- student5 — [docker-compose.yml, стр. 1](https://github.com/nadia-bikbaeva/integration-n/blob/f702dc11eaf62860a69294d251ed1ccb4925e6d3/docker-compose.yml#L1)
- student15 — [docker-compose.yml, стр. 1](https://github.com/Rinaze/IS/blob/2c7358361419bb50086555defb095bd679420266/docker-compose.yml#L1)
- student24 — [docker-compose.yml, стр. 1](https://github.com/frontmany/Integration/blob/e7a33000edd55e417f3f466daf179a9bad438646/docker-compose.yml#L1)
