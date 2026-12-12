# 📡 IoT Telemetry Platform (TP)

> A modern, secure and scalable **IoT Telemetry Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Connect devices, collect sensor data, watch it live, raise alerts, send commands and update firmware, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-3C5280?logo=eclipsemosquitto&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [⚡ Telemetry & Device Lifecycle Design](#-telemetry--device-lifecycle-design)
10. [🔐 Security & Trust](#-security--trust)
11. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
12. [📚 API Documentation](#-api-documentation)
13. [🧪 Testing](#-testing)
14. [🐳 Docker](#-docker)
15. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
16. [🩹 Troubleshooting](#-troubleshooting)
17. [🗺️ Roadmap](#️-roadmap)
18. [👨‍💻 Author](#-author)
19. [📄 License](#-license)

---

## 📖 Overview

TP connects physical devices to the people who depend on them. **Devices** (sensors, gateways, meters, trackers) send measurements over MQTT or HTTP. The platform validates, stores and streams that data, evaluates **alert rules**, sends **commands** back to devices and rolls out **firmware updates**. **Operators** watch live dashboards, **engineers** configure devices and rules, and **admins** manage organisations, users and limits. It is multi-tenant, so one deployment can serve many organisations with their data kept strictly apart.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, tenants, limits, providers and feature flags |
| 🏢 **Organisation Admin** | Manages their organisation's users, devices, groups, rules and API keys |
| 🔧 **Device Engineer** | Registers and provisions devices, defines metrics, alert rules, commands and firmware rollouts |
| 👀 **Operator** | Watches live data, acknowledges alerts, sends approved commands |
| 📊 **Analyst** | Explores history, builds reports and exports data (read-only) |
| 🧑‍🔧 **Field Technician** | Installs and replaces devices, checks status and diagnostics for assigned sites |
| 🎧 **Support Agent** | Helps users and investigates issues (limited, masked view) |
| 📟 **Device** | A machine identity that can only publish its own data and receive its own commands |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password registration with email verification (email via Resend) 📧
- [ ] **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵
- [ ] Forgot / reset password flow
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `ORG_ADMIN`, `DEVICE_ENGINEER`, `OPERATOR`, `ANALYST`, `TECHNICIAN`, `SUPPORT_AGENT`
- [ ] **Multi-tenancy**: every user, device and record belongs to an organisation and never crosses its boundary
- [ ] Method-level security (`@PreAuthorize`) and ownership rules (you see **only your organisation's** devices and data)
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] **API keys** for integrations, with scopes, expiry and instant revocation 🗝️
- [ ] Optional 2FA (recommended for admins and anyone who can send commands)

### 📟 2. Device Registry & Provisioning
- [ ] Register a device: unique ID, name, type, model, location, tags and metadata
- [ ] **Per-device credentials** (secret or X.509 certificate), shown once and stored only as a hash 🪪
- [ ] Bulk import of devices (CSV) and claim codes for self-provisioning
- [ ] **Device types and metric definitions**: name, unit, data type, valid range
- [ ] Device groups, sites and hierarchy (organisation → site → group → device)
- [ ] Device lifecycle: `REGISTERED → ACTIVE → DISABLED / DECOMMISSIONED` (block or retire a device at any time)
- [ ] Online / offline status from **heartbeats** and last-seen time 💓
- [ ] Device shadow: reported state vs desired state
- [ ] Rotate or revoke credentials without losing history

### 📡 3. Telemetry Ingestion
- [ ] Receive data over **MQTT** (primary) and **HTTP** (batch) 📥
- [ ] Single and **batched** readings with a device timestamp
- [ ] Validation against the metric definition (type, unit, range, maximum payload size)
- [ ] **Idempotent ingestion**: retries and duplicate messages never create duplicate readings
- [ ] Handle **out-of-order** and delayed data (devices that were offline and then send a backlog)
- [ ] Store both **device time** and **server received time**
- [ ] Reject or flag timestamps too far in the future (clock-skew rules)
- [ ] Per-device rate limits and back-pressure so one noisy device cannot hurt the others
- [ ] Support for numeric, boolean, text and location (lat/lon) values 📍

### 📊 4. Storage, Query & Retention
- [ ] Time-partitioned storage for fast writes and cheap deletion of old data 🗄️
- [ ] Query by device, metric and time range, with pagination
- [ ] **Aggregations**: min, max, average, sum, count over buckets (minute, hour, day)
- [ ] Automatic **rollups** (downsampling) so long-range charts stay fast
- [ ] **Retention policies** per organisation: raw data for N days, rollups for longer
- [ ] Export to CSV / Excel / PDF (large exports run as background jobs, files in MinIO) 📤
- [ ] Latest value per metric served instantly from cache ⚡

### 🚨 5. Alerts & Rules Engine
- [ ] Rule types: **threshold** (above/below), **rate of change**, **no data** (offline) and **range/geofence**
- [ ] Conditions with a **duration** ("above 80 °C for 5 minutes") to avoid false alarms
- [ ] Severity levels: `INFO`, `WARNING`, `CRITICAL`
- [ ] Alert lifecycle: `OK → PENDING → FIRING → ACKNOWLEDGED → RESOLVED`
- [ ] **One open alert per rule and device**, with de-duplication and cooldown
- [ ] Hysteresis so values hovering near a threshold do not flap
- [ ] Escalation: notify the next person if nobody acknowledges in time
- [ ] Maintenance windows and mute schedules 🔕
- [ ] Notify by in-app, email (Resend) and push (Firebase Cloud Messaging) 📱
- [ ] Alert history with who acknowledged and who resolved

### 🎛️ 6. Commands & Remote Control
- [ ] Send **commands** to a device (reboot, set interval, open valve, change configuration) 🎛️
- [ ] Command lifecycle: `PENDING → SENT → ACKNOWLEDGED → EXECUTED / FAILED / EXPIRED`
- [ ] **Time-to-live** on every command: an expired command is never delivered
- [ ] **Idempotent commands**: a double-click or retry never sends the action twice
- [ ] Queue commands for offline devices and deliver them when they reconnect
- [ ] Approval required for dangerous commands (maker–checker)
- [ ] Full command history and audit trail

### 🔄 7. Firmware Updates (OTA)
- [ ] Upload firmware images (MinIO) with version, notes and **checksum** 📦
- [ ] **Signed firmware** verification by the device before install
- [ ] Staged rollouts: canary group first, then percentage waves
- [ ] Update status per device: `SCHEDULED → DOWNLOADING → INSTALLING → SUCCEEDED / FAILED / ROLLED_BACK`
- [ ] Automatic **pause on failure rate** and one-click rollback
- [ ] Compatibility rules (hardware model, minimum current version)

### 📈 8. Dashboards & Live Monitoring
- [ ] **Live view** of values pushed over WebSocket as they arrive ⚡
- [ ] Customisable dashboards with charts, gauges, maps, tables and status tiles 🧩
- [ ] Fleet overview: online/offline counts, battery levels, signal strength, active alerts
- [ ] Map view of device locations 🗺️
- [ ] Time-range picker and comparison between devices or periods
- [ ] Shareable read-only dashboard links (expiring)

### 🔔 9. Notifications & Communication
- [ ] Transactional emails via **Resend** (welcome, verify email, password reset, alert, daily digest) 📧
- [ ] **Real-time in-app notifications**
- [ ] Push notifications through Firebase Cloud Messaging 📱
- [ ] Per-user notification preferences and quiet hours
- [ ] Webhook notifications to external systems (signed, with retries)
- [ ] Platform announcements and maintenance notices

### 🔌 10. Integrations & Automation
- [ ] REST API and **webhooks** for third-party systems
- [ ] Scheduled reports by email (daily / weekly)
- [ ] Data forwarding to external stores *(future)*
- [ ] Event-driven automation: "when alert fires, send command" *(future)*
- [ ] Import/export of device and rule configuration as JSON

### ⚖️ 11. Governance, Compliance & Audit
- [ ] **Audit logs** of every sensitive action: who, what, when and why 📜
- [ ] Maker–checker (four-eyes) approval for dangerous commands, firmware rollouts and retention changes
- [ ] Retention and deletion rules for telemetry, logs and personal data
- [ ] Data-subject requests (export and deletion of user data)
- [ ] Terms of service and privacy policy acceptance tracked per user
- [ ] Alignment with applicable law (e.g. GDPR, industry and safety regulation); confirm requirements for your jurisdiction before going live

### 🛠️ 12. System Administration
- [ ] Manage organisations, roles, permissions and system settings
- [ ] Configurable limits: devices per organisation, message rate, payload size, retention, API quotas
- [ ] Usage metering per organisation (messages, storage, API calls)
- [ ] Content management: help centre, banners, legal pages
- [ ] Data backup, disaster recovery and retention policies
- [ ] Feature flags and maintenance mode

### 🧱 13. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment, device authentication on every message
- [ ] **Isolation**: one organisation can never read, command or even detect another organisation's devices
- [ ] **Data integrity**: no reading is lost or duplicated; late and out-of-order data is handled correctly
- [ ] **Throughput**: thousands of messages per second with batched writes and back-pressure
- [ ] **Reliability**: at-least-once delivery with idempotent processing; safe retries; graceful degradation when a dependency is down
- [ ] **Latency**: live values reach dashboards within about a second
- [ ] **Scalability**: stateless API, horizontally scalable via Docker; partitioned storage
- [ ] **Observability**: structured logging, Actuator health and metrics (messages per second, ingestion lag, rejected payloads, offline devices, alert backlog)
- [ ] **Quality**: ≥ 80 % unit-test coverage on services

### ➕ 14. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements (anomaly detection, digital twins, edge gateways, energy and billing analytics, predictive maintenance…)_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ for users and API keys |
| 🔵 Social login & push | **Firebase** | Google sign-in (optional) and push notifications (FCM) |
| 📡 Messaging | **MQTT** (Eclipse Mosquitto) + Spring Integration | Device connectivity and command delivery |
| 🐘 Database | **PostgreSQL** (optional TimescaleDB) | Primary datastore, time-partitioned telemetry |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Latest values, device status, rate limits, counters |
| 🔌 Real-time | **Spring WebSocket (STOMP)** | Live dashboards and notifications |
| 🗂️ Storage | **MinIO** (S3-compatible) | Firmware images, exports, reports, attachments |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Alert explanations, report summaries, rule suggestions |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Dashboards, device management and admin console |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
   📟 Devices / Gateways                         🅰️ Angular 22 SPA
   (sensors, meters, trackers)            (Dashboards / Devices / Admin)
        │ MQTT          │ HTTPS                    │ HTTPS + JWT   │ WebSocket
        ▼               │                          │               │
 ┌──────────────┐       │            ┌─────────────▼───────────────▼─────┐
 │ MQTT Broker  │       └───────────►│       Spring Boot 4.2 API         │
 │ (Mosquitto)  │──── subscribe ────►│ Ingestion → Validate → Store      │
 └──────▲───────┘                    │ Controller → Service → Repository │
        │ commands / OTA             │ Rules Engine · Commands · Jobs    │
        └────────────────────────────┤                                   │
                                     └───┬─────┬─────┬─────┬─────────────┘
        ┌────────────────────────────────┘     │     │     └────────────────┐
 ┌──────▼─────┐   ┌────────────┐   ┌───────────▼┐  ┌─▼──────────┐   ┌───────▼────────┐
 │ PostgreSQL │   │   Redis    │   │   MinIO    │  │ WebSocket  │   │ External APIs  │
 │ + Flyway   │   │  (cache)   │   │  (files)   │  │  (live)    │   │ Resend·Firebase│
 └────────────┘   └────────────┘   └────────────┘  └────────────┘   │ AI LLM         │
                                                                    └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA / JDBC batch) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes. MQTT listeners are thin and hand messages to the same services.

**Scheduled jobs** detect offline devices, evaluate "no data" rules, expire commands, create future partitions, build rollups, apply retention, send digests and verify counters.

---

## 📂 Project Structure

```
telemetryPlatform/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohIOT/telemetryPlatform/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MQTT, MinIO, WebSocket, OpenAPI, Firebase, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, device/alert/command status, severity, metric types)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, topic parser, unit converter, checksum, time buckets…)
│   │   │   └── 📄 TelemetryPlatformApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email and report templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Developer machine / shared dev
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 .gitattributes
├── 📄 .gitignore
├── 📄 HELP.md
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `telemetry-platform-ui/`) and talks to this API over REST and WebSocket.
> 📌 As the project grows, consider adding `ingestion/`, `rules/`, `scheduler/` and `mqtt/` packages. Adjust names to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |
| 📡 MQTT client (optional) | MQTTX or `mosquitto_pub` for simulating devices | `mosquitto_pub --help` |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd telemetryPlatform

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO, MQTT broker)
docker compose up -d postgres redis minio mosquitto

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "dev" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| WebSocket endpoint | ws://localhost:8080/ws |
| MQTT broker | tcp://localhost:1883 |
| MinIO Console | http://localhost:9001 |

### 📟 Simulate a Device

```bash
mosquitto_pub -h localhost -p 1883 \
  -u dev-sensor-001 -P <device-secret> \
  -t "tenants/1/devices/dev-sensor-001/telemetry" \
  -m '{"readings":[{"metric":"temperature","value":23.4,"unit":"C","recordedAt":"2026-12-12T17:00:00Z"}]}'
```

### 🅰️ Run the Frontend

```bash
cd telemetry-platform-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → TelemetryPlatformApplication**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **simulated devices and synthetic data** in dev. Never connect production devices or copy production telemetry to a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop or the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=telemetry_platform
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 📡 MQTT broker
MQTT_BROKER_URL=tcp://localhost:1883
MQTT_CLIENT_ID=telemetry-platform-api
MQTT_USERNAME=platform
MQTT_PASSWORD=change_me
MQTT_QOS=1

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=telemetry-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key for sensitive data (device secrets, integration tokens)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 📡 Platform rules (defaults, can be overridden in system settings)
TP_MAX_BATCH_SIZE=500
TP_MAX_PAYLOAD_KB=64
TP_MAX_CLOCK_SKEW_SECONDS=300
TP_MAX_MESSAGES_PER_DEVICE_PER_MINUTE=120
TP_OFFLINE_AFTER_SECONDS=180
TP_RAW_RETENTION_DAYS=90
TP_ROLLUP_RETENTION_DAYS=730
TP_COMMAND_DEFAULT_TTL_SECONDS=300
TP_ALERT_COOLDOWN_SECONDS=600

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (Google sign-in + push, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx

# 🌐 CORS
ALLOWED_ORIGINS=http://localhost:4200
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_devices_telemetry_alerts_and_commands.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how the schema protects the data: **every device belongs to an organisation**, a reading can be stored **only once** (duplicates are ignored), there is **only one open alert** per rule and device, and every command has a unique ID and an expiry time.

```sql
-- V1__create_devices_telemetry_alerts_and_commands.sql
CREATE TABLE organisations (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(150) NOT NULL,
    status      VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE users (
    id               BIGSERIAL PRIMARY KEY,
    organisation_id  BIGINT       NOT NULL REFERENCES organisations(id),
    email            VARCHAR(255) NOT NULL UNIQUE,
    password_hash    VARCHAR(255) NOT NULL,
    display_name     VARCHAR(100) NOT NULL,
    role             VARCHAR(30)  NOT NULL DEFAULT 'OPERATOR',
    status           VARCHAR(30)  NOT NULL DEFAULT 'ACTIVE',
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE devices (
    id                BIGSERIAL PRIMARY KEY,
    organisation_id   BIGINT        NOT NULL REFERENCES organisations(id),
    device_uid        VARCHAR(64)   NOT NULL UNIQUE,                 -- public identifier used in MQTT topics
    name              VARCHAR(150)  NOT NULL,
    device_type       VARCHAR(50)   NOT NULL,
    status            VARCHAR(20)   NOT NULL DEFAULT 'REGISTERED'
                      CHECK (status IN ('REGISTERED','ACTIVE','DISABLED','DECOMMISSIONED')),
    credential_hash   VARCHAR(255)  NOT NULL,                        -- hashed secret, never the plain value
    firmware_version  VARCHAR(30),
    is_online         BOOLEAN       NOT NULL DEFAULT FALSE,
    last_seen_at      TIMESTAMPTZ,
    created_at        TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

-- time-partitioned table: fast writes, and old data is removed by dropping a partition
CREATE TABLE telemetry_readings (
    device_id    BIGINT           NOT NULL REFERENCES devices(id),
    metric_key   VARCHAR(80)      NOT NULL,
    recorded_at  TIMESTAMPTZ      NOT NULL,                          -- device time
    received_at  TIMESTAMPTZ      NOT NULL DEFAULT NOW(),            -- server time
    value_num    DOUBLE PRECISION,
    value_bool   BOOLEAN,
    value_text   VARCHAR(255),
    -- a retried or duplicated message is stored only once (INSERT ... ON CONFLICT DO NOTHING)
    PRIMARY KEY (device_id, metric_key, recorded_at)
) PARTITION BY RANGE (recorded_at);

CREATE TABLE telemetry_readings_2026_12 PARTITION OF telemetry_readings
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

CREATE TABLE alert_rules (
    id                BIGSERIAL PRIMARY KEY,
    organisation_id   BIGINT           NOT NULL REFERENCES organisations(id),
    device_id         BIGINT           REFERENCES devices(id),       -- NULL = applies to a group or type
    metric_key        VARCHAR(80)      NOT NULL,
    operator          VARCHAR(10)      NOT NULL CHECK (operator IN ('GT','GTE','LT','LTE','EQ','NO_DATA')),
    threshold         DOUBLE PRECISION,
    duration_seconds  INTEGER          NOT NULL DEFAULT 0 CHECK (duration_seconds >= 0),
    severity          VARCHAR(20)      NOT NULL DEFAULT 'WARNING',
    enabled           BOOLEAN          NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

CREATE TABLE alerts (
    id            BIGSERIAL PRIMARY KEY,
    rule_id       BIGINT       NOT NULL REFERENCES alert_rules(id),
    device_id     BIGINT       NOT NULL REFERENCES devices(id),
    status        VARCHAR(20)  NOT NULL DEFAULT 'FIRING',            -- PENDING, FIRING, ACKNOWLEDGED, RESOLVED
    opened_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    resolved_at   TIMESTAMPTZ,
    acknowledged_by BIGINT     REFERENCES users(id)
);

-- the database itself refuses two open alerts for the same rule and device
CREATE UNIQUE INDEX uq_alerts_one_open
    ON alerts (rule_id, device_id) WHERE status IN ('FIRING','ACKNOWLEDGED');

CREATE TABLE device_commands (
    id            BIGSERIAL PRIMARY KEY,
    command_id    UUID         NOT NULL UNIQUE,                      -- sent to the device, used for acknowledgements
    device_id     BIGINT       NOT NULL REFERENCES devices(id),
    name          VARCHAR(80)  NOT NULL,
    payload       JSONB,
    status        VARCHAR(20)  NOT NULL DEFAULT 'PENDING',           -- PENDING, SENT, ACKNOWLEDGED, EXECUTED, FAILED, EXPIRED
    expires_at    TIMESTAMPTZ  NOT NULL,                             -- an expired command is never delivered
    created_by    BIGINT       NOT NULL REFERENCES users(id),
    idempotency_key VARCHAR(100) NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    -- a retried request returns the original command instead of sending it twice
    UNIQUE (created_by, idempotency_key)
);

CREATE INDEX idx_devices_org_status   ON devices (organisation_id, status);
CREATE INDEX idx_devices_last_seen    ON devices (last_seen_at) WHERE is_online = TRUE;
CREATE INDEX idx_readings_received    ON telemetry_readings (received_at);
CREATE INDEX idx_alerts_device        ON alerts (device_id, opened_at DESC);
CREATE INDEX idx_commands_pending     ON device_commands (device_id, status) WHERE status IN ('PENDING','SENT');
```

---

## ⚡ Telemetry & Device Lifecycle Design

IoT data is messy: networks drop, clocks drift, messages repeat and devices misbehave. These rules keep the platform correct and fast:

- 🪪 **Authenticate every message.** A device may publish and subscribe only to **its own topics** (`tenants/{orgId}/devices/{deviceUid}/...`). The identity in the topic must match the credential, and the organisation always comes from the device record, never from the payload.
- 🔁 **Idempotent ingestion.** MQTT QoS 1 can deliver a message twice. The primary key `(device_id, metric_key, recorded_at)` plus `INSERT … ON CONFLICT DO NOTHING` guarantees a reading is stored once, and the response reports how many were new and how many were duplicates.
- ⏱️ **Two clocks.** Keep `recorded_at` (device time) and `received_at` (server time). Accept delayed backlogs, but reject or flag readings further in the future than the allowed clock skew. Rules and charts use `recorded_at`; lag monitoring uses `received_at`.
- 🔀 **Out-of-order is normal.** The "latest value" is the reading with the highest `recorded_at`, not the last one to arrive. Update the cached latest value only when the new reading is newer.
- 📦 **Batch writes.** Buffer incoming readings for a few milliseconds and write them in JDBC batches. Apply back-pressure (bounded queues) so a burst slows producers down instead of exhausting memory.
- 🧯 **Protect against noisy devices.** Enforce per-device rate limits (Redis counters), maximum payload size and maximum batch size. Quarantine devices that keep sending invalid data and notify their owner.
- 🧪 **Validate against the metric definition.** Check type, unit and range. Convert units to a canonical form on write, and store out-of-range readings flagged rather than silently dropping them.
- 💓 **Online status from heartbeats.** Any valid message updates `last_seen_at`. A scheduled job marks devices offline after `TP_OFFLINE_AFTER_SECONDS` and raises "no data" alerts. The job is safe to run twice.
- 🚨 **Alert state machine.** Evaluate rules on arrival of data and on a timer. A condition must hold for the configured **duration** before `PENDING` becomes `FIRING`, and **hysteresis** plus cooldown prevent flapping. The partial unique index guarantees one open alert per rule and device, even with concurrent evaluations.
- 🎛️ **Commands are promises with an expiry.** Each command has a unique `command_id`, a time-to-live and an idempotency key. Offline devices receive queued commands on reconnect, but only if they have not expired. The device acknowledges by `command_id`, and the platform records every state change.
- 🔄 **Safe firmware rollouts.** Roll out in waves, verify checksum and signature, watch the failure rate and pause automatically when it crosses the threshold. A device that fails to boot the new image rolls back to the previous one.
- 🗄️ **Partition, roll up, expire.** A job creates future partitions ahead of time, builds minute/hour/day rollups, and drops expired partitions according to each organisation's retention policy. Long-range charts read rollups, not raw rows.
- ⚡ **Live path vs. truth path.** WebSocket pushes and the Redis "latest value" are accelerators. **PostgreSQL is the source of truth**, and clients can always catch up with a normal REST call after a reconnect.
- 🔔 **Notify after commit.** Emails, push messages, webhooks and WebSocket broadcasts go out only after the transaction commits.
- 🏢 **Tenant isolation everywhere.** Every query, cache key, topic and WebSocket channel includes the organisation. A missing tenant filter is treated as a security bug.

Device lifecycle:

```
 REGISTERED ──► ACTIVE ─┬─ credentials rotated ───────► ACTIVE
      │                 ├─ misbehaving / stolen ──────► DISABLED ──► ACTIVE (re-enabled)
      └─ never used     └─ retired ───────────────────► DECOMMISSIONED (history kept)
```

Alert lifecycle:

```
 OK ──► PENDING ──(condition holds for duration)──► FIRING ──► ACKNOWLEDGED ──► RESOLVED
          │                                           │                           ▲
          └── condition clears ──► OK                 └── value back to normal ───┘
```

---

## 🔐 Security & Trust

Devices control real machines and real data. 🛡️ The platform must keep them, and the people who rely on them, safe.

- 🔑 **JWT**: short-lived access token + refresh token for users; **scoped, expiring API keys** for integrations
- 🪪 **Device identity**: per-device secret or X.509 certificate; secrets are hashed, shown once, and rotatable; MQTT over **TLS** in production
- 🚧 **Topic ACLs**: a device can publish only to its own telemetry topics and subscribe only to its own command topics
- 🛡️ **RBAC + tenant checks**: roles enforced with `@PreAuthorize`, plus "does this device belong to your organisation?" checks in every service method
- 🎛️ **Dangerous commands** (actuators, firmware, configuration) need a high role, optional 2FA and maker–checker approval
- 🔒 **Encryption**: device secrets, integration tokens and sensitive fields encrypted at rest; TLS everywhere in transit
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins; WebSocket connections authenticated, origin-checked and scoped to the user's organisation
- ✅ Bean Validation on every request DTO; payload size, batch size and metric ranges enforced on the server
- 🧯 **Rate limiting** on login, API keys, ingestion, command and password-reset endpoints (Redis counters)
- 📦 **Firmware integrity**: checksum and cryptographic signature verified before a device installs anything
- 🪝 **Webhooks** are signed, retried with back-off and never follow redirects to internal addresses (SSRF protection)
- 🧹 **XSS protection**: device names, tags, alert messages and dashboard text are untrusted content and are sanitised before display
- 📍 **Location data is personal data** when it can identify a person; apply privacy and retention rules accordingly
- 📜 **Audit trail** for credential changes, commands, firmware rollouts, rule changes and admin actions (who, what, when, why)
- 🚫 Never log device secrets, tokens, passwords or full payloads that may contain personal data
- 🔗 Firmware and export files are served via **short-lived pre-signed URLs** after an access check
- 🗑️ Respect retention periods and data-subject requests
- 🧪 Use simulated devices and synthetic data outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- 🔍 **Alert explanations**: summarise what changed around an alert ("temperature rose 12 °C in 10 minutes after the fan speed dropped")
- 📝 **Report and dashboard summaries** in plain language for managers
- 💡 **Rule suggestions**: propose thresholds and durations from a device's history; an engineer always reviews and saves
- 🗣️ **Natural-language queries** that translate to a safe, read-only query for analysts *(future)*
- 📉 **Anomaly detection** for drifting or failing devices *(future)*
- ⚠️ **AI never sends commands, changes rules, starts firmware rollouts or disables devices on its own**
- ⚠️ **Do not send credentials, personal data or raw sensitive payloads to an external model.** Send only the minimum aggregated data needed, to a provider your organisation has approved with a data-processing agreement
- Label AI-generated content clearly in the UI
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block ingestion, alerts or commands

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

Example HTTP batch ingestion (the device authenticates with its own key):

```http
POST /api/v1/devices/dev-sensor-001/telemetry
X-Device-Key: <device-secret>
Content-Type: application/json
```

```json
{
  "readings": [
    { "metric": "temperature", "value": 23.4, "unit": "C", "recordedAt": "2026-12-12T17:00:00Z" },
    { "metric": "humidity",    "value": 61.0, "unit": "%", "recordedAt": "2026-12-12T17:00:00Z" }
  ]
}
```

```json
{
  "accepted": 2,
  "duplicates": 0,
  "rejected": 0,
  "serverTime": "2026-12-12T17:00:01Z"
}
```

Example command request (command-creating endpoints **require** the `Idempotency-Key` header):

```http
POST /api/v1/devices/dev-sensor-001/commands
Authorization: Bearer <jwt>
Idempotency-Key: 3b2f7c1e-5d9a-4e61-8c04-7a1d2e9f6b33
```

```json
{
  "name": "SET_REPORTING_INTERVAL",
  "payload": { "seconds": 30 },
  "ttlSeconds": 300
}
```

```json
{
  "commandId": "8d3e1b7a-2c4f-4a90-b6e1-9f0a5c7d2e18",
  "status": "PENDING",
  "expiresAt": "2026-12-12T17:05:00Z"
}
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=IngestionServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldIgnoreReading_whenSameTimestampIsReceivedTwice()`
- 📐 Follow **Arrange → Act → Assert**
- 🔁 **Test idempotent ingestion**: the same message sent twice (even concurrently) stores one reading
- 🔀 **Test ordering**: out-of-order and delayed readings, and that the "latest value" never goes backwards
- ⏱️ **Test clock rules**: readings exactly at, one second inside and one second beyond the allowed skew
- 🧪 **Test validation**: wrong type, wrong unit, out-of-range, oversized batch and malformed JSON
- 🚨 **Test alerts**: threshold crossed for less than and exactly the duration, flapping around the threshold, cooldown, acknowledge, resolve, and two evaluations at once producing one open alert
- 💓 **Test offline detection**: device just inside and just beyond the timeout, and running the job twice
- 🎛️ **Test commands**: expired commands are never sent, duplicate `Idempotency-Key`, offline queueing, and acknowledgement of an unknown `command_id`
- 🔄 **Test firmware rollouts**: wave progression, automatic pause on failure rate, rollback, incompatible hardware
- 🏢 **Test tenant isolation**: user or device from organisation A can never read, command or subscribe to organisation B
- 🔐 Test access rules: roles, API-key scopes, disabled and decommissioned devices, revoked credentials
- 🗄️ Test retention: partitions created ahead of time, expired partitions dropped, rollups correct
- 🔌 Test WebSocket authentication and that users receive only their own organisation's events
- 🚫 No real network calls (MQTT broker, Resend, Firebase and AI must be mocked or embedded)
- 🎯 Target **≥ 80 %** coverage on services, and full coverage of ingestion, alert and command code
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: telemetry_platform
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

  mosquitto:
    image: eclipse-mosquitto:2
    ports: ["1883:1883"]
    volumes:
      - ./docker/mosquitto/mosquitto.conf:/mosquitto/config/mosquitto.conf
      - ./docker/mosquitto/passwords:/mosquitto/config/passwords

volumes:
  pgdata:
  miniodata:
```

Minimal `docker/mosquitto/mosquitto.conf` for **development** (use TLS and per-device ACLs in production):

```conf
listener 1883
allow_anonymous false
password_file /mosquitto/config/passwords
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t telemetry-platform-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 📡 Install an MQTT client (MQTTX or `mosquitto_pub`)
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Firebase service account, AI key…)
- [ ] 🔏 Read the security and data-privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📟 Register a device, publish a reading from the MQTT client and watch it appear live
- [ ] 🚨 Create an alert rule, trigger it with a high reading and acknowledge the alert
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and [Telemetry & Device Lifecycle Design](#-telemetry--device-lifecycle-design)
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/TP-21-alert-rules` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(ingestion): add idempotent batch reading insert
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(alerts): cover threshold held for exact duration
refactor(commands): extract expiry check
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals** (ingestion, alert and command code needs a reviewer who knows the flow), resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers and MQTT listeners stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on every service method that changes devices, rules, alerts, commands or firmware state
- 🏢 Always filter by **organisation**: every repository query for tenant data takes the organisation ID
- 🕒 Decide timeouts, expiry and status changes with **server time**, stored in UTC; keep device time separately
- 🔁 Every ingestion path, command endpoint and scheduled job must be **idempotent**
- 📝 Alert, command and audit history is **append-only**: state changes are recorded, never overwritten silently
- 🔔 Send notifications, publish MQTT commands and call external services only **after** the transaction commits
- 📡 Never block an MQTT listener thread with slow work; hand off to a bounded executor
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/devices`, `/api/v1/devices/{uid}/telemetry`, `/api/v1/alerts`
- Command-creating requests require an `Idempotency-Key` header
- Correct HTTP verbs and status codes (`201` on create, `202` for accepted ingestion, `204` on delete, `403` for forbidden, `404`, `409` for conflicts such as a duplicate device ID, `422` for business-rule failures such as an out-of-range reading, `429` for rate limits)
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`; use **time-range + cursor** for large telemetry queries
- Consistent error body:

```json
{
  "timestamp": "2026-12-12T17:00:00Z",
  "status": 422,
  "error": "Unprocessable Entity",
  "message": "Reading timestamp is too far in the future",
  "path": "/api/v1/devices/dev-sensor-001/telemetry"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (device metadata, metric definitions, latest values, dashboard configuration, system settings)
- Always set a **TTL**; keep latest-value and online-status TTLs short, or update on every newer reading
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`), for example when a device is disabled or credentials are rotated
- **PostgreSQL is the source of truth** for readings, alerts and commands; Redis is only an accelerator
- **Always include the organisation in cache keys** and never share cached data between tenants
- **Never cache secrets or credentials**

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload (firmware binaries, images and PDF only)
- Store files under structured keys: `firmware/{orgId}/{model}/{version}/{uuid}.bin`, `exports/{orgId}/{uuid}.csv`
- Use opaque keys: no personal details in file paths
- Save only the object key and the **checksum** in the database
- Serve private files through **pre-signed URLs** with short expiry, after an access check
- Remove expired exports with a scheduled cleanup job

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated (ingestion, alert and command changes need edge-case tests)
- [ ] No secrets, debug prints or commented-out code
- [ ] No device secrets, tokens or personal data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles, tenant isolation, device scope) and audit logging reviewed for new endpoints
- [ ] Ingestion and command flows checked for **idempotency, ordering and concurrency**
- [ ] Scheduled jobs are safe to run twice
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no secrets or personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| App cannot connect to the MQTT broker | Check that `mosquitto` is running, `MQTT_BROKER_URL`, username and password, and that port 1883 is free |
| Device connects but publishes are rejected | Wrong credentials, or the device is publishing to a topic that is not its own; check the topic ACL and the `tenants/{orgId}/devices/{uid}/...` pattern |
| `no partition of relation "telemetry_readings" found for row` | The partition for that month does not exist. Run the partition job or add a new Flyway migration, and make sure future partitions are created ahead of time |
| Readings accepted but `duplicates` is high | Expected when a device retries; check that the device is not reusing the same timestamp for different values |
| `422 Unprocessable Entity` on telemetry | Timestamp beyond the clock-skew limit, value out of range, wrong type or unit; check the metric definition |
| Device shows offline but is sending data | The device clock or credentials are wrong, messages are being rejected, or `TP_OFFLINE_AFTER_SECONDS` is too low |
| Alert never fires | Rule disabled, duration not reached, device in a maintenance window, or the metric key does not match exactly |
| Alert keeps flapping | Add hysteresis or a longer duration, and check the cooldown setting |
| Two open alerts for the same rule | A code path bypassed the unique index; check the alert creation logic and the partial index |
| Command stays `PENDING` | The device is offline, the topic is wrong, or the command expired; check device status and `expires_at` |
| Command executed twice | A client reused no `Idempotency-Key`, or the device ignored the `command_id`; devices must de-duplicate by `command_id` |
| Live dashboard is not updating | WebSocket handshake failed (expired JWT or origin not in `ALLOWED_ORIGINS`); the REST history still works |
| Firmware rollout paused by itself | The failure rate crossed the threshold; inspect failed devices before resuming |
| Port 5432/6379/9000/1883 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, organisations, users, roles, global error handling, audit logs
- [ ] 📟 Device registry, credentials and provisioning
- [ ] 📡 MQTT and HTTP telemetry ingestion with validation and idempotency
- [ ] 🗄️ Time-partitioned storage, queries, aggregations and retention
- [ ] 📈 Live dashboards over WebSocket and the latest-value cache
- [ ] 🚨 Alert rules, alert lifecycle and notifications
- [ ] 🎛️ Commands and remote control
- [ ] 🔄 Firmware updates (OTA) with staged rollouts
- [ ] 🗺️ Maps, device groups and fleet overview
- [ ] 🔌 Webhooks, API keys and scheduled reports
- [ ] ⚖️ Maker–checker approvals and governance
- [ ] 🤖 AI alert explanations and report summaries
- [ ] 📉 Anomaly detection and predictive maintenance
- [ ] 📱 Mobile app (Flutter)
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Connect devices, understand the world! 📡</p>