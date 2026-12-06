# Карта данных: NYC Yellow Taxi, январь 2024
Роль: аналитик. Документ описывает исходные данные, предметную область, сущности и категории доступа. На его основе делаются schema.sql, матрица доступа и аналитические запросы.

## 1. Первичный анализ

### Пропуски

Пять полей пусты в одних и тех же **140 162 строках (4,73 %)**: `passenger_count`, `RatecodeID`, `store_and_fwd_flag`, `congestion_surcharge`, `Airport_fee`. Во всех этих строках `payment_type = 0`, то есть пропуски не случайны, это отдельный тип записей. Остальные 14 полей заполнены полностью. Полных дубликатов строк нет.

### Аномалии

| Проверка | Строк | Доля |
|----------|-------|------|
| `pickup` вне января 2024 (минимум 2002-12-31) | 18 | 0,001 % |
| `dropoff` раньше `pickup` | 56 | 0,002 % |
| `dropoff` = `pickup` | 814 | 0,027 % |
| Длительность больше 24 часов | 16 | 0,001 % |
| `trip_distance = 0` | 60 371 | 2,04 % |
| `trip_distance` больше 100 миль (максимум 312 722,3) | 59 | 0,002 % |
| `fare_amount < 0` | 37 448 | 1,26 % |
| `total_amount < 0` | 35 504 | 1,20 % |
| `tip_amount < 0` | 102 | 0,003 % |
| `passenger_count = 0` | 31 465 | 1,06 % |
| `RatecodeID = 99` | 28 663 | 0,97 % |
| `VendorID = 6` | 260 | 0,009 % |
| Посадка и высадка в одной зоне | 160 766 | 5,42 % |

Расхождение сумм: у 761 838 строк (25,7 %) `total_amount` не равен сумме компонентов (`fare_amount`, `extra`, `mta_tax`, `tip_amount`, `tolls_amount`, `improvement_surcharge`, `congestion_surcharge`, `Airport_fee`). Чаще всего разница равна −2,50 (591 045 строк), и 92,6 % строк `VendorID = 1` имеют расхождение против 3,8 % у `VendorID = 2`. Для запросов о выручке нужно решить, что считать истиной: `total_amount` или сумму компонентов.

Базовая очистка (pickup в январе, длительность от 0 до 24 часов, `fare_amount > 0`, `trip_distance > 0`) оставляет 2 869 574 строки (96,8 %).

### Справочник зон

- `LocationID` уникален, значения от 1 до 265. `Zone` **не уникален** (`Corona` два раза, `Governor's Island/Ellis Island/Liberty Island` три раза), поэтому ключом может быть только `LocationID`.
- В CSV литерал `"N/A"` стоит в трёх строках: зона 264 (`Borough = Unknown`, `Zone = N/A`, `service_zone = N/A`) и зона 265 (`Borough = N/A`, `Zone = Outside of NYC`, `service_zone = N/A`). Pandas превращает `N/A` в `NaN`, поэтому читать нужно с `keep_default_na=False`.
- Все `PULocationID` и `DOLocationID` из поездок есть в справочнике, висячих ссылок нет. Зоны 264 и 265 встречаются в 12 018 посадках и 28 083 высадках, поэтому удалять их из справочника нельзя.

## 2. Предметная область

База данных хранит учёт поездок жёлтого такси Нью-Йорка: когда и где началась и закончилась каждая поездка, сколько она стоила и как была оплачена. Поездка привязана к зонам такси (районам города), которые группируются по округам и типам обслуживания. Каждую поездку фиксирует оборудование одного из поставщиков (вендоров), оплата проходит по одному из способов (карта, наличные и другие). Стоимость складывается из тарифа и набора сборов и чаевых. Базой будут пользоваться аналитики такси-оператора или регулятора, диспетчеры и руководители парка, а также администратор БД. Она должна отвечать на вопросы: какие зоны приносят больше всего выручки, в какие часы выше спрос и чаевые, как распределены способы оплаты по округам, где встречаются подозрительно дешёвые или аномальные поездки. На этих же данных строятся витрины для руководства и проверки целостности (например, высадка не раньше посадки). Данные содержат время и места поездок, но не содержат имён и идентификаторов людей, поэтому защита выстраивается вокруг коммерческой информации и потенциальных косвенных ПДн.

## 3. Сущности и связи

В основе 8 сущностей, все получаются из реальных данных. Выручку выделяем в отдельную таблицу `trip_charges`: это финансовые данные с другой категорией доступа, и права на них можно выдавать отдельно от операционных данных поездки.

| № | Сущность | Назначение | Первичный ключ | Связи (внешние ключи) | Строк |
|---|----------|------------|----------------|-----------------------|-------|
| 1 | `boroughs` | Округа города | `borough_id` | нет | 8 |
| 2 | `service_zones` | Типы обслуживания зон | `service_zone_id` | нет | 5 |
| 3 | `taxi_zones` | Справочник зон такси | `location_id` (= `LocationID`) | `borough_id` → `boroughs`, `service_zone_id` → `service_zones` | 265 |
| 4 | `vendors` | Поставщики оборудования | `vendor_id` | нет | 3 |
| 5 | `rate_codes` | Тарифные коды | `rate_code_id` | нет | 7 |
| 6 | `payment_types` | Способы оплаты | `payment_type_id` | нет | 5 |
| 7 | `trips` | Факт поездки | `trip_id` (суррогатный) | `vendor_id`, `rate_code_id`, `payment_type_id`, `pickup_location_id`, `dropoff_location_id` | 2 964 624 |
| 8 | `trip_charges` | Стоимость поездки | `trip_id` (он же внешний ключ) | `trip_id` → `trips` (1:1) | 2 964 624 |

В источнике нет естественного ключа поездки (время посадки не уникально), поэтому `trip_id` создаётся автоматически.

### Как поездка ссылается на справочник зон

В `trips` два внешних ключа на одну и ту же таблицу `taxi_zones`: по одному на посадку и на высадку. Оба обязательные.

| Поле в `trips` | Откуда | Ссылается на | Значение |
|----------------|--------|--------------|----------|
| `pickup_location_id` | `PULocationID` | `taxi_zones.location_id` | зона посадки |
| `dropoff_location_id` | `DOLocationID` | `taxi_zones.location_id` | зона высадки |

Чтобы получить названия обеих зон, `taxi_zones` соединяют с `trips` дважды (псевдонимы `pu` и `do`).

```mermaid
erDiagram
    BOROUGHS ||--o{ TAXI_ZONES : "borough_id"
    SERVICE_ZONES ||--o{ TAXI_ZONES : "service_zone_id"
    TAXI_ZONES ||--o{ TRIPS : "pickup_location_id и dropoff_location_id"
    VENDORS ||--o{ TRIPS : "vendor_id"
    RATE_CODES |o--o{ TRIPS : "rate_code_id"
    PAYMENT_TYPES ||--o{ TRIPS : "payment_type_id"
    TRIPS ||--|| TRIP_CHARGES : "trip_id"
```

## 4. Карта данных

Колонка «Тип» показывает тип в PostgreSQL и в скобках тип в источнике. Деньги хранятся как `NUMERIC`, а не `DOUBLE`, чтобы не накапливать ошибки округления.

| Источник | Сущность | Поле | Тип | Пример | Обязательность | Уникальность | Категория доступа |
|----------|----------|------|-----|--------|----------------|--------------|-------------------|
| генерируется | `trips` | `trip_id` | `BIGINT` identity | 1 | обязательно (PK) | уникально | К2 |
| parquet `VendorID` | `trips` | `vendor_id` | `SMALLINT` (INT32) | 2 | обязательно, FK | нет (3 значения: 1, 2, 6) | К2 |
| parquet `tpep_pickup_datetime` | `trips` | `pickup_datetime` | `TIMESTAMP` (INT64, микросекунды) | 2024-01-01 00:57:55 | обязательно | нет | К2, К4 |
| parquet `tpep_dropoff_datetime` | `trips` | `dropoff_datetime` | `TIMESTAMP` (INT64, микросекунды) | 2024-01-01 01:17:43 | обязательно | нет | К2, К4 |
| parquet `passenger_count` | `trips` | `passenger_count` | `SMALLINT` (INT64) | 1 | необязательно (NULL в 4,73 %) | нет | К2 |
| parquet `trip_distance` | `trips` | `trip_distance` | `NUMERIC(9,2)` (DOUBLE) | 1.72 | обязательно | нет | К2 |
| parquet `RatecodeID` | `trips` | `rate_code_id` | `SMALLINT` (INT64) | 1 | необязательно (NULL в 4,73 %), FK | нет (значения 1–6, 99) | К2 |
| parquet `store_and_fwd_flag` | `trips` | `store_and_fwd_flag` | `CHAR(1)`, `CHECK IN ('Y','N')` (строка) | N | необязательно (NULL в 4,73 %) | нет | К2 |
| parquet `PULocationID` | `trips` | `pickup_location_id` | `SMALLINT` (INT32) | 186 | обязательно, FK → `taxi_zones` | нет | К2, К4 |
| parquet `DOLocationID` | `trips` | `dropoff_location_id` | `SMALLINT` (INT32) | 79 | обязательно, FK → `taxi_zones` | нет | К2, К4 |
| parquet `payment_type` | `trips` | `payment_type_id` | `SMALLINT` (INT64) | 2 | обязательно, FK | нет (значения 0–4) | К2 |
| генерируется | `trip_charges` | `trip_id` | `BIGINT` | 1 | обязательно (PK, FK) | уникально | К3 |
| parquet `fare_amount` | `trip_charges` | `fare_amount` | `NUMERIC(8,2)` (DOUBLE) | 17.70 | обязательно | нет | К3 |
| parquet `extra` | `trip_charges` | `extra` | `NUMERIC(8,2)` (DOUBLE) | 1.00 | обязательно | нет | К3 |
| parquet `mta_tax` | `trip_charges` | `mta_tax` | `NUMERIC(8,2)` (DOUBLE) | 0.50 | обязательно | нет | К3 |
| parquet `tip_amount` | `trip_charges` | `tip_amount` | `NUMERIC(8,2)` (DOUBLE) | 0.00 | обязательно | нет | К3 |
| parquet `tolls_amount` | `trip_charges` | `tolls_amount` | `NUMERIC(8,2)` (DOUBLE) | 0.00 | обязательно | нет | К3 |
| parquet `improvement_surcharge` | `trip_charges` | `improvement_surcharge` | `NUMERIC(8,2)` (DOUBLE) | 1.00 | обязательно | нет | К3 |
| parquet `total_amount` | `trip_charges` | `total_amount` | `NUMERIC(8,2)` (DOUBLE) | 22.70 | обязательно | нет | К3 |
| parquet `congestion_surcharge` | `trip_charges` | `congestion_surcharge` | `NUMERIC(8,2)` (DOUBLE) | 2.50 | необязательно (NULL в 4,73 %) | нет | К3 |
| parquet `Airport_fee` | `trip_charges` | `airport_fee` | `NUMERIC(8,2)` (DOUBLE) | 0.00 | необязательно (NULL в 4,73 %) | нет | К3 |
| csv `LocationID` | `taxi_zones` | `location_id` | `SMALLINT` | 1 | обязательно (PK) | уникально (1–265) | К1 |
| csv `Zone` | `taxi_zones` | `zone_name` | `VARCHAR(100)` | Newark Airport | обязательно | **нет** (повторы: Corona, Governor's Island/Ellis Island/Liberty Island) | К1 |
| csv `Borough` | `boroughs` | `borough_name` | `VARCHAR(30)` | EWR | обязательно | уникально (8 значений) | К1 |
| csv `service_zone` | `service_zones` | `service_zone_name` | `VARCHAR(30)` | EWR | обязательно | уникально (5 значений) | К1 |
| производное | `taxi_zones` | `borough_id` | `SMALLINT` | 1 | обязательно, FK | нет | К1 |
| производное | `taxi_zones` | `service_zone_id` | `SMALLINT` | 1 | обязательно, FK | нет | К1 |
| производное | `boroughs` | `borough_id` | `SMALLINT` identity | 1 | обязательно (PK) | уникально | К1 |
| производное | `service_zones` | `service_zone_id` | `SMALLINT` identity | 1 | обязательно (PK) | уникально | К1 |
| parquet `VendorID` | `vendors` | `vendor_id` | `SMALLINT` | 1 | обязательно (PK) | уникально | К1 |
| parquet `RatecodeID` | `rate_codes` | `rate_code_id` | `SMALLINT` | 1 | обязательно (PK) | уникально | К1 |
| parquet `payment_type` | `payment_types` | `payment_type_id` | `SMALLINT` | 1 | обязательно (PK) | уникально | К1 |

Названия вендоров, тарифов и способов оплаты (`vendor_name`, `description`) в загруженных файлах отсутствуют: в данных только числовые коды. Описания берутся из Data Dictionary TLC, 

## 5. Категории доступа

Категории предложены аналитиком и должны быть согласованы с командой.

| Код | Категория | Что входит |
|-----|-----------|------------|
| К1 | Открытые | Справочники: зоны, округа, типы обслуживания, вендоры, тарифы, способы оплаты |
| К2 | Внутренние | Операционные данные поездки: вендор, расстояние, число пассажиров, тариф, способ оплаты, флаг передачи |
| К3 | Коммерческая тайна | Финансовые поля: тариф, сборы, чаевые, итоговая сумма |
| К4 | Потенциальные косвенные ПДн | Время и зоны посадки и высадки: вместе с идентификатором пассажира или водителя позволяют восстановить перемещения человека |

В самом датасете идентификаторов людей нет, поэтому ПДн в нём в строгом смысле отсутствуют. Категория К4 нужна на случай, если в модель добавятся сущности с персональными данными.

