# Бикбаева Надия Рустемовна · student5

[Ведомость](students.md) · [Критерии](students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 2**

[Версия на GitHub](https://github.com/nadia-bikbaeva/integration-n/tree/f702dc11eaf62860a69294d251ed1ccb4925e6d3) · [Исходники](repos/student5/) · `f702dc11eaf6`

По решению преподавателя итоговая оценка за подтверждённый плагиат в случаях C и D — 2. Оценки API и кода сохранены.

## Как проходит синхронизация

Процесс n8n отличает новые, изменённые и вернувшиеся детали. PostgreSQL получает параметры отдельно от SQL. Для отчёта читается весь архив, включая выбывшие позиции.

## Обоснование оценки за код

Список пропавших кодов строится по отсутствию в полученном наборе. В сравнении нет проверки полноты страниц перед массовой сменой статуса. При обрыве выдачи с корректным частичным ответом действующие детали могут попасть в архив. Нужна проверка перед записью.

## Где проверить в коде

- `workflow.json` — [Get Token](repos/student5/workflow.json#L35), [Get CMS Spares](repos/student5/workflow.json#L53), [Get DB Spares](repos/student5/workflow.json#L97), [Sync CMS and DB Spares](repos/student5/workflow.json#L120), [Insert New Spares](repos/student5/workflow.json#L133), [Update Changed Spares](repos/student5/workflow.json#L157), [Soft Delete Spares](repos/student5/workflow.json#L181), [Select All For Report](repos/student5/workflow.json#L205), [Build CSV Lines](repos/student5/workflow.json#L227), [Convert to CSV](repos/student5/workflow.json#L240), [Send CSV Report](repos/student5/workflow.json#L259)

## Сходство с другими работами

[Методика и все случаи](plagiarism.md). Проценты отражают экспертную уверенность в заимствовании. Открытые случаи не меняют оценку.

### Случай C

**95% · Плагиат подтверждён преподавателем** · [5](student5.md), [24](student24.md)

Один идентификатор workflow и одинаковые UUID всех 13 узлов n8n, 11 одинаковых названий. Совпадают настройки расписания и конвертации CSV. Это сильный признак общего экспорта. У 24 запрос токена перенесён, отличаются SQL и проверка неполной выгрузки.

- student5 — [workflow.json, стр. 1](repos/student5/workflow.json#L1), [workflow.json, стр. 122](repos/student5/workflow.json#L122)
- student24 — [workflow.json, стр. 1](repos/student24/workflow.json#L1), [workflow.json, стр. 113](repos/student24/workflow.json#L113)

### Случай D

**Плагиат подтверждён преподавателем · Итог у обоих — 2** · [5](student5.md), [15](student15.md)

[Посмотреть исходный код рядом с подсветкой отличий](case-D.html)

#### Основания решения

В обоих процессах n8n сначала создаются два индекса Map со строковыми ключами. Затем в одном порядке сравниваются название, описание, тип, статус, цена, количество и время обновления. Только цену и количество оба автора приводят к `Number`. Первый цикл обрабатывает в том числе возврат ранее удалённой детали, второй вычисляет исчезнувшие коды. Оба решения могут ошибочно пометить детали удалёнными при неполном ответе CMS.

| Назначение | Бикбаева · student5 | Калугина · student15 |
|---|---|---|
| Индексы CMS и БД | `cmsMap`, `dbMap` | `remoteLookup`, `localLookup` |
| Значения и ключ | `cmsItem`, `dbItem`, `spareCode` | `remoteObj`, `localObj`, `code` |
| Проверка изменений | `hasChanges`, `str` | `isModified`, `normalize` |
| Списки изменений | `toInsert`, `toUpdate`, `toDelete` | `insert`, `update`, `deleteList` |

#### Обработка изменений и исчезнувших деталей

student5, строки 33–47 внутри узла Code

```javascript
for (const [spareCode, cmsItem] of cmsMap) {
  const dbItem = dbMap.get(spareCode);
  if (!dbItem) {
    toInsert.push(cmsItem);
  } else if (dbItem.is_deleted || hasChanges(cmsItem, dbItem)) {
    // деталь изменилась или вернулась в CMS после удаления
    toUpdate.push(cmsItem);
  }
}

for (const [spareCode, dbItem] of dbMap) {
  if (!cmsMap.has(spareCode) && !dbItem.is_deleted) {
    toDelete.push(spareCode);
  }
}
```

student15, строки 25–38 внутри узла Code

```javascript
for (let [code, remoteObj] of remoteLookup) {
  let localObj = localLookup.get(code);
  if (!localObj) {
    insert.push(remoteObj);
  } else if (localObj.is_deleted || isModified(remoteObj, localObj)) {
    update.push(remoteObj);
  }
}

for (let [code, localObj] of localLookup) {
  if (!remoteLookup.has(code) && !localObj.is_deleted) {
    deleteList.push(code);
  }
}
```

#### Экранирование полей CSV

student5, строки 7–10 внутри узла Code

```javascript
const escape = value => {
  const s = value === null || value === undefined ? '' : String(value);
  return /[;"\r\n]/.test(s) ? '"' + s.replace(/"/g, '""') + '"' : s;
};
```

student15, строки 3–6 внутри узла Code

```javascript
const formatValue = val => {
  const strVal = val === null || val === undefined ? '' : String(val);
  return /[;"\r\n]/.test(strVal) ? '"' + strVal.replace(/"/g, '""') + '"' : strVal;
};
```

#### Сходство и различия

| Фрагмент | Сходство по токенам | После нормализации |
|---|---:|---:|
| Сравнение CMS и БД | 78,6% | 95% |
| Формирование CSV | 89,1% | 99,5% |

При нормализации слова и числа заменяются общим обозначением, сохраняются основные ключевые слова и знаки. Проценты относятся только к двум блокам JavaScript. В Docker Compose различаются адрес образа n8n в строке 19 и четыре строки комментариев.

У Бикбаевой три отдельных SQL-узла для вставки, обновления и пометки удалений. У Калугиной эти операции собраны в одном узле. Идентификаторы узлов различаются. Решение преподавателя относится к обеим работам и не устанавливает направление заимствования.

- student5 — [workflow.json, стр. 122](repos/student5/workflow.json#L122), [workflow.json, стр. 229](repos/student5/workflow.json#L229), [docker-compose.yml, стр. 19](repos/student5/docker-compose.yml#L19)
- student15 — [Is_ar.json, стр. 132](repos/student15/Is_ar.json#L132), [Is_ar.json, стр. 167](repos/student15/Is_ar.json#L167), [docker-compose.yml, стр. 19](repos/student15/docker-compose.yml#L19)

### Случай N

**10% · На рассмотрении** · [25](student25.md), [5](student5.md), [15](student15.md), [24](student24.md)

У 25 сходство Docker Compose с остальными составляет 91–93% по токенам. В основном совпадает инфраструктура n8n и PostgreSQL. У 25 иной механизм синхронизации через единый запрос WITH incoming. Связь 25 с остальными слаба.

- student25 — [docker-compose.yml, стр. 19](repos/student25/docker-compose.yml#L19), [workflow.json, стр. 112](repos/student25/workflow.json#L112)
- student5 — [docker-compose.yml, стр. 19](repos/student5/docker-compose.yml#L19)
- student15 — [docker-compose.yml, стр. 19](repos/student15/docker-compose.yml#L19)
- student24 — [docker-compose.yml, стр. 19](repos/student24/docker-compose.yml#L19)
