# Хамраев Махкамбек · student40

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/maxbond3/CMS_to_Report_API_Integration/tree/470a5c5bc0543c5c93d70c002f1b76b4debadc2b) · `470a5c5bc054`

## Как проходит синхронизация

Начальный JSON загружается в PostgreSQL отдельно. Рабочий процесс получает актуальные страницы CMS, обновляет записи и читает всю таблицу. Начальная загрузка не подменяет интеграцию.

## Обоснование оценки за код

CSV формируется простым соединением полей без экранирования. Точка с запятой либо перевод строки внутри описания приведут к неверному числу столбцов или записей.

## Где проверить в коде

- `02_seed_spares_data.sh` — [8](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/db/02_seed_spares_data.sh#L8)
- `n8n/workflow.json` — [GET /cms/spares](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L4), [DB: Upsert Spares](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L45), [DB: Select Clean Data](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L177), [Format: Matrix to CSV](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L210), [POST /auth/login](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L223), [POST /report/csv](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L241)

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
