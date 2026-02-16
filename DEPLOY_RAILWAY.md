# Деплой b2b-backend на Railway

Да, бэкенд можно **автоматически** запускать на Railway: при подключении репозитория GitHub каждый push в выбранную ветку запускает сборку и деплой.

Ниже — пошаговая настройка.

## Что нужно учесть

- Проект состоит из **нескольких сервисов** (gateway, auth, company, fastorder, productscategories, chat, gateway_chat) и зависит от **PostgreSQL** и **MinIO** (S3-совместимое хранилище).
- Railway не поднимает весь `docker-compose` одной кнопкой: каждый сервис создаётся отдельно, но все могут брать код из **одного репозитория** и деплоиться автоматически при пуше.

## 1. Создание проекта и подключение GitHub

1. Зайдите на [railway.app](https://railway.app) и создайте проект.
2. **New → GitHub Repo** — выберите репозиторий `b2b-backend`.
3. Укажите ветку (например, `main`) — деплой будет запускаться при каждом push в эту ветку.

Дальше в том же проекте добавляются БД, MinIO (при необходимости) и все сервисы.

## 2. PostgreSQL

1. В проекте: **New → Database → PostgreSQL**.
2. Railway создаст инстанс и выдаст переменные (в т.ч. `DATABASE_URL`).
3. В настройках БД можно скопировать **Reference Variable**, например:  
   `${{Postgres.DATABASE_URL}}`  
   — его удобно подставлять в переменные окружения сервисов.

Все сервисы, которым нужна БД, должны использовать **одну и ту же** PostgreSQL из этого шага (один `DATABASE_URL`).

## 3. MinIO (объектное хранилище)

Варианты:

- **Вариант A.** Поднять MinIO как отдельный сервис в Railway: **New → Empty Service**, в настройках сервиса указать **Image**: `minio/minio`, **Command**: `server /data`, добавить Volume для данных. Дальше в переменных других сервисов использовать внутренний хост (см. п. 5).
- **Вариант B.** Использовать внешний S3-совместимый сервис (например, Cloudflare R2, AWS S3, другой хостинг MinIO) и задать соответствующие переменные (`MINIO_URL`, `MINIO_USER`, `MINIO_PASS`, `MINIO_SSL` и т.д.) по документации вашего провайдера.

Для company и productscategories нужны переменные MinIO/S3 (см. `docker-compose.yml`).

## 4. Сервисы приложения из одного репозитория

Для каждого из перечисленных ниже сервисов создайте в проекте **New → Empty Service**, затем:

1. **Settings → Connect Repo** — выберите тот же репозиторий `b2b-backend` и ветку.
2. **Build**:
   - **Builder**: Docker.
   - В переменных сервиса задайте путь к нужному Dockerfile:
     - `RAILWAY_DOCKERFILE_PATH=docker/Dockerfile.gateway`
     - `RAILWAY_DOCKERFILE_PATH=docker/Dockerfile.auth_service`
     - и т.д. (см. таблицу ниже).
3. Контекст сборки — корень репозитория (по умолчанию), менять не нужно.

Список сервисов и Dockerfile:

| Сервис в Railway   | RAILWAY_DOCKERFILE_PATH                    |
|--------------------|--------------------------------------------|
| gateway            | `docker/Dockerfile.gateway`                |
| auth_service       | `docker/Dockerfile.auth_service`           |
| fastorder_service  | `docker/Dockerfile.fastOrder_service`      |
| company_service    | `docker/Dockerfile.company_service`       |
| productscategories_service | `docker/Dockerfile.productsCategories_service` |
| chat_service       | `docker/Dockerfile.chat_service`           |
| gateway_chat       | `docker/Dockerfile.gateway_chat`           |

Имена сервисов в Railway (например, `auth_service`, `gateway`) можно задать любые; они понадобятся для внутренних URL (п. 5).

## 5. Внутренняя сеть Railway и переменные окружения

Сервисы в одном проекте и окружении видят друг друга по приватному DNS:

- Имя хоста: `<имя_сервиса>.railway.internal` (пробелы в имени сервиса заменяются на подчёркивания в DNS).
- Пример: сервис `auth_service` → `auth_service.railway.internal`.
- Обращение к gRPC: `auth_service.railway.internal:10123`.

В переменных окружения можно использовать **Reference Variables** Railway, например:

- `${{Postgres.DATABASE_URL}}` — строка подключения к БД.
- `${{auth_service.RAILWAY_PRIVATE_DOMAIN}}` — приватный домен сервиса (без порта).

Ниже — минимальный набор переменных по сервисам (префиксы как в коде: `USER_`, `GATEWAY_`, и т.д.). Значения с `...` нужно заменить на реальные (или reference).

### auth_service

- `USER_DB_URL` = `${{Postgres.DATABASE_URL}}` (или явный URL)
- `USER_GRPC_PORT` = `10123`
- `USER_PREFIX_LEN` = `3`

### fastorder_service

- `FASTORDER_DB_URL` = `${{Postgres.DATABASE_URL}}`
- `FASTORDER_GRPC_PORT` = `10124`

### company_service

- `COMPANY_DB_URL` = `${{Postgres.DATABASE_URL}}`
- `COMPANY_GRPC_PORT` = `10125`
- `COMPANY_MINIO_URL` = хост MinIO (например, `minio.railway.internal:9000` или внешний)
- `COMPANY_MINIO_USER`, `COMPANY_MINIO_PASS`, `COMPANY_MINIO_SSL` — по вашему MinIO/S3

### productscategories_service

- `PRODUCTSCATEGORIES_DB_URL` = `${{Postgres.DATABASE_URL}}`
- `PRODUCTSCATEGORIES_GRPC_PORT` = `10126`
- `PRODUCTSCATEGORIES_MINIO_URL`, `PRODUCTSCATEGORIES_MINIO_USER`, `PRODUCTSCATEGORIES_MINIO_PASS`, `PRODUCTSCATEGORIES_MINIO_SSL` — по MinIO/S3

### chat_service

- `CHAT_DB_URL` = `${{Postgres.DATABASE_URL}}`
- `CHAT_GRPC_PORT` = `10127`

### gateway (главный HTTP API)

- `ENDPOINT` — ваш публичный URL (например, домен фронта или gateway).
- `GATEWAY_HTTP_PORT` = `:8081` (если приложение слушает 8081; при использовании `PORT` от Railway можно задать `:${{PORT}}`).
- `GATEWAY_DB_URL` = `${{Postgres.DATABASE_URL}}`
- `GATEWAY_AUTH_ENDPOINT` = `auth_service.railway.internal:10123`
- `GATEWAY_FASTORDER_ENDPOINT` = `fastorder_service.railway.internal:10124`
- `GATEWAY_COMPANY_ENDPOINT` = `company_service.railway.internal:10125`
- `GATEWAY_PRODUCTSCATEGORIES_ENDPOINT` = `productscategories_service.railway.internal:10126`
- `GATEWAY_CHAT_ENDPOINT` = `chat_service.railway.internal:10127`
- `GATEWAY_MINIO_ENDPOINT` = хост MinIO (как в company_service).
- `DADATA_API_KEY`, `DADATA_SECRET_KEY`, `UKASSA_SECRET_KEY`, `UKASSA_SHOP_ID` — по необходимости.

### gateway_chat

- `ENDPOINT` — тот же или отдельный URL.
- `GATEWAY_CHAT_HTTP_PORT` = `:5051`
- `GATEWAY_CHAT_DB_URL` = `${{Postgres.DATABASE_URL}}`
- `GATEWAY_CHAT_AUTH_ENDPOINT` = `auth_service.railway.internal:10123`
- `GATEWAY_CHAT_FASTORDER_ENDPOINT` = `fastorder_service.railway.internal:10124`
- `GATEWAY_CHAT_COMPANY_ENDPOINT` = `company_service.railway.internal:10125`
- `GATEWAY_CHAT_PRODUCTSCATEGORIES_ENDPOINT` = `productscategories_service.railway.internal:10126`
- `GATEWAY_CHAT_CHAT_ENDPOINT` = `chat_service.railway.internal:10127`
- `GATEWAY_CHAT_MINIO_ENDPOINT` — хост MinIO.

## 6. Порты и публичный доступ

- В настройках каждого сервиса укажите **порт**, который слушает приложение (10123, 10124, 10125, 10126, 10127, 8081, 5051 соответственно).
- Публичный домен обычно настраивают только для **gateway** (и при необходимости для **gateway_chat**): **Settings → Networking → Generate Domain**.

После этого деплой будет автоматически запускаться при каждом push в выбранную ветку. Остальные сервисы обращаются друг к другу по `*.railway.internal` и в публичном домене не нужны.
