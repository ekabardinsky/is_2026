# Агаев Довлетмырат · student1

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/dovletmyratagayev002/integration-lab/tree/fef10660af3a4b6783697aff71cebb61ba98f01b) · `fef10660af3a`

## Как проходит синхронизация

В n8n есть отдельный импорт снимка первого периода. Рабочий процесс загружает страницы CMS до пустого ответа, обновляет PostgreSQL по коду и читает всю таблицу один раз.

## Обоснование оценки за код

При сборке CSV поля соединены напрямую через join. Точка с запятой в описании создаст лишний столбец. Перед отправкой стоит проверять восемь полей и обрабатывать специальные символы без потери данных.

## Где проверить в коде

- `n8n/Import Period 1.json` — [Read/Write Files from Disk](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Import%20Period%201.json#L15), [Insert or update rows in a table](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Import%20Period%201.json#L57)
- `n8n/Sync CMS and Send Report.json` — [Select rows from a table](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L15), [Code in JavaScript](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L48), [HTTP Request](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L61), [HTTP Request1](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L79), [GET CMS Spares](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L107), [Insert or update rows in a table](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L148)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай E

**70% · На рассмотрении** · [1](student1.md), [40](student40.md)

Совпадает последовательность семи узлов n8n. Полностью одинаковы параметры запроса CMS, получения токена и чтения PostgreSQL. Обе реализации формируют csvData через вложенный map и join без экранирования. У 1 отдельно преобразуется цена, различаются импорт начального снимка и идентификаторы узлов.

- student1 — [Sync CMS and Send Report.json, стр. 50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212)

### Случай K

**20% · На рассмотрении** · [39](student39.md), [1](student1.md), [40](student40.md)

У 39 та же последовательность семи типов узлов, что у 1 и 40, близко настроены поля upsert. Однако CSV формируется на Python вместо JavaScript, общих UUID нет. Оценка относится только к связи 39 с парой E.

- student39 — [integration_workflow_period2_public.json, стр. 217](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L217)
- student1 — [Sync CMS and Send Report.json, стр. 50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212)
