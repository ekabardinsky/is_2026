# Хамидов Солехджон Ахмадхонович · student39

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 5 · Итог — 5**

[Версия на GitHub](https://github.com/Solehjan/-integration-systems-project/tree/1a4e17b906ed151535264c0d8b5fad944d3baece) · [Исходники](repos/student39/) · `1a4e17b906ed`

## Как проходит синхронизация

В процессе второго периода HTTP Request обходит CMS до пустой страницы. PostgreSQL выполняет upsert и единственную полную выборку. Python в узле Code форматирует поля CSV, а отправка остаётся в HTTP Request.

## Обоснование оценки за код

Преобразование данных отделено от подключения к БД. Для воспроизводимости стоит закрепить версию среды Python в n8n и добавить пример с кавычками в названии.

## Где проверить в коде

- `integration_workflow_period2_public.json` — [HTTP Request](repos/student39/integration_workflow_period2_public.json#L15), [Insert or update rows in a table](repos/student39/integration_workflow_period2_public.json#L56), [Select rows from a table](repos/student39/integration_workflow_period2_public.json#L181), [Code in Python](repos/student39/integration_workflow_period2_public.json#L214), [HTTP Request1](repos/student39/integration_workflow_period2_public.json#L228), [HTTP Request2](repos/student39/integration_workflow_period2_public.json#L246)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай K

**20% · На рассмотрении** · [39](student39.md), [1](student1.md), [40](student40.md)

У 39 та же последовательность семи типов узлов, что у 1 и 40, близко настроены поля upsert. Однако CSV формируется на Python вместо JavaScript, общих UUID нет. Оценка относится только к связи 39 с парой E.

- student39 — [integration_workflow_period2_public.json, стр. 217](repos/student39/integration_workflow_period2_public.json#L217)
- student1 — [Sync CMS and Send Report.json, стр. 50](repos/student1/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](repos/student40/n8n/workflow.json#L212)
