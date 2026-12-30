# Жуйкова Татьяна Ивановна · student10

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 3 · Итог — 3**

[Версия на GitHub](https://github.com/zhuikovatanya/integration-course/tree/24b6871e1867e2144e54bc1a1093a635b18597bb) · `24b6871e1867`

## Как проходит синхронизация

Два процесса n8n сохраняют версии и обновляют текущие записи. Выгрузка использует PostgreSQL, экранирует поля и отправляет файл через HTTP Request.

## Обоснование оценки за код

**Дополнительно снят 1 балл за отсутствие получения токена Report API. Оценка за код снижена с 4 до 3.** В [Upload CSV Report](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20Spares%20Sync.json#L212) настроен `httpBearerAuth`. Оба опубликованных процесса обходятся без запроса `POST /auth/token`. Отправка с готовым действующим токеном возможна, но после его истечения потребуется внешний источник нового токена.

Чтобы процесс мог получить токен самостоятельно, добавьте запрос перед отправкой и передайте полученное значение в заголовке Authorization, сохранив бинарный CSV.

Предыдущее замечание касается пагинации. В обоих запросах CMS включено ограничение числа страниц без явной проверки, что получен весь набор. Если обработка остановится по лимиту, часть действующих деталей может попасть в расчёт удалений.

## Где проверить в коде

- `workflows/CMS Spares Sync.json` — [Convert to File](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20Spares%20Sync.json#L4), [Upsert Current Spares](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20Spares%20Sync.json#L22), [Get Spares for Export](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20Spares%20Sync.json#L156), [Build CSV Content](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20Spares%20Sync.json#L196), [Upload CSV Report](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20Spares%20Sync.json#L209), [Fetch CMS Spares](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20Spares%20Sync.json#L255)
- `workflows/CMS TO Postgres History.json` — [Create History Index](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20TO%20Postgres%20History.json#L4), [Prepare CMS Data](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20TO%20Postgres%20History.json#L25), [Save Spare History](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20TO%20Postgres%20History.json#L71), [Mark Deleted Spares](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20TO%20Postgres%20History.json#L94), [Update Current Spares](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20TO%20Postgres%20History.json#L117), [Fetch CMS Spares](https://github.com/zhuikovatanya/integration-course/blob/24b6871e1867e2144e54bc1a1093a635b18597bb/workflows/CMS%20TO%20Postgres%20History.json#L151)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 38 доступных работ не выявлено. Сравнение не устанавливает авторство.
