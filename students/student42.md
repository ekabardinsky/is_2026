# Шкорупинский Александр Александрович · student42

[Ведомость](../students.md) · [Критерии](../students.md#критерии)

**Оценка за задание — 3 · Проверка кода — 3 · Итог — 3**

[Версия на GitHub](https://github.com/1DWASL0ST/integration/tree/7e25a972c10bad9d22e4475b3685e4a0f4f76644) · `7e25a972c10b`

## Как проходит синхронизация

В Camel YAML есть постраничный HTTP, SQL upsert и защита от отметки удалений при незавершённом обходе. TRUNCATE очищает вспомогательную sync_ids. Отчёт читает spares_history и строится через CsvBuilder.

## Обоснование оценки за код

**Дополнительно снят 1 балл за отсутствие получения токена Report API. Оценка за код снижена с 4 до 3.** [Маршрут отправки](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L339) читает готовый `report.token` из конфигурации. В проекте нет запроса `POST /auth/token`. После истечения токена отправка потребует обновления значения извне.

Добавьте маршрут получения токена и передавайте его в заголовке Authorization при отправке CSV. Предыдущее замечание по запуску сохраняется. В репозитории нет схемы для `spares_history` и `sync_ids` и примера `application.properties` без секретов.

Итог остаётся 3, поскольку оценка API и оценка за код теперь обе равны 3.

## Где проверить в коде

- `cms-sync.camel.yaml` — [12](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L12) · [47](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L47) · [86](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L86) · [219](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L219) · [261](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L261) · [290](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L290) · [339](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L339) · [342](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/cms-sync.camel.yaml#L342)
- `CsvBuilder.java` — [11](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/CsvBuilder.java#L11)
- `README.md` — [1](https://github.com/1DWASL0ST/integration/blob/7e25a972c10bad9d22e4475b3685e4a0f4f76644/README.md#L1)

## Сходство с другими работами

Существенных совпадений, выходящих за рамки общей схемы данных и типовых операций, среди 39 доступных работ не выявлено. Сравнение не устанавливает авторство.
