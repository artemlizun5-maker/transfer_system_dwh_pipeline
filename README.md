# Transfers DWH

Учебный Data Engineering-проект: аналитическое хранилище данных для сервиса трансферных перевозок.

Проект демонстрирует полный локальный pipeline:

**OLTP → Staging → dbt → DWH → Data Marts**,
с инкрементальной загрузкой, watermark-контролем, SCD2, тестированием данных и оркестрацией через Apache Airflow.

---

## Architecture
flowchart TB
    subgraph SRC["Источники операционных данных"]
        web["Корпоративный веб-сайт<br/>(автоматические B2C-заявки)"]
        app["Рабочее приложение менеджера<br/>(телефон, B2B-заявки санаториев, расходы)"]
    end

    subgraph OLTP["1. Операционный транзакционный слой (PostgreSQL · oltp)"]
        direction LR
        o_users[(users)]
        o_drivers[(drivers)]
        o_vehicles[(vehicles)]
        o_routes[(routes)]
        o_tariffs[(tariffs)]
        o_orders[(orders)]
        o_history[(order_status_history)]
        o_expenses[(vehicle_expenses)]
    end

    subgraph STG["2. Промежуточный буферный слой (PostgreSQL · staging)"]
        direction LR
        s_tables[(Копии таблиц:<br/>users, drivers, vehicles,<br/>routes, tariffs, orders,<br/>order_status_history, vehicle_expenses)]
        etl_ctrl[(etl_control<br/>контрольные метки watermark)]
        etl_err[(etl_pipeline_errors<br/>журнал ошибок загрузки)]
    end

    subgraph DBT_PREP["3. Слой стандартизации и историзации (dbt)"]
        direction LR
        stg_models["Модели очистки и типизации:<br/>stg_users, stg_drivers, stg_vehicles,<br/>stg_routes, stg_tariffs, stg_orders,<br/>stg_order_status_history, stg_vehicle_expenses"]
        snapshots["Снепшоты историчности (SCD Type 2):<br/>snap_users, snap_drivers,<br/>snap_vehicles, snap_tariffs"]
    end

    subgraph MARTS["4. Слой многомерных витрин данных (PostgreSQL · dwh_marts)"]
        direction LR
        dims["Измерения (Dimensions):<br/>dim_drivers, dim_vehicles,<br/>dim_routes, dim_tariffs,<br/>dim_channels, dim_date"]
        facts["Факты (Facts):<br/>fct_orders,<br/>fct_order_status_history,<br/>fct_expenses"]
        marts["Аналитические витрины (Marts):<br/>mart_driver_performance,<br/>mart_driver_payroll,<br/>mart_vehicle_profitability,<br/>mart_route_analytics"]
    end

    web --> OLTP
    app --> OLTP

    OLTP -- "Инкрементальная экстракция (PL/pgSQL)" --> STG
    etl_ctrl -. "Контроль updated_at" .-> s_tables
    s_tables -. "Логирование сбоев" .-> etl_err

    STG --> stg_models
    stg_models --> snapshots
    stg_models --> dims
    stg_models --> facts
    snapshots --> dims

    dims --> marts
    facts --> marts



    erDiagram
    users {
        int user_id PK
        varchar full_name
        varchar phone
        varchar email
        varchar role
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    drivers {
        int driver_id PK
        int user_id FK
        varchar license_number
        int experience_years
        decimal commission_rate
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    vehicles {
        int vehicle_id PK
        varchar license_plate
        varchar brand
        varchar model
        int manufacture_year
        int passenger_capacity
        varchar comfort_class
        varchar status
        timestamp created_at
        timestamp updated_at
    }

    routes {
        int route_id PK
        varchar route_name
        varchar origin_type
        varchar destination_type
        decimal base_distance_km
        boolean is_active
    }

    tariffs {
        int tariff_id PK
        int route_id FK
        varchar comfort_class
        varchar client_segment
        decimal base_price
        decimal driver_percent
        date valid_from
        date valid_to
    }

    orders {
        int order_id PK
        int client_id FK
        int driver_id FK
        int vehicle_id FK
        int route_id FK
        int tariff_id FK
        varchar source_channel
        varchar pickup_address
        varchar dropoff_address
        timestamp scheduled_at
        decimal distance_km
        decimal price
        decimal driver_payout
        varchar status
        timestamp created_at
        timestamp updated_at
    }

    order_status_history {
        int history_id PK
        int order_id FK
        varchar old_status
        varchar new_status
        int changed_by FK
        timestamp changed_at
    }

    vehicle_expenses {
        int expense_id PK
        int vehicle_id FK
        int driver_id FK
        varchar expense_type
        decimal amount
        date expense_date
        text description
        timestamp created_at
        timestamp updated_at
    }

    users ||--o| drivers : "профиль водителя"
    users ||--o{ orders : "оформляет заявку"
    users ||--o{ order_status_history : "инициатор смены статуса"
    drivers ||--o{ orders : "выполняет рейс"
    vehicles ||--o{ orders : "задействован в рейсе"
    routes ||--o{ orders : "определяет маршрут"
    routes ||--o{ tariffs : "тарифицируется"
    tariffs ||--o{ orders : "формирует стоимость"
    orders ||--|{ order_status_history : "аудит статусов"
    vehicles ||--o{ vehicle_expenses : "затраты на эксплуатацию"
    drivers ||--o{ vehicle_expenses : "фиксирует расход"


```mermaid
flowchart LR

    subgraph OLTP["PostgreSQL · oltp"]
        users[(users)]
        drivers[(drivers)]
        vehicles[(vehicles)]
        orders[(orders)]
        history[(order_status_history)]
    end

    subgraph STG["PostgreSQL · staging"]
        stg_users[(users)]
        stg_drivers[(drivers)]
        stg_vehicles[(vehicles)]
        stg_orders[(orders)]
        stg_history[(order_status_history)]
        control[(etl_control)]
        errors[(etl_pipeline_errors)]
    end

    subgraph DBT_STG["dbt · staging models"]
        s_users[stg_users]
        s_drivers[stg_drivers]
        s_vehicles[stg_vehicles]
        s_orders[stg_orders]
        s_history[stg_order_status_history]
    end

    subgraph SNAP["dbt · SCD2 snapshots"]
        snap_users[snap_users]
        snap_drivers[snap_drivers]
        snap_vehicles[snap_vehicles]
    end

    subgraph DWH["dbt · marts"]
        dim_drivers[dim_drivers]
        dim_vehicles[dim_vehicles]
        fct_orders[fct_orders]
        fct_history[fct_order_status_history]
        driver_perf[mart_driver_performance]
        vehicle_revenue[mart_vehicle_annual_revenue]
    end

    users --> stg_users
    drivers --> stg_drivers
    vehicles --> stg_vehicles
    orders --> stg_orders
    history --> stg_history

    control -. watermark .-> STG
    STG --> DBT_STG

    s_users --> snap_users
    s_drivers --> snap_drivers
    s_vehicles --> snap_vehicles

    s_drivers --> dim_drivers
    s_vehicles --> dim_vehicles
    s_orders --> fct_orders
    s_history --> fct_history

    dim_drivers --> driver_perf
    fct_orders --> driver_perf

    dim_vehicles --> vehicle_revenue
    fct_orders --> vehicle_revenue
    snap_vehicles --> vehicle_revenue
```

### Airflow DAG

Полный pipeline выполняется в следующем порядке:

```text
load_to_staging
        ↓
dbt_run_staging
        ↓
dbt_test_staging
        ↓
dbt_snapshot
        ↓
dbt_run_marts
        ↓
dbt_test_marts
```

---

## What the project demonstrates

### Incremental ETL

Данные из `oltp` загружаются в `staging` PL/pgSQL-процедурами.

Загрузка выполняется инкрементально по `updated_at`, а состояние загрузки хранится в:

```text
staging.etl_control
```

Для каждой таблицы используется собственный watermark.

### ETL error logging

Ошибки ETL записываются в:

```text
staging.etl_pipeline_errors
```

Это позволяет отдельно контролировать состояние загрузки.

### OLTP audit

На уровне OLTP используются PostgreSQL triggers/functions.

Изменения статусов заказов фиксируются в:

```text
oltp.order_status_history
```

Также автоматизируется создание/изменение записей водителей при изменении роли пользователя.

### SCD Type 2

Для следующих сущностей используются dbt snapshots:

```text
snap_users
snap_drivers
snap_vehicles
```

Это позволяет хранить историю изменений сущностей.

Например, `mart_vehicle_annual_revenue` может использовать состояние автомобиля, актуальное на момент выполнения поездки, а не только его текущее состояние.

### Incremental dbt models

Фактовые модели:

```text
fct_orders
fct_order_status_history
```

строятся инкрементально.

### Data quality

В dbt используются проверки:

* `unique`
* `not_null`
* `relationships`
* `accepted_values`

---

## Tech Stack

| Technology              | Purpose                   |
| ----------------------- | ------------------------- |
| PostgreSQL 13           | OLTP, staging и DWH       |
| Apache Airflow 2.7.3    | orchestration             |
| dbt-core / dbt-postgres | transformations           |
| Python 3.11             | test data generator       |
| Faker                   | synthetic data generation |
| Docker Compose          | local infrastructure      |
| Redis                   | Airflow Celery broker     |

---

## Repository Structure

```text
.
├── dags/
│   └── transfer_pipeline.py
│
├── docker/
│   ├── generator/
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   │
│   ├── postgres/
│       └── init/
│           ├── 00_create_databases.sql
│           └── 01_init_transfer_system.sql
│   └── airflow/
│       └── Dockerfile
│
├── sql/
│   ├── 01_oltp_schema.sql
│   └── 02_staging_schema.sql
│
├── transfers_dwh/
│   ├── models/
│   │   ├── stg/
│   │   └── marts/
│   ├── snapshots/
│   ├── dbt_project.yml
│   ├── profiles.yml
│   └── generate_data.py
│
├── docker-compose.yaml
├── .env.example
└── README.md
```

---

# Quick Start

## Prerequisites

Нужно установить:

* Git
* Docker Desktop
* Docker Compose v2

Локальный PostgreSQL и Python устанавливать не требуется: PostgreSQL, Airflow и генератор данных запускаются в Docker-контейнерах.

Для Airflow желательно выделить Docker Desktop не менее 4 GB RAM.

---

## 1. Clone repository

```bash
git clone https://github.com/artemlizun5-maker/transfer_system_dwh_pipeline.git
cd transfer_system_dwh_pipeline
```
---

## 1.2. Prepare environment

Создаём файл настроек из шаблона:

```bash
cp .env.example .env

---

## 2. Start PostgreSQL

Сначала запускаем только PostgreSQL:

```bash
docker compose up -d postgres
```

Проверяем состояние:

```bash
docker compose ps
```

PostgreSQL должен перейти в статус `healthy`.

При первом запуске init-скрипты автоматически:

* создают database `transfer_system`;
* создают schema `oltp`;
* создают schema `staging`;
* создают таблицы;
* создают functions/triggers;
* создают staging ETL procedures.

---

## 3. Generate test data

Проект содержит отдельный Docker service для генерации тестовых данных.

Запусти:

```bash
docker compose --profile bootstrap run --rm data-generator
```

Генератор заполнит OLTP тестовыми данными.

В текущем наборе данных создаются:

```text
users                53
drivers              50
vehicles             50
orders               10000
order_status_history ~37580
```

Генератор можно запускать повторно — он очищает OLTP-таблицы и создаёт новый набор данных.

---

## 4. Start Airflow

После генерации данных запускаем весь stack:

```bash
docker compose up -d
```

Проверить контейнеры:

```bash
docker compose ps
```

Должны быть запущены:

```text
postgres
redis
airflow-webserver
airflow-scheduler
airflow-worker
airflow-triggerer
```

---

## 5. Open Airflow

Airflow UI:

```text
http://localhost:8088
```

Default credentials:

```text
login:    airflow
password: airflow
```

---

## 6. Run the DAG

В Airflow открой DAG:

```text
transfers_dwh_pipeline
```

Запусти его вручную.

Pipeline должен пройти:

```text
load_to_staging
        ↓
dbt_run_staging
        ↓
dbt_test_staging
        ↓
dbt_snapshot
        ↓
dbt_run_marts
        ↓
dbt_test_marts
```

После успешного запуска все задачи должны иметь статус `success`.

---

# Validation

После успешного DAG можно проверить staging:

```bash
docker compose exec postgres psql -U airflow -d transfer_system -c "SELECT 'users' AS table_name, count(*) FROM staging.users UNION ALL SELECT 'drivers', count(*) FROM staging.drivers UNION ALL SELECT 'vehicles', count(*) FROM staging.vehicles UNION ALL SELECT 'orders', count(*) FROM staging.orders UNION ALL SELECT 'order_status_history', count(*) FROM staging.order_status_history;"
```

Ожидаемый результат:

```text
users                  53
drivers                50
vehicles               50
orders             10000
order_status_history   37580
```

Проверить snapshots:

```bash
docker compose exec postgres psql -U airflow -d transfer_system -c "SELECT 'snap_users' AS table_name, count(*) FROM dwh_marts.snap_users UNION ALL SELECT 'snap_drivers', count(*) FROM dwh_marts.snap_drivers UNION ALL SELECT 'snap_vehicles', count(*) FROM dwh_marts.snap_vehicles;"
```

Проверить основные mart/fact tables:

```bash
docker compose exec postgres psql -U airflow -d transfer_system -c "SELECT 'dim_drivers' AS table_name, count(*) FROM dwh_marts.dim_drivers UNION ALL SELECT 'dim_vehicles', count(*) FROM dwh_marts.dim_vehicles UNION ALL SELECT 'fct_orders', count(*) FROM dwh_marts.fct_orders UNION ALL SELECT 'fct_order_status_history', count(*) FROM dwh_marts.fct_order_status_history UNION ALL SELECT 'mart_driver_performance', count(*) FROM dwh_marts.mart_driver_performance UNION ALL SELECT 'mart_vehicle_annual_revenue', count(*) FROM dwh_marts.mart_vehicle_annual_revenue;"
```

Проверить ETL errors:

```bash
docker compose exec postgres psql -U airflow -d transfer_system -c "SELECT count(*) FROM staging.etl_pipeline_errors;"
```

Ожидается:

```text
0
```

Итоговый `dbt_test` должен завершиться без ошибок:

```text
PASS=11
WARN=0
ERROR=0
SKIP=0
TOTAL=11
```

---

# Airflow DAG

DAG:

```text
transfers_dwh_pipeline
```

Основные параметры:

```text
schedule: 0 2 * * *
catchup: false
retries: 1
```

То есть pipeline настроен на ежедневный запуск в 02:00.

Для локального тестирования DAG можно запускать вручную из Airflow UI.

---

# Full Reset

Чтобы полностью пересоздать окружение с нуля:

```bash
docker compose down -v --remove-orphans
docker compose up -d postgres
docker compose --profile bootstrap run --rm data-generator
docker compose up -d
```

После этого снова открой:

```text
http://localhost:8088
```

и запусти DAG.

> `docker compose down -v` удаляет PostgreSQL volume, поэтому все текущие данные будут потеряны.

---

# Useful Commands

Проверить состояние контейнеров:

```bash
docker compose ps
```

Посмотреть логи Airflow scheduler:

```bash
docker compose logs -f airflow-scheduler
```

Посмотреть логи PostgreSQL:

```bash
docker compose logs -f postgres
```

Остановить проект:

```bash
docker compose down
```

Полностью удалить окружение вместе с данными:

```bash
docker compose down -v --remove-orphans
```

---

# Known Limitations

На текущем этапе проекта остаются следующие ограничения:

* нет отдельной проверки синхронизации `is_active` между `users` и `drivers`;
* не запрещена смена водителя у заказа в статусах `assigned` / `in_progress`;
* `dim_routes` и `dim_tariffs` пока не реализованы;
* `mart_vehicle_annual_revenue` использует фиксированный период и требует параметризации;
* проект рассчитан на локальный учебный запуск и не является production deployment.

---

# Project Goal

Основная цель проекта — показать, как можно построить законченный локальный Data Engineering pipeline:

```text
Source OLTP
    ↓
Incremental ETL
    ↓
Staging
    ↓
dbt transformations
    ↓
SCD2 / Incremental models
    ↓
DWH / Data Marts
    ↓
Data Quality Tests
```

Проект сделан как pet-project для практики PostgreSQL, SQL, PL/pgSQL, dbt, Airflow, Docker и основных подходов Data Engineering.
