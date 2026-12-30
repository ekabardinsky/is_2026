# Радионова Ангелина Витальевна · student34

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 5 · Проверка кода — 4 · Итог — 4**

[Версия на GitHub](https://github.com/rangelinaa/Integration_Lab_Radionova/tree/8f49112476598f03ee49871dab05e12db753bfd0) · `8f4911247659`

## Как проходит синхронизация

Второй процесс n8n обновляет PostgreSQL, читает все строки и создаёт CSV штатным конвертером. Перед отправкой удаляется BOM и файл объединяется с токеном.

## Обоснование оценки за код

В запросе CMS включён лимит страниц без явного максимума и проверки достижения конца выдачи. При росте каталога процесс может отправить неполную историю. Стоит отличать последнюю страницу от остановки по лимиту.

## Где проверить в коде

- `Синхронизация CMS Радионова 2 этап.json` — [Отправить CSV в Report API](https://github.com/rangelinaa/Integration_Lab_Radionova/blob/8f49112476598f03ee49871dab05e12db753bfd0/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D0%A0%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0%202%20%D1%8D%D1%82%D0%B0%D0%BF.json#L4), [HTTP Request Получить детали из CMS](https://github.com/rangelinaa/Integration_Lab_Radionova/blob/8f49112476598f03ee49871dab05e12db753bfd0/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D0%A0%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0%202%20%D1%8D%D1%82%D0%B0%D0%BF.json#L42), [Записать детали в БД](https://github.com/rangelinaa/Integration_Lab_Radionova/blob/8f49112476598f03ee49871dab05e12db753bfd0/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D0%A0%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0%202%20%D1%8D%D1%82%D0%B0%D0%BF.json#L87), [Выбрать все детали из БД](https://github.com/rangelinaa/Integration_Lab_Radionova/blob/8f49112476598f03ee49871dab05e12db753bfd0/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D0%A0%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0%202%20%D1%8D%D1%82%D0%B0%D0%BF.json#L211), [Собрать CSV](https://github.com/rangelinaa/Integration_Lab_Radionova/blob/8f49112476598f03ee49871dab05e12db753bfd0/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D0%A0%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0%202%20%D1%8D%D1%82%D0%B0%D0%BF.json#L233), [Получить токен](https://github.com/rangelinaa/Integration_Lab_Radionova/blob/8f49112476598f03ee49871dab05e12db753bfd0/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D0%A0%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0%202%20%D1%8D%D1%82%D0%B0%D0%BF.json#L249), [Убрать BOM из CSV](https://github.com/rangelinaa/Integration_Lab_Radionova/blob/8f49112476598f03ee49871dab05e12db753bfd0/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20CMS%20%D0%A0%D0%B0%D0%B4%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0%202%20%D1%8D%D1%82%D0%B0%D0%BF.json#L282)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 39 доступных работ не выявлено. Сравнение не устанавливает авторство.
