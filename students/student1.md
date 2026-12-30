# Агаев Довлетмырат · student1

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 2**

[Версия на GitHub](https://github.com/dovletmyratagayev002/integration-lab/tree/fef10660af3a4b6783697aff71cebb61ba98f01b) · `fef10660af3a`

По решению преподавателя в случае E итоговая оценка снижена до 2. Оценки API и кода сохранены. Подозрение по случаю K на оценку не влияет.

## Как проходит синхронизация

В n8n есть отдельный импорт снимка первого периода. Рабочий процесс загружает страницы CMS до пустого ответа, обновляет PostgreSQL по коду и читает всю таблицу один раз.

## Обоснование оценки за код

При сборке CSV поля соединены напрямую через join. Точка с запятой в описании создаст лишний столбец. Перед отправкой стоит проверять восемь полей и обрабатывать специальные символы без потери данных.

## Где проверить в коде

- `n8n/Import Period 1.json` — [Read/Write Files from Disk](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Import%20Period%201.json#L15), [Insert or update rows in a table](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Import%20Period%201.json#L57)
- `n8n/Sync CMS and Send Report.json` — [Select rows from a table](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L15), [Code in JavaScript](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L48), [HTTP Request](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L61), [HTTP Request1](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L79), [GET CMS Spares](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L107), [Insert or update rows in a table](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L148)

## Сходство с другими работами

[Методика и все случаи](../plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Подозрения без подтверждения не влияют на оценку.

### Случай E

**Плагиат подтверждён преподавателем · Итог у обоих — 2** · [1](student1.md), [40](student40.md)

**Расположение узлов.** У 1 и 40 все семь узлов стоят на одной линии при Y = 0. Координаты X равны 0, 224, 448, 672, 896, 1120 и 1344. Совпали типы узлов, операции и шесть связей. Эти же семь мест заняты и в отдельных процессах 5, 10, 24, 30 и 33, но там состав или назначение узлов отличается.

Среди 36 экспортов n8n из 27 работ одинаковая последовательность семи узлов есть у 1, 39 и 40. У 39 CSV собирается на Python. Только у 1 и 40 в JavaScript одновременно встречаются `csvData` и `json[key]`. В обоих случаях поле с разделителем или переносом строки может нарушить структуру CSV.

| Этап | Сопоставление | Агаев | Хамраев |
|---|---|---|---|
| Запрос CMS | Равны все 9 значений параметров, включая Basic Auth, размер страницы 10 и завершение на пустом массиве. | [L109](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L109) | [L6](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L6) |
| Запись в БД | Одинаковые восемь выражений и ключ spare_code. Отличаются метаданные схемы и версии узла PostgreSQL. | [L150](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L150) | [L47](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L47) |
| Чтение БД | Оба выбирают все строки public.spares один раз. Параметры совпадают полностью. | [L17](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L17) | [L179](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L179) |
| Сборка CSV | Одинаковое вложенное преобразование строк и полей. Отличается обработка цены. | [L50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50) | [L212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212) |
| Токен | Равны все параметры запроса к /auth/token. У 40 узел назван POST /auth/login. | [L64](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L64) | [L226](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L226) |
| Отправка | В параметрах отличается только имя узла, из которого берётся csvData. | [L82](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L82) | [L244](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L244) |

**Агаев**

```javascript
const csvData = $input
  .all()
  .map(({ json }) =>
    fields
      .map((key) => {
        if (key === 'price' && json[key] !== null) {
          return String(Number(json[key]));
        }
        return json[key] ?? '';
      })
      .join(';')
  )
  .join('\n');

return [{ json: { csvData } }];
```

**Хамраев**

```javascript
const csvData = $input
  .all()
  .map(({ json }) => FIELDS.map((key) => json[key] ?? '').join(';'))
  .join('\n');

return [{ json: { csvData } }];
```

У Агаева цена хранится как `NUMERIC(10, 2)`, перед отправкой она проходит через `String(Number(...))`. У Хамраева цена хранится как `VARCHAR(50)` и передаётся без преобразования. Первый период у Агаева загружает отдельный процесс n8n, у Хамраева — скрипт PostgreSQL с `jsonb_to_recordset`. Общих UUID узлов нет.

В случае E преподаватель учёл совпадение позиций и связей, одинаковые параметры трёх узлов и сходный JavaScript. Порядок полей обусловлен заданием, а часть настроек создаёт n8n. По этим материалам нельзя установить источник совпадения.

- student1 — [Sync CMS and Send Report.json, стр. 50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212)

### Случай K

**20% · Есть подозрения на списывание** · [39](student39.md), [1](student1.md), [40](student40.md)

**Расположение узлов.** Если сдвинуть процесс 39 на 528 вправо и 32 вниз, все семь узлов и шесть связей совместятся с 1 и 40 по расположению и типу. Внутри узла Code у 39 Python, у 1 и 40 JavaScript. Совпадение линейной раскладки не означает совпадения программ.

**Сопоставление кода.** У 39 нет общих UUID узлов и побайтно одинаковых непустых файлов с 1 или 40. Одинаковая привязка восьми полей к БД встречается также у 21 и 34. У 39 таблица historical_spares и целочисленная цена. Python-функция escape_csv экранирует кавычки, разделители и переносы строк. У 1 и 40 JavaScript соединяет поля без такой обработки. Совпадение схемы процесса не подтверждает идентичность кода.

У 39 та же последовательность семи типов узлов, что у 1 и 40, близко настроены поля upsert. Однако CSV формируется на Python вместо JavaScript, общих UUID нет. Оценка относится только к связи 39 с парой E.

- student39 — [integration_workflow_period2_public.json, стр. 217](https://github.com/Solehjan/-integration-systems-project/blob/1a4e17b906ed151535264c0d8b5fad944d3baece/integration_workflow_period2_public.json#L217)
- student1 — [Sync CMS and Send Report.json, стр. 50](https://github.com/dovletmyratagayev002/integration-lab/blob/fef10660af3a4b6783697aff71cebb61ba98f01b/n8n/Sync%20CMS%20and%20Send%20Report.json#L50)
- student40 — [workflow.json, стр. 212](https://github.com/maxbond3/CMS_to_Report_API_Integration/blob/470a5c5bc0543c5c93d70c002f1b76b4debadc2b/n8n/workflow.json#L212)
