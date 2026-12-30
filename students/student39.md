# Хамидов Солехджон Ахмадхонович · student39

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/Solehjan/-integration-systems-project/tree/1a4e17b906ed151535264c0d8b5fad944d3baece) · `1a4e17b906ed`

## Как проходит синхронизация

В процессе второго периода HTTP Request обходит CMS до пустой страницы. PostgreSQL выполняет upsert и единственную полную выборку. Python в узле Code форматирует поля CSV, а отправка остаётся в HTTP Request.

## Обоснование оценки за код

Преобразование данных отделено от подключения к БД. Для воспроизводимости стоит закрепить версию среды Python в n8n и добавить пример с кавычками в названии.

## Где проверить в коде

- `integration_workflow_period2_public.json` — [HTTP Request](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L15), [Insert or update rows in a table](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L56), [Select rows from a table](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L181), [Code in Python](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L214), [HTTP Request1](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L228), [HTTP Request2](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L246)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай K

**20% · Есть подозрения на списывание** · [39](student39.md), [1](student1.md), [40](student40.md)

**Расположение узлов.** Если сдвинуть процесс 39 на 528 вправо и 32 вниз, все семь узлов и шесть связей совместятся с 1 и 40 по расположению и типу. Внутри узла Code у 39 Python, у 1 и 40 JavaScript. Совпадение линейной раскладки не означает совпадения программ.

**Сопоставление кода.** У 39 нет общих UUID узлов и побайтно одинаковых непустых файлов с 1 или 40. Одинаковая привязка восьми полей к БД встречается также у 21 и 34. У 39 таблица historical_spares и целочисленная цена. Python-функция escape_csv экранирует кавычки, разделители и переносы строк. У 1 и 40 JavaScript соединяет поля без такой обработки. Совпадение схемы процесса не подтверждает идентичность кода.

У 39 та же последовательность семи типов узлов, что у 1 и 40, близко настроены поля upsert. Однако CSV формируется на Python вместо JavaScript, общих UUID нет. Оценка относится только к связи 39 с парой E.

- student39 — [integration_workflow_period2_public.json, стр. 217](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L217)
- student1 — [Sync CMS and Send Report.json, стр. 50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212)
