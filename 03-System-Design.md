# System Design
## FMMS — Factory Maintenance Management System

| Field | Value |
|---|---|
| Document ID | FMMS-SDD-001 |
| Version | 1.0 |
| Status | Draft |
| Standard | IEEE Std 1016-2009 |
| Date | 2026-08-16 |
| Author | Warut Mumchanda |
| Traces from | [01-SRS.md](01-SRS.md), [02-System-Analysis.md](02-System-Analysis.md) |

---

## 1. Introduction

This document describes *how* FMMS is built: architecture, component decomposition, data design, interface contracts, state machines, deployment topology, and the reasoning behind the significant decisions.

---

## 2. Architectural Design

### 2.1 Architectural style

A **four-layer, event-driven pipeline** with an edge-computing tier.

| Layer | Responsibility | Technology |
|---|---|---|
| **L1 — Shop Floor** | Physical machines and PLCs; source of raw signals | Mitsubishi Q / FX / iQ-R, Ethernet/PROFINET |
| **L2 — Edge** | Protocol adaptation, unit conversion, early threshold detection, buffering, store-and-forward | Node-RED |
| **L3 — Application** | Ingestion, alert evaluation, work-order domain, analytics, identity | .NET Core 8, SQL Server, time-series store |
| **L4 — Presentation** | Real-time dashboard, work-order UI, reporting | React SPA, SignalR client |

The tiers exist for a specific reason each. **L2 exists** because polling PLCs at 1 Hz across a plant network from a central server is fragile and because threshold detection must survive a backend outage (FR-AL-020). **L3 is layered internally** (API → Application → Domain → Infrastructure) so that the time-series store can be swapped without touching domain logic (NFR-MNT-010).

### 2.2 Layer diagram

```mermaid
flowchart TB
    subgraph L1["L1 · Shop Floor — Physical"]
        CP["Curing Press CP-001<br/>Mitsubishi Q-Series<br/>Modbus TCP"]
        EX["Extruder EX-002<br/>Mitsubishi FX-Series<br/>Modbus TCP"]
        BM["Banbury Mixer BM-001<br/>Mitsubishi iQ-R<br/>OPC-UA"]
    end

    subgraph L2["L2 · Edge — Node-RED Gateway"]
        IN["Protocol Input Nodes<br/>Modbus / OPC-UA · poll 1s"]
        CONV["Unit Converter<br/>raw x factor + offset"]
        THR["Threshold Pre-check<br/>local rule cache"]
        BUF["Buffer + Durable Spool<br/>batch 5s · 30 min retention"]
        OUT["HTTPS / MQTT Publisher<br/>TLS 1.3 · gzip"]
        IN --> CONV --> THR --> BUF --> OUT
    end

    subgraph L3["L3 · Application — .NET Core 8"]
        direction TB
        subgraph API_L["API Layer"]
            IOTC["IoTController"]
            WOC["WorkOrderController"]
            MC["MachineController"]
            AC["AnalyticsController"]
            AUTHC["AuthController"]
            HUB["MonitoringHub · SignalR"]
        end
        subgraph APP_L["Application Layer"]
            INGS["IngestionService"]
            ALS["AlertEngine"]
            WOS["WorkOrderService"]
            SCHS["SchedulingService"]
            ANS["AnalyticsService"]
            NOTS["NotificationService"]
            IDS["IdentityService"]
        end
        subgraph DOM_L["Domain Layer"]
            ENT["Entities · Value Objects<br/>Business Rules BR-01…BR-15"]
        end
        subgraph INF_L["Infrastructure Layer"]
            REPO["Repositories · EF Core"]
            TSW["TimeSeriesWriter"]
            MSG["Outbox / Queue"]
        end
        API_L --> APP_L --> DOM_L
        APP_L --> INF_L
    end

    subgraph DATA["Persistence"]
        SQL[("SQL Server<br/>Machines · Alerts<br/>WorkOrders · Users<br/>AuditLog")]
        TSDB[("Time-Series DB<br/>sensor_readings<br/>trend_rollups<br/>anomaly_log")]
    end

    subgraph L4["L4 · Presentation — React SPA"]
        DASH["Real-time Monitoring"]
        WOUI["Work Order Management"]
        RPT["Analytics & Reports"]
    end

    subgraph EXTSVC["External Services"]
        LINE["LINE Messaging API"]
        SMTP["SMTP Relay"]
    end

    CP --> IN
    EX --> IN
    BM --> IN
    OUT -->|"POST /api/v1/iot/readings<br/>JSON · TLS 1.3"| IOTC
    INF_L --> SQL
    INF_L --> TSDB
    API_L -->|"REST · JWT"| L4
    HUB -.->|"WebSocket push"| L4
    NOTS --> LINE
    NOTS --> SMTP

    style L1 fill:#3d2817,stroke:#c98b3a,color:#fff
    style L2 fill:#1a3d2e,stroke:#4ac98b,color:#fff
    style L3 fill:#1e3a5f,stroke:#4a90d9,color:#fff
    style L4 fill:#3d1e3f,stroke:#c94ad9,color:#fff
    style DATA fill:#2a2a35,stroke:#888,color:#fff
```

### 2.3 Architectural decisions

| ID | Decision | Rationale | Rejected alternative |
|---|---|---|---|
| **AD-01** | Edge gateway performs unit conversion and threshold pre-check | Detection survives a backend outage (FR-AL-020); central server is not burdened with 1 Hz polling across the plant network | Direct PLC→backend polling — brittle across the firewall, and a backend restart blinds the plant |
| **AD-02** | Backend re-evaluates thresholds authoritatively | The edge holds a cached rule set that can be stale; the backend is the system of record (FR-AL-030) | Trusting the edge verdict — a rule change would apply inconsistently until every gateway refreshed |
| **AD-03** | Split persistence: relational + time-series | Readings are append-only, high-volume, time-ordered, and queried by range; work orders are transactional and relational. One engine serves both badly | Everything in SQL Server — 43 M rows/day makes range queries and retention policy painful |
| **AD-04** | Alert and WorkOrder are distinct aggregates | Enables deduplication (BR-07) and keeps MTBF counting failures, not signal excursions | Alert-as-work-order — corrupts every analytics figure |
| **AD-05** | Transactional outbox for notifications | A work order must never be lost because LINE was down; notification is retried independently of the domain transaction | Direct synchronous call — couples domain commit to an external service's availability |
| **AD-06** | SignalR push, not client polling | 50 concurrent clients × 5 s polling = 10 req/s of mostly-unchanged data; push delivers sub-second updates at lower cost | Polling — wasteful and slower |
| **AD-07** | Optimistic concurrency (`rowversion`) on WorkOrder | Two supervisors assigning simultaneously must not silently overwrite each other (UC-04 ext. 6a) | Last-write-wins — unacceptable for assignment of safety-relevant work |
| **AD-08** | Idempotent ingestion keyed on (machine, channel, timestamp) | Gateway replay after outage (FR-DA-040) would otherwise double-count readings and corrupt trends | At-most-once delivery — loses data, which is worse |
| **AD-09** | Read-only shop-floor integration, enforced by network segmentation *and* absence of any write code path | Defence in depth for constraint C-01; a configuration mistake alone must not enable a PLC write | Application-level permission check only — one bug away from writing a setpoint |

---

## 3. Component Design

### 3.1 Edge Gateway (Node-RED)

| Node | Function |
|---|---|
| `modbus-read` / `opcua-client` | Poll registers/nodes per channel at the configured interval |
| `fn-convert` | Apply per-channel `scalingFactor` and `offset`; attach quality flag |
| `fn-range-guard` | Tag readings outside the configured raw range as `UNCERTAIN` |
| `fn-threshold` | Evaluate the cached rule set; set preliminary status |
| `buffer-store` | In-memory batch, backed by a durable file spool for outage replay |
| `http-request` / `mqtt-out` | Publish batch over TLS with gateway API key |
| `fn-health` | Emit gateway heartbeat every 30 s; raise gateway alert on PLC read failure > 10 s |

Rule cache refreshes from `GET /api/v1/config/rules?since=` every 60 s, satisfying FR-AD-050.

**Batch payload**

```json
{
  "gatewayId": "GW-LINE1-01",
  "sentAt": "2026-08-16T07:30:05.000Z",
  "readings": [
    {
      "machineCode": "CP-001",
      "channelCode": "TEMP_MOLD",
      "recordedAt": "2026-08-16T07:30:00.000Z",
      "value": 208.5,
      "unit": "C",
      "quality": "GOOD",
      "edgeStatus": "CRITICAL"
    },
    {
      "machineCode": "CP-001",
      "channelCode": "PRESSURE_MAIN",
      "recordedAt": "2026-08-16T07:30:00.000Z",
      "value": 198.2,
      "unit": "bar",
      "quality": "GOOD",
      "edgeStatus": "NORMAL"
    }
  ]
}
```

### 3.2 Application layer components

| Component | Responsibility | Key collaborators |
|---|---|---|
| **IngestionService** | Authenticate batch, validate schema, resolve master data, deduplicate, persist readings | `TimeSeriesWriter`, `AlertEngine` |
| **AlertEngine** | Authoritative threshold evaluation, persistence/clear counting, alert lifecycle, severity assignment | `WorkOrderService`, `NotificationService`, `MonitoringHub` |
| **WorkOrderService** | Work-order aggregate: creation, deduplication (BR-07), assignment, status transitions, SLA, history | `NotificationService`, `AnalyticsService` |
| **SchedulingService** | Time-triggered: preventive work-order generation, SLA escalation, retention/downsampling jobs | `WorkOrderService` |
| **AnalyticsService** | MTBF, MTTR, availability, downtime, breakdown trends; maintains rollup aggregates | Time-series store, SQL |
| **NotificationService** | Outbox consumer; LINE and SMTP dispatch with retry and dead-lettering | External APIs |
| **IdentityService** | Authentication, JWT issuance and refresh, RBAC evaluation | SQL |
| **MonitoringHub** | SignalR hub; broadcasts state changes to role-scoped groups | All services |

### 3.3 Domain class design

```mermaid
classDiagram
    class Machine {
        +Guid Id
        +string MachineCode
        +string Name
        +int CriticalityLevel
        +MachineStatus Status
        +DateTime? LastSeenAt
        +IReadOnlyList~SensorChannel~ Channels
        +bool IsStale(TimeSpan)
        +void ApplyReading(Reading)
        +void MarkOffline()
    }

    class SensorChannel {
        +Guid Id
        +string ChannelCode
        +MetricType Metric
        +string Unit
        +decimal ScalingFactor
        +decimal Offset
        +int PollingIntervalMs
        +decimal ToEngineeringUnits(int raw)
    }

    class ThresholdRule {
        +Guid Id
        +ComparisonOperator Operator
        +decimal WarningValue
        +decimal CriticalValue
        +int PersistCount
        +int ClearCount
        +int Version
        +DateTime EffectiveFrom
        +DateTime? EffectiveTo
        +AlertSeverity? Evaluate(decimal)
        +bool IsActiveAt(DateTime)
    }

    class Reading {
        +Guid ChannelId
        +DateTime RecordedAt
        +decimal Value
        +Quality Quality
        +bool IsAuthoritative()
    }

    class Alert {
        +Guid Id
        +Guid ChannelId
        +AlertSeverity Severity
        +AlertState State
        +DateTime TriggeredAt
        +decimal TriggerValue
        +int ConsecutiveBreaches
        +DateTime? AcknowledgedAt
        +DateTime? ClearedAt
        +void RegisterBreach(Reading)
        +void RegisterInRange(Reading)
        +void Acknowledge(UserId)
        +bool ShouldRaiseWorkOrder()
    }

    class WorkOrder {
        +Guid Id
        +string WorkOrderNo
        +Guid MachineId
        +Guid? AlertId
        +WorkOrderType Type
        +Priority Priority
        +WorkOrderStatus Status
        +DateTime SlaDueAt
        +DateTime? StartedAt
        +DateTime? CompletedAt
        +byte[] RowVersion
        +void Assign(UserId, UserId actor)
        +void Start(UserId actor)
        +void Hold(string reason, UserId actor)
        +void Complete(RootCause, string, UserId actor)
        +void Close(UserId actor)
        +void Cancel(string reason, UserId actor)
        +TimeSpan RepairDuration()
        +bool IsSlaBreached(DateTime now)
    }

    class WorkOrderHistory {
        +Guid Id
        +WorkOrderStatus FromStatus
        +WorkOrderStatus ToStatus
        +Guid ChangedBy
        +DateTime ChangedAt
        +string Note
    }

    class MaintenanceSchedule {
        +Guid Id
        +Guid MachineId
        +IntervalType IntervalType
        +int IntervalValue
        +int LeadTimeDays
        +DateTime NextDueAt
        +bool IsDue(DateTime)
        +void AdvanceFrom(DateTime)
    }

    class User {
        +Guid Id
        +string Username
        +string PasswordHash
        +Guid RoleId
        +bool IsActive
        +void Deactivate()
    }

    class Role {
        +Guid Id
        +string Name
        +IReadOnlyList~Permission~ Permissions
        +bool Can(Permission)
    }

    Machine "1" *-- "1..*" SensorChannel
    SensorChannel "1" o-- "0..*" ThresholdRule
    SensorChannel "1" ..> "0..*" Reading
    ThresholdRule "1" ..> "0..*" Alert
    Alert "0..*" --> "0..1" WorkOrder
    Machine "1" --> "0..*" WorkOrder
    WorkOrder "1" *-- "1..*" WorkOrderHistory
    WorkOrder "0..*" --> "0..1" User : assignedTo
    Machine "1" --> "0..*" MaintenanceSchedule
    MaintenanceSchedule "1" ..> "0..*" WorkOrder
    User "0..*" --> "1" Role
```

Aggregate roots are `Machine`, `Alert`, `WorkOrder`, `MaintenanceSchedule`, and `User`. `WorkOrderHistory` is owned by the `WorkOrder` aggregate — it is never written independently, which is what makes the audit trail trustworthy.

`Alert.ShouldRaiseWorkOrder()` returns true when `Severity = CRITICAL`, or when `Severity = WARNING` and `ConsecutiveBreaches` has reached the escalate-count (FR-AL-065, default 5 — the same field already used for the clear-count check, read in the opposite direction). No new field was needed for this: the existing `ConsecutiveBreaches` counter already tracks exactly what the escalation rule needs.

---

## 4. State Machines

### 4.1 Work order

```mermaid
stateDiagram-v2
    [*] --> NEW : created (auto / preventive / manual)
    NEW --> ASSIGNED : assign(technician)
    NEW --> CANCELLED : cancel(reason)
    ASSIGNED --> IN_PROGRESS : start()
    ASSIGNED --> ASSIGNED : reassign(technician)
    ASSIGNED --> CANCELLED : cancel(reason)
    IN_PROGRESS --> ON_HOLD : hold(reason)<br/>SLA clock pauses
    ON_HOLD --> IN_PROGRESS : resume()<br/>SLA clock resumes
    IN_PROGRESS --> COMPLETED : complete(rootCause, action)
    IN_PROGRESS --> CANCELLED : cancel(reason)
    COMPLETED --> IN_PROGRESS : reject(reason)
    COMPLETED --> CLOSED : close()
    CLOSED --> [*]
    CANCELLED --> [*]

    note right of ON_HOLD
        Held time is excluded from
        RepairDuration and from SLA
        elapsed time (BR-08)
    end note

    note right of CLOSED
        Terminal. Triggers alert
        resolution and MTBF/MTTR
        recalculation (BR-10)
    end note
```

### 4.2 Alert

```mermaid
stateDiagram-v2
    [*] --> PENDING : first breaching reading
    PENDING --> PENDING : breach continues<br/>(count < persistCount)
    PENDING --> [*] : value returns in range<br/>transient — no alert raised
    PENDING --> ACTIVE : persistCount reached<br/>(BR-02)
    ACTIVE --> ACTIVE : further breaches update<br/>(no duplicate — BR-04)
    ACTIVE --> ACKNOWLEDGED : acknowledge(supervisor)
    ACTIVE --> CLEARING : value returns in range
    ACKNOWLEDGED --> CLEARING : value returns in range
    CLEARING --> ACTIVE : breach resumes<br/>before clearCount
    CLEARING --> CLEARED : clearCount reached<br/>(BR-03)
    ACTIVE --> SUPPRESSED : maintenance window opens
    SUPPRESSED --> ACTIVE : window closes, still breaching
    SUPPRESSED --> CLEARED : window closes, in range
    CLEARED --> [*]
```

### 4.3 Machine status

```mermaid
stateDiagram-v2
    [*] --> RUNNING
    RUNNING --> WARNING : warning threshold breached
    WARNING --> RUNNING : value normalises
    WARNING --> ALARM : critical threshold breached
    RUNNING --> ALARM : critical threshold breached
    ALARM --> DOWN : operator/technician marks stopped
    ALARM --> RUNNING : condition cleared, no stoppage
    DOWN --> MAINTENANCE : work order started
    MAINTENANCE --> RUNNING : work order closed, condition clear
    RUNNING --> MAINTENANCE : preventive work order started
    MAINTENANCE --> RUNNING : preventive work completed
    RUNNING --> OFFLINE : no reading for 3 polling intervals
    WARNING --> OFFLINE : no reading for 3 polling intervals
    ALARM --> OFFLINE : no reading for 3 polling intervals
    OFFLINE --> RUNNING : readings resume

    note right of OFFLINE
        Last-known values are shown
        explicitly marked stale — never
        presented as current (FR-MO-050)
    end note

    note right of DOWN
        Only this state accrues
        downtime for analytics (BR-11)
    end note
```

---

## 5. Data Design

### 5.1 Relational schema (SQL Server)

```mermaid
erDiagram
    ROLES ||--o{ USERS : "assigned to"
    USERS ||--o| TECHNICIAN_PROFILES : "extends"
    USERS ||--o{ WORK_ORDERS : "assigned"
    USERS ||--o{ WORK_ORDER_HISTORY : "actor"
    USERS ||--o{ AUDIT_LOG : "actor"

    PRODUCTION_STAGES ||--o{ MACHINES : "hosts"
    MACHINE_TYPES ||--o{ MACHINES : "classifies"
    MACHINES ||--|{ SENSOR_CHANNELS : "exposes"
    MACHINES ||--o{ WORK_ORDERS : "subject of"
    MACHINES ||--o{ MAINTENANCE_SCHEDULES : "governed by"
    MACHINES ||--o{ MACHINE_STATUS_HISTORY : "logs"

    SENSOR_CHANNELS ||--o{ THRESHOLD_RULES : "governed by"
    THRESHOLD_RULES ||--o{ ALERTS : "raises"
    SENSOR_CHANNELS ||--o{ ALERTS : "source of"

    ALERTS }o--o| WORK_ORDERS : "triggers"
    WORK_ORDERS ||--|{ WORK_ORDER_HISTORY : "audit trail"
    WORK_ORDERS ||--o{ WORK_ORDER_ATTACHMENTS : "has"
    WORK_ORDERS ||--o{ NOTIFICATIONS : "dispatches"
    ALERTS ||--o{ NOTIFICATIONS : "dispatches"
    MAINTENANCE_SCHEDULES ||--o{ WORK_ORDERS : "generates"
    ROOT_CAUSE_CATEGORIES ||--o{ WORK_ORDERS : "classifies"
    GATEWAYS ||--o{ MACHINES : "polls"

    MACHINES {
        uniqueidentifier MachineId PK
        nvarchar MachineCode UK "CP-001"
        nvarchar Name
        uniqueidentifier MachineTypeId FK
        uniqueidentifier StageId FK
        uniqueidentifier GatewayId FK
        tinyint CriticalityLevel "1=most critical"
        nvarchar PlcModel
        nvarchar Protocol "MODBUS_TCP | OPC_UA"
        nvarchar IpAddress
        nvarchar CurrentStatus
        datetime2 LastSeenAt
        bit IsActive
    }

    SENSOR_CHANNELS {
        uniqueidentifier ChannelId PK
        uniqueidentifier MachineId FK
        nvarchar ChannelCode UK "TEMP_MOLD"
        nvarchar MetricType
        nvarchar Unit
        int RegisterAddress
        decimal ScalingFactor
        decimal Offset
        int RawMin
        int RawMax
        int PollingIntervalMs
        bit IsActive
    }

    THRESHOLD_RULES {
        uniqueidentifier RuleId PK
        uniqueidentifier ChannelId FK
        nvarchar Operator "GT | LT | OUTSIDE"
        decimal WarningValue
        decimal CriticalValue
        int PersistCount
        int ClearCount
        int Version
        datetime2 EffectiveFrom
        datetime2 EffectiveTo
        bit IsActive
    }

    ALERTS {
        uniqueidentifier AlertId PK
        uniqueidentifier ChannelId FK
        uniqueidentifier RuleId FK
        uniqueidentifier MachineId FK
        nvarchar Severity "WARNING | CRITICAL"
        nvarchar State
        datetime2 TriggeredAt
        decimal TriggerValue
        uniqueidentifier AcknowledgedBy FK
        datetime2 AcknowledgedAt
        datetime2 ClearedAt
    }

    WORK_ORDERS {
        uniqueidentifier WorkOrderId PK
        nvarchar WorkOrderNo UK "WO-202608-0142"
        uniqueidentifier MachineId FK
        uniqueidentifier AlertId FK
        uniqueidentifier ScheduleId FK
        nvarchar Type "CORRECTIVE | PREVENTIVE"
        nvarchar Priority
        nvarchar Status
        nvarchar Title
        nvarchar Description
        uniqueidentifier CreatedBy FK
        datetime2 CreatedAt
        uniqueidentifier AssignedTo FK
        datetime2 AssignedAt
        datetime2 SlaDueAt
        datetime2 StartedAt
        datetime2 CompletedAt
        int HeldMinutes
        int DowntimeMinutes
        uniqueidentifier RootCauseId FK
        nvarchar ActionTaken
        rowversion RowVersion
    }

    WORK_ORDER_HISTORY {
        bigint HistoryId PK
        uniqueidentifier WorkOrderId FK
        nvarchar FromStatus
        nvarchar ToStatus
        uniqueidentifier ChangedBy FK
        datetime2 ChangedAt
        nvarchar Note
    }

    MAINTENANCE_SCHEDULES {
        uniqueidentifier ScheduleId PK
        uniqueidentifier MachineId FK
        nvarchar IntervalType "DAYS | RUNTIME_HOURS"
        int IntervalValue
        int LeadTimeDays
        datetime2 LastExecutedAt
        datetime2 NextDueAt
        bit IsActive
    }

    USERS {
        uniqueidentifier UserId PK
        nvarchar Username UK
        nvarchar PasswordHash
        nvarchar FullName
        nvarchar Email
        nvarchar LineUserId
        uniqueidentifier RoleId FK
        nvarchar PreferredLanguage
        bit IsActive
        datetime2 CreatedAt
    }

    AUDIT_LOG {
        bigint AuditId PK
        uniqueidentifier UserId FK
        nvarchar EntityType
        nvarchar EntityId
        nvarchar Action
        nvarchar BeforeJson
        nvarchar AfterJson
        nvarchar SourceIp
        datetime2 OccurredAt
    }
```

### 5.2 Time-series schema

Relational tables hold *facts about events*; the time-series store holds *the signal itself*.

| Measurement | Tags (indexed) | Fields | Retention |
|---|---|---|---|
| `sensor_readings` | `machine_code`, `channel_code`, `metric_type`, `stage` | `value` (float), `quality` (string) | 90 days at full resolution (NFR-DAT-010) |
| `trend_rollup_1m` | same | `mean`, `min`, `max`, `count` | 3 years (NFR-DAT-020) |
| `trend_rollup_1h` | same | `mean`, `min`, `max`, `count` | 3 years |
| `anomaly_log` | `machine_code`, `channel_code` | `deviation`, `rule_version` | 3 years |

Downsampling runs as a continuous query at 02:00 local time; the deletion of expired raw data is a separate job that runs only after the rollup for that window is confirmed written.

### 5.3 Indexing and partitioning

| Table | Index | Purpose |
|---|---|---|
| `WORK_ORDERS` | `IX_WO_Status_Priority_SlaDueAt` | Supervisor queue sort (UC-04 step 1) |
| `WORK_ORDERS` | `IX_WO_MachineId_Status` filtered on open statuses | BR-07 duplicate check on the hot path of UC-03 |
| `WORK_ORDERS` | `IX_WO_AssignedTo_Status` | Technician's own queue |
| `ALERTS` | `IX_Alert_ChannelId_State` filtered on `State = 'ACTIVE'` | BR-04 active-alert lookup, executed on every reading |
| `ALERTS` | `IX_Alert_MachineId_TriggeredAt DESC` | Machine history view |
| `WORK_ORDER_HISTORY` | `IX_WOH_WorkOrderId_ChangedAt` | Audit trail rendering |
| `AUDIT_LOG` | Monthly partition on `OccurredAt` | 7-year retention without degrading writes |

The two filtered indexes matter disproportionately: they sit on the path executed 500 times per second at full scale.

### 5.4 Enumerations

| Enum | Values |
|---|---|
| `MachineStatus` | `RUNNING`, `WARNING`, `ALARM`, `DOWN`, `MAINTENANCE`, `OFFLINE` |
| `Quality` | `GOOD`, `BAD`, `UNCERTAIN` |
| `AlertSeverity` | `WARNING`, `CRITICAL` |
| `AlertState` | `PENDING`, `ACTIVE`, `ACKNOWLEDGED`, `CLEARING`, `CLEARED`, `SUPPRESSED` |
| `WorkOrderType` | `CORRECTIVE`, `PREVENTIVE` |
| `WorkOrderStatus` | `NEW`, `ASSIGNED`, `IN_PROGRESS`, `ON_HOLD`, `COMPLETED`, `CLOSED`, `CANCELLED` |
| `Priority` | `URGENT`, `HIGH`, `MEDIUM`, `LOW` |
| `MetricType` | `TEMPERATURE`, `PRESSURE`, `VIBRATION`, `CURRENT`, `SPEED`, `POWER` |

---

## 6. Interface Design

### 6.1 REST API

Base path `/api/v1`. All responses are JSON. All endpoints except `/auth/login` require a bearer JWT.

| Method | Path | Role | Description |
|---|---|---|---|
| `POST` | `/auth/login` | — | Authenticate; returns access + refresh token |
| `POST` | `/auth/refresh` | any | Exchange refresh token |
| `POST` | `/iot/readings` | Gateway | Ingest reading batch (UC-14) |
| `GET` | `/config/rules?since=` | Gateway | Pull threshold rule cache |
| `GET` | `/machines` | any | List machines with current status |
| `GET` | `/machines/{id}` | any | Machine detail with channels |
| `GET` | `/machines/status` | any | Dashboard snapshot |
| `GET` | `/machines/{id}/readings?channel=&from=&to=&resolution=` | any | Trend data |
| `GET` | `/machines/{id}/history` | any | Alert + work-order history (UC-07) |
| `POST` | `/machines` | Admin | Create machine (UC-10) |
| `PUT` | `/machines/{id}` | Admin | Update machine |
| `GET` | `/alerts?state=&severity=` | any | Alert list |
| `POST` | `/alerts/{id}/acknowledge` | Supervisor | Acknowledge (UC-02) |
| `GET` | `/workorders?status=&priority=&machineId=&assignedTo=&from=&to=` | any | Filtered queue (FR-WO-120) |
| `GET` | `/workorders/{id}` | any | Detail with history |
| `POST` | `/workorders` | Supervisor, Technician | Manual creation (UC-16) |
| `POST` | `/workorders/{id}/assign` | Supervisor | Assign (UC-04) |
| `POST` | `/workorders/{id}/start` | Technician | Start work |
| `POST` | `/workorders/{id}/hold` | Technician | Place on hold |
| `POST` | `/workorders/{id}/complete` | Technician | Complete (UC-06) |
| `POST` | `/workorders/{id}/close` | Supervisor | Close (UC-06) |
| `POST` | `/workorders/{id}/attachments` | Technician | Upload photo |
| `GET` | `/analytics/mtbf?machineId=&from=&to=` | Manager, Supervisor | MTBF (FR-AN-010) |
| `GET` | `/analytics/mttr?...` | Manager, Supervisor | MTTR (FR-AN-020) |
| `GET` | `/analytics/availability?...` | Manager, Supervisor | Availability (FR-AN-030) |
| `GET` | `/analytics/downtime?groupBy=` | Manager, Supervisor | Downtime breakdown |
| `GET` | `/analytics/export?report=&format=pdf\|xlsx` | Manager | Export (UC-09) |
| `GET`/`POST`/`PUT` | `/threshold-rules` | Admin, Supervisor | Rule management (UC-11) |
| `GET`/`POST`/`PUT` | `/users` | Admin | User management (UC-12) |
| `GET`/`POST`/`PUT` | `/schedules` | Supervisor, Admin | Preventive schedules (UC-13) |

**Ingestion response (partial success, FR-DA-060)**

```json
{
  "batchId": "b7f3a2c1-...",
  "accepted": 2,
  "duplicates": 1,
  "rejected": [
    {
      "index": 3,
      "machineCode": "XX-999",
      "reason": "UNKNOWN_MACHINE",
      "detail": "Machine code not found; reading quarantined"
    }
  ]
}
```

**Error envelope**

```json
{
  "error": {
    "code": "WO_INVALID_TRANSITION",
    "message": "Cannot close a work order in status ASSIGNED",
    "correlationId": "0HN7...",
    "details": { "currentStatus": "ASSIGNED", "attempted": "CLOSED" }
  }
}
```

### 6.2 SignalR hub — `/hubs/monitoring`

| Event | Payload | Recipients |
|---|---|---|
| `MachineStatusChanged` | `{ machineCode, status, changedAt }` | all authenticated |
| `ReadingUpdated` | `{ machineCode, channelCode, value, quality, recordedAt }` | all authenticated |
| `AlertRaised` | `{ alertId, machineCode, channelCode, severity, triggerValue }` | Supervisor, Manager |
| `AlertCleared` | `{ alertId, clearedAt }` | Supervisor, Manager |
| `WorkOrderCreated` | `{ workOrderId, workOrderNo, machineCode, priority }` | Supervisor |
| `WorkOrderChanged` | `{ workOrderId, status, assignedTo }` | Supervisor + assignee |
| `SlaBreached` | `{ workOrderId, workOrderNo, breachedAt }` | Supervisor, Manager |

Clients join role-scoped groups on connect. A technician receives events for their own work orders only — authorisation is applied at the hub, not at the client (NFR-SEC-040).

---

## 7. Presentation Design

| View | Route | Primary user | Key elements |
|---|---|---|---|
| Dashboard | `/` | all | Machine status grid, active-alert panel, KPI strip |
| Machine detail | `/machines/:code` | all | Live gauges with threshold bands, trend chart, open work orders |
| Work-order queue | `/workorders` | Supervisor | Sortable/filterable table, SLA countdown, bulk assign |
| Work-order detail | `/workorders/:no` | all | Alert context, history timeline, action buttons, attachments |
| My work | `/my-work` | Technician | Mobile-first card list, one-tap status advance |
| Analytics | `/analytics` | Manager | MTBF/MTTR charts, downtime Pareto, export |
| Administration | `/admin/*` | Administrator | Machines, channels, rules, users, audit log |

**Mobile technician flow (NFR-USA-010).** `/my-work` is designed for one-handed operation with gloves: cards sized for a 44 px minimum touch target, status advanced by a single primary button per card, and no free-text entry required until completion. Completion asks for a root cause via a picker, not a keyboard.

**Offline handling (C-05).** The technician client queues status transitions in IndexedDB while disconnected and replays them on reconnect, preserving the local action timestamp rather than the sync timestamp — otherwise every MTTR figure would silently inherit the Wi-Fi dead zone near the curing presses.

---

## 8. Deployment Design

```mermaid
flowchart TB
    subgraph SF["Shop Floor Network — VLAN 10, isolated"]
        M1["Curing Press CP-001"]
        M2["Extruder EX-002"]
        M3["Banbury Mixer BM-001"]
        GW["Edge Gateway<br/>Industrial PC · UPS-backed<br/>Node-RED (Docker)"]
        M1 -->|Modbus TCP| GW
        M2 -->|Modbus TCP| GW
        M3 -->|OPC-UA| GW
    end

    FW{{"Firewall<br/>egress 443 only<br/>one-way: floor → server"}}

    subgraph SRV["Server Network — VLAN 20"]
        LB["Reverse Proxy<br/>NGINX · TLS 1.3 termination"]
        subgraph APP["Application Tier"]
            A1["FMMS API<br/>.NET 8 container"]
            A2["FMMS API<br/>.NET 8 container"]
            WK["Background Worker<br/>Scheduler · Outbox · Retention"]
        end
        subgraph DBT["Data Tier"]
            SQL[("SQL Server 2022<br/>daily backup · RPO 24h")]
            TSDB[("Time-Series DB")]
        end
        LB --> A1
        LB --> A2
        A1 --> SQL
        A2 --> SQL
        A1 --> TSDB
        A2 --> TSDB
        WK --> SQL
        WK --> TSDB
    end

    subgraph CLIENTS["Clients — VLAN 30 / Plant Wi-Fi"]
        DESK["Supervisor / Manager<br/>Desktop browser"]
        WALL["Wall display<br/>Shop-floor monitor"]
        MOB["Technician<br/>Mobile browser"]
    end

    subgraph EXT["Internet"]
        LINEAPI["LINE Messaging API"]
        SMTPS["SMTP Relay"]
    end

    GW --> FW --> LB
    DESK --> LB
    WALL --> LB
    MOB --> LB
    WK --> LINEAPI
    WK --> SMTPS

    style SF fill:#3d2817,stroke:#c98b3a,color:#fff
    style SRV fill:#1e3a5f,stroke:#4a90d9,color:#fff
    style CLIENTS fill:#3d1e3f,stroke:#c94ad9,color:#fff
    style FW fill:#5a1e1e,stroke:#d94a4a,color:#fff
```

The firewall rule is one-directional by design: the shop-floor VLAN may open outbound connections to the server VLAN on 443, and nothing may open a connection *into* the shop-floor VLAN. This is the network-level half of AD-09 — even a compromised API server has no route to a PLC.

### 8.1 Environments

| Environment | Purpose | Data |
|---|---|---|
| Development | Feature work | Simulated gateway generating synthetic readings |
| Staging | Integration and UAT | Anonymised copy of production master data; replayed reading traces |
| Production | Live plant | Real gateways |

A **gateway simulator** is a required deliverable, not a nice-to-have: without it, no one can test alert behaviour without physically overheating a curing press.

---

## 9. Security Design

| Concern | Control | Requirement |
|---|---|---|
| Transport | TLS 1.3 everywhere; HTTP redirected, never served | NFR-SEC-010 |
| User authentication | Argon2id password hashing (work factor ≥12); JWT access token 60 min; refresh token 7 days, revocable | NFR-SEC-020/030 |
| Gateway authentication | Per-gateway API key or mTLS client certificate; ingestion endpoint reachable only from VLAN 10 | NFR-SEC-050, FR-CI-020 |
| Authorisation | Server-side policy check on every endpoint and every hub method; client role checks are cosmetic only | NFR-SEC-040 |
| Injection | EF Core parameterised queries exclusively; no dynamic SQL | NFR-SEC-060 |
| PLC write prevention | No write code path exists in any layer; enforced additionally by one-way firewall rule | NFR-SEC-080, C-01, AD-09 |
| Audit | Every configuration change and authentication event logged with actor, source IP, before/after | NFR-SEC-070, FR-AD-060 |
| Secrets | Injected via environment/secret store; never committed to source control | NFR-MNT-060 |
| Rate limiting | Per-gateway and per-user token bucket; 429 with `Retry-After` | FR-DA-080 |

### 9.1 Threat notes

| Threat | Mitigation |
|---|---|
| Forged readings suppressing a real alarm | Gateway authentication + idempotency key + quality flags; readings from unregistered gateways are rejected and logged |
| Stale data presented as live | `LastSeenAt` staleness check drives `OFFLINE` status; last-known values are explicitly marked (FR-MO-050) |
| Alert fatigue causing real alarms to be ignored | Persistence counting (BR-02), deduplication (BR-04, BR-07), and severity separation are all alert-volume controls, not just correctness controls |
| Insider tampering with history to improve MTTR | `WORK_ORDER_HISTORY` is append-only and owned by the aggregate; `AUDIT_LOG` records before/after on every configuration change |

---

## 10. Cross-Cutting Concerns

| Concern | Approach |
|---|---|
| **Logging** | Structured logs (Serilog) with a correlation ID propagated from the ingestion batch through alert creation to work order — one ID traces a physical event to the human work it caused (NFR-MNT-050) |
| **Configuration** | Externalised; threshold rules and machine master data are runtime data, never code (NFR-MNT-020) |
| **Error handling** | Domain exceptions map to typed error codes; unhandled exceptions return a correlation ID and never leak stack traces |
| **Validation** | FluentValidation at the API boundary; invariants enforced inside domain entities so no path can bypass them |
| **Time** | UTC everywhere internally; conversion to plant-local time occurs only at presentation (FR-CI-040) |
| **Health** | `/health/live` and `/health/ready`; gateway heartbeat monitored, with absence raising a system alert (NFR-REL-050) |
| **Testing** | Unit tests on domain rules BR-01…BR-15; integration tests on the ingestion→alert→work-order path; ≥70% coverage on domain and service layers (NFR-MNT-040) |

---

## 11. Design Traceability

| Design element | Satisfies |
|---|---|
| Edge Gateway (§3.1) | FR-DA-010…050, FR-AL-020, FR-HW-010…040, NFR-REL-020 |
| Ingestion Service (§3.2) | FR-DA-060…080, FR-SI-010, NFR-PERF-030 |
| Alert Engine (§3.2, §4.2) | FR-AL-010…100, NFR-PERF-020 |
| WorkOrder Service (§3.3, §4.1) | FR-WO-010…130 |
| Scheduling Service (§3.2) | FR-PM-010…040, FR-WO-130, NFR-DAT-040 |
| Analytics Service (§3.2) | FR-AN-010…080, NFR-PERF-050 |
| SignalR Hub (§6.2) | FR-MO-060, FR-SI-030, FR-UI-030 |
| Split persistence (§5.1, §5.2) | NFR-PERF-050/060, NFR-DAT-010…030, NFR-MNT-010 |
| Indexing plan (§5.3) | NFR-PERF-020/030/050 |
| Presentation design (§7) | FR-UI-010…040, FR-MO-010…050, NFR-USA-010…060 |
| Deployment topology (§8) | C-03, NFR-REL-010, NFR-SEC-050 |
| Security design (§9) | NFR-SEC-010…080, C-01 |

---

## Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-08-16 | Warut Mumchanda | Initial design description |
