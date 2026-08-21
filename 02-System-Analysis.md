# System Analysis
## FMMS — Factory Maintenance Management System

| Field | Value |
|---|---|
| Document ID | FMMS-SA-001 |
| Version | 1.0 |
| Status | Draft |
| Notation | UML 2.5 |
| Date | 2026-08-16 |
| Author | Warut Mumchanda |
| Traces from | [01-SRS.md](01-SRS.md) |

---

## 1. Purpose

This document models *what the system does and how it behaves*, independently of technology. It bridges the requirements in the SRS to the implementation described in [03-System-Design.md](03-System-Design.md).

Contents: actor model (§2), use case model (§3), expanded use case specifications (§4), domain model (§5), behavioural models (§6–7), and business rules (§8).

---

## 2. Actor Model

| Actor | Type | Description |
|---|---|---|
| **Supervisor** | Primary, human | Owns line maintenance outcomes. Monitors status, acknowledges alerts, assigns and closes out work orders, maintains threshold rules. |
| **Technician** | Primary, human | Executes maintenance. Receives assignments, updates progress, records root cause and action taken. |
| **Manager** | Primary, human | Consumes analytics. Reviews MTBF/MTTR and downtime trends to direct budget and staffing. |
| **Administrator** | Primary, human | Maintains master data — machines, sensor channels, users, roles. |
| **Edge Gateway** | Primary, system | Node-RED instance that polls PLCs and pushes normalised readings. Initiates UC-14. |
| **Scheduler** | Primary, system | Internal time-triggered actor. Initiates preventive work-order generation and SLA escalation. |
| **Notification Service** | Secondary, system | LINE Messaging API and SMTP relay. Receives outbound notifications. |
| **PLC** | Secondary, system | Source of raw signals. Read-only from the system's perspective (constraint C-01). |

**Role inheritance.** Supervisor and Manager both inherit the read-only capabilities of a generalised *Viewer*. Administrator does not inherit operational rights: an administrator can configure a threshold but is not, by that fact, authorised to close a work order. Keeping configuration authority separate from operational authority is a deliberate separation-of-duties choice.

---

## 3. Use Case Model

### 3.1 Use case diagram

```mermaid
flowchart LR
    SUP(["Supervisor"])
    TECH(["Technician"])
    MGR(["Manager"])
    ADM(["Administrator"])
    GW(["Edge Gateway"])
    SCH(["Scheduler"])
    NOTIF(["Notification<br/>Service"])

    subgraph FMMS["FMMS System Boundary"]
        UC01["UC-01<br/>Monitor machine status"]
        UC02["UC-02<br/>Acknowledge alert"]
        UC03["UC-03<br/>Auto-create work order"]
        UC04["UC-04<br/>Assign work order"]
        UC05["UC-05<br/>Update repair progress"]
        UC06["UC-06<br/>Complete & close work order"]
        UC07["UC-07<br/>View machine history"]
        UC08["UC-08<br/>Generate analytics report"]
        UC09["UC-09<br/>Export report"]
        UC10["UC-10<br/>Manage machine master data"]
        UC11["UC-11<br/>Configure threshold rules"]
        UC12["UC-12<br/>Manage users & roles"]
        UC13["UC-13<br/>Schedule preventive maintenance"]
        UC14["UC-14<br/>Ingest sensor data"]
        UC15["UC-15<br/>Send notification"]
        UC16["UC-16<br/>Create manual work order"]
    end

    SUP --- UC01
    SUP --- UC02
    SUP --- UC04
    SUP --- UC06
    SUP --- UC11
    SUP --- UC13
    SUP --- UC16
    TECH --- UC01
    TECH --- UC05
    TECH --- UC06
    TECH --- UC07
    TECH --- UC16
    MGR --- UC01
    MGR --- UC08
    MGR --- UC09
    ADM --- UC10
    ADM --- UC11
    ADM --- UC12
    GW --- UC14
    SCH --- UC13
    UC15 --- NOTIF

    UC14 -.->|"«extend»<br/>on threshold breach"| UC03
    UC03 -.->|"«include»"| UC15
    UC02 -.->|"«include»"| UC15
    UC04 -.->|"«include»"| UC15
    UC08 -.->|"«extend»"| UC09
    UC06 -.->|"«include»"| UC07

    style FMMS fill:#0f1e33,stroke:#4a90d9,color:#fff
```

### 3.2 Use case inventory

| ID | Use case | Primary actor | Requirements satisfied |
|---|---|---|---|
| UC-01 | Monitor machine status | Supervisor, Technician, Manager | FR-MO-010…060, FR-UI-030 |
| UC-02 | Acknowledge alert | Supervisor | FR-AL-080, FR-AL-090 |
| UC-03 | Auto-create work order from alert | System (Alert Engine) | FR-WO-010…030, FR-WO-070 |
| UC-04 | Assign work order to technician | Supervisor | FR-WO-060, FR-WO-130 |
| UC-05 | Update repair progress | Technician | FR-WO-040, FR-WO-050, FR-WO-090 |
| UC-06 | Complete and close work order | Technician, Supervisor | FR-WO-080, FR-WO-090, FR-WO-110 |
| UC-07 | View machine maintenance history | Technician, Supervisor | FR-MO-040, FR-WO-120 |
| UC-08 | Generate analytics report | Manager | FR-AN-010…050, FR-AN-080 |
| UC-09 | Export report to PDF/Excel | Manager | FR-AN-060, FR-AN-070 |
| UC-10 | Manage machine master data | Administrator | FR-AD-040, NFR-MNT-020 |
| UC-11 | Configure threshold rules | Administrator, Supervisor | FR-AL-010, FR-AD-050, FR-AD-070 |
| UC-12 | Manage users and roles | Administrator | FR-AD-020, FR-AD-030 |
| UC-13 | Schedule preventive maintenance | Supervisor, Scheduler | FR-PM-010…040 |
| UC-14 | Ingest sensor data | Edge Gateway | FR-DA-010…080, FR-AL-020…070 |
| UC-15 | Send notification | System | FR-AL-090, FR-SI-040 |
| UC-16 | Create manual work order | Supervisor, Technician | FR-WO-100 |

---

## 4. Expanded Use Case Specifications

The four use cases below carry the highest risk and the most business value. The remainder follow conventional CRUD or reporting patterns.

### UC-14 · Ingest Sensor Data

| Field | Value |
|---|---|
| **ID** | UC-14 |
| **Primary actor** | Edge Gateway |
| **Stakeholders** | Supervisor (needs accurate live data), Manager (needs trustworthy history) |
| **Preconditions** | Gateway is registered and holds valid credentials; machine and sensor channels exist in master data |
| **Postconditions** | Readings are persisted; machine status reflects the newest reading; any threshold breach has been evaluated |
| **Trigger** | Gateway buffer interval elapses (default 5 s) |
| **Frequency** | ~12 batches/min per gateway; ~500 readings/s at full scale |

**Main success scenario**

1. Edge Gateway polls each configured PLC register at the channel's polling interval.
2. Gateway converts each raw value to engineering units using the channel's scaling factor and offset.
3. Gateway evaluates local threshold rules and tags each reading with a preliminary status.
4. Gateway appends readings to its in-memory buffer.
5. On buffer interval elapse, Gateway POSTs the batch as JSON over TLS to `/api/v1/iot/readings`.
6. System authenticates the gateway credential.
7. System validates payload schema and rate limit.
8. System resolves each reading's machine and channel against master data.
9. System discards readings whose (machine, channel, timestamp) key already exists — idempotency (FR-DA-070).
10. System persists readings to the time-series store.
11. System re-evaluates authoritative threshold rules for each reading.
12. System updates the machine's current status and last-seen timestamp.
13. System publishes the updated state to connected dashboard clients.
14. System returns HTTP 202 with a per-reading acceptance summary.

**Extensions**

| Step | Condition | Handling |
|---|---|---|
| 1a | PLC unreachable | Gateway marks channel `BAD` quality, retries with exponential backoff, and raises a gateway-level alert after 10 s (FR-HW-040). **The last good value is never re-sent as if current.** |
| 2a | Raw value outside the channel's configured raw range | Reading is tagged `UNCERTAIN` and persisted, but excluded from threshold evaluation. Sensor drift is a maintenance signal, not a process alarm. |
| 5a | Backend unreachable | Gateway writes the batch to local durable storage and retries. On reconnection it replays in timestamp order (FR-DA-040). |
| 6a | Invalid credential | System returns 401, logs the attempt with source address (NFR-SEC-070), and does not process the payload. |
| 7a | Rate limit exceeded | System returns 429 with `Retry-After`. Gateway backs off and buffers. |
| 7b | Schema invalid for some readings | System processes the valid readings and returns 207 listing the rejected ones (FR-DA-060). One malformed reading must not discard a whole batch. |
| 8a | Unknown machine or channel | Reading is written to a quarantine table and a configuration alert is raised for the Administrator. |
| 11a | Threshold breached and persistence count met | Triggers **UC-03**. |
| 11b | Value returned within threshold for the clear count | System clears the active alert and records `clearedAt` (FR-AL-060). |

**Special requirements** — NFR-PERF-010 (≤10 s end-to-end), NFR-PERF-030 (1,000 readings/s), FR-CI-010 (TLS 1.3).

---

### UC-03 · Auto-Create Work Order from Alert

| Field | Value |
|---|---|
| **ID** | UC-03 |
| **Primary actor** | System — Alert Engine |
| **Stakeholders** | Supervisor, Technician, Production Manager |
| **Preconditions** | A `CRITICAL` alert has been raised and confirmed by the persistence-count rule, **or** a `WARNING` alert has remained active, unclearing, for the escalate-count (FR-AL-065, default 5 samples) |
| **Postconditions** | A work order exists in `NEW` status, linked to the alert, with priority and SLA due time set; notifications dispatched. Origin (`CRITICAL` vs. escalated `WARNING`, FR-WO-015) is read from the linked alert's `Severity` — no separate field on the work order. |
| **Trigger** | Alert Engine raises a `CRITICAL` alert (from UC-14 step 11a), **or** an active `WARNING` alert reaches its escalation threshold without clearing (FR-AL-065) |

**Main success scenario**

1. Alert Engine receives a confirmed `CRITICAL` alert, or a `WARNING` alert that has just reached its escalation threshold.
2. System checks for an existing open work order for the same machine and channel.
3. System determines priority from the alert severity × machine criticality matrix (§8, BR-05).
4. System calculates the SLA due time from priority (§8, BR-06).
5. System generates a work-order number using the pattern `WO-YYYYMM-nnnn`.
6. System creates the work order in `NEW` status, pre-populating machine, channel, trigger value, threshold value, and detection timestamp. Origin is not stored separately (FR-WO-015) — it is read from the linked alert's severity.
7. System links the work order to the originating alert.
8. System writes the creation event to the work-order history log.
9. System invokes **UC-15** to notify the on-shift Supervisor via in-app, LINE, and email.
10. System pushes the new work order to connected dashboards.

**Extensions**

| Step | Condition | Handling |
|---|---|---|
| 2a | An open work order already exists for this machine and channel | System links the new alert to the existing work order, appends a history entry, and does **not** create a duplicate (FR-WO-010). A machine failing repeatedly during one fault produces one work order, not forty. |
| 2b | The machine is in a suppressed maintenance window | No work order is created; the alert is recorded as suppressed with a reference to the window (FR-AL-100). |
| 3a | Criticality mapping is missing for the machine | System defaults to `HIGH` priority and raises a configuration warning. Failing safe means over-alerting, never under-alerting. |
| 9a | Notification channel unavailable | Notification is queued and retried up to 3 times with backoff. Work-order creation is **not** rolled back — the work order is the system of record; the notification is a convenience. |

---

### UC-04 · Assign Work Order to Technician

| Field | Value |
|---|---|
| **ID** | UC-04 |
| **Primary actor** | Supervisor |
| **Preconditions** | Supervisor authenticated; work order exists in `NEW` or `ASSIGNED` status |
| **Postconditions** | Work order is in `ASSIGNED` status with an assignee; assignment recorded in history; technician notified |
| **Trigger** | Supervisor selects a work order and chooses an assignee |

**Main success scenario**

1. Supervisor opens the work-order queue, sorted by priority then SLA remaining.
2. Supervisor selects a work order.
3. System displays the work order with alert context, machine history, and a list of available technicians showing current open workload.
4. Supervisor selects a technician and confirms.
5. System validates the technician is active and on shift.
6. System sets status to `ASSIGNED`, records assignee and assignment timestamp.
7. System writes an immutable history entry (actor, from-status, to-status, timestamp).
8. System invokes **UC-15** to notify the technician.
9. System confirms the assignment to the Supervisor.

**Extensions**

| Step | Condition | Handling |
|---|---|---|
| 5a | Technician is inactive or off shift | System warns and requires explicit override confirmation; the override is recorded in the history log. |
| 6a | Work order was reassigned concurrently by another supervisor | System detects the version conflict, rejects the write, and reloads current state for the user. Last-write-wins on a safety-relevant assignment is not acceptable. |
| — | Work order remains unassigned past the escalation period | Scheduler notifies the Supervisor's manager (FR-WO-130). |

---

### UC-06 · Complete and Close Work Order

| Field | Value |
|---|---|
| **ID** | UC-06 |
| **Primary actor** | Technician (completion), Supervisor (closure) |
| **Preconditions** | Work order is `IN_PROGRESS` and assigned to the acting technician |
| **Postconditions** | Work order is `CLOSED`; repair duration and downtime derived; MTBF/MTTR inputs recorded |
| **Trigger** | Technician finishes the repair |

**Main success scenario**

1. Technician opens the assigned work order on a mobile device.
2. Technician selects **Complete**.
3. System prompts for a root-cause category from the configurable list.
4. Technician selects a root cause and enters an action-taken note.
5. Technician optionally attaches photographs.
6. System records `completedAt`, derives repair duration from `startedAt`, and derives machine downtime.
7. System sets status to `COMPLETED` and writes a history entry.
8. System notifies the Supervisor for verification.
9. Supervisor reviews and selects **Close**.
10. System sets status to `CLOSED`, resolves the linked alert, and updates the machine's status if it was `DOWN`.
11. System recalculates the machine's MTBF and MTTR aggregates.

**Extensions**

| Step | Condition | Handling |
|---|---|---|
| 4a | Root cause is unknown | Technician selects `UNDER_INVESTIGATION`; work order may be completed but the machine is flagged for follow-up. Forcing a false root cause would silently poison every downstream analytics report. |
| 5a | Device is offline | Completion is queued locally and submitted on reconnection; the recorded `completedAt` is the local action time, not the sync time (constraint C-05). |
| 9a | Supervisor rejects the completion | Status returns to `IN_PROGRESS` with a mandatory rejection reason; the rejection is recorded in history. |
| 10a | The underlying condition is still breaching threshold | System warns the Supervisor and requires confirmation before closing. Closing a work order does not make the machine healthy. |

---

## 5. Domain Model

Conceptual entities and relationships, technology-independent.

```mermaid
classDiagram
    class ProductionStage {
        stageNumber
        name
        isCritical
    }
    class Machine {
        machineCode
        name
        criticalityLevel
        currentStatus
        lastSeenAt
    }
    class MachineType {
        typeName
        manufacturer
    }
    class SensorChannel {
        channelCode
        metricType
        unit
        scalingFactor
        offset
        pollingIntervalMs
    }
    class ThresholdRule {
        operator
        warningValue
        criticalValue
        persistCount
        clearCount
        effectiveFrom
        version
    }
    class Reading {
        recordedAt
        value
        quality
    }
    class Alert {
        severity
        triggeredAt
        triggerValue
        acknowledgedAt
        clearedAt
        state
    }
    class WorkOrder {
        workOrderNo
        type
        priority
        status
        slaDueAt
        startedAt
        completedAt
        rootCause
        actionTaken
    }
    class WorkOrderHistory {
        fromStatus
        toStatus
        changedAt
        note
    }
    class MaintenanceSchedule {
        intervalType
        intervalValue
        nextDueAt
    }
    class User {
        username
        fullName
        isActive
    }
    class Role {
        roleName
    }
    class Notification {
        channel
        sentAt
        deliveryStatus
    }

    ProductionStage "1" --> "0..*" Machine : hosts
    MachineType "1" --> "0..*" Machine : classifies
    Machine "1" --> "1..*" SensorChannel : exposes
    SensorChannel "1" --> "0..*" ThresholdRule : governed by
    SensorChannel "1" --> "0..*" Reading : produces
    ThresholdRule "1" --> "0..*" Alert : raises
    Alert "0..*" --> "0..1" WorkOrder : triggers
    Machine "1" --> "0..*" WorkOrder : subject of
    WorkOrder "1" --> "1..*" WorkOrderHistory : logs
    WorkOrder "0..*" --> "0..1" User : assigned to
    Machine "1" --> "0..*" MaintenanceSchedule : governed by
    MaintenanceSchedule "1" --> "0..*" WorkOrder : generates
    User "0..*" --> "1" Role : holds
    WorkOrder "1" --> "0..*" Notification : dispatches
    Alert "1" --> "0..*" Notification : dispatches
```

### 5.1 Analysis decisions

**Alert and WorkOrder are separate entities.** The source diagrams imply that an alert *is* a work order. They are not the same thing. An alert is an observation about a signal; a work order is a commitment of human labour. Many alerts produce no work order (warnings, suppressed windows, duplicates of an ongoing fault), and many work orders have no alert (preventive, manual). Collapsing them would make FR-WO-010's deduplication rule impossible to express and would corrupt MTBF, which counts failures, not signal excursions.

**Technician is a role, not an entity.** The source architecture lists a `Technicians` table alongside `Users`. Modelling a technician as a separate entity duplicates identity data and breaks attribution when a technician is promoted to supervisor. Here, `User` holds identity and `Role` holds capability; technician-specific attributes (skills, shift pattern) belong on a profile extension of `User`, not on a parallel person record.

**ThresholdRule is versioned.** An alert raised in March must be interpretable against the rule that was in force in March, not against today's rule. Without `effectiveFrom` and `version`, every historical alert becomes unauditable the first time someone edits a threshold (FR-AD-070).

**Reading carries a quality flag.** A reading is not just a number. Distinguishing `GOOD` / `BAD` / `UNCERTAIN` is what allows the system to refuse to average a sensor-drift artefact into a trend line.

---

## 6. Activity Models

### 6.1 Data acquisition and alerting

```mermaid
flowchart TD
    START(["Poll interval elapses"]) --> READ["Read PLC register<br/>Modbus TCP / OPC-UA"]
    READ --> OK{"Read<br/>successful?"}
    OK -->|No| BAD["Tag channel BAD_QUALITY<br/>Backoff & retry"]
    BAD --> GWALERT{"Failed > 10s?"}
    GWALERT -->|Yes| RAISEGW["Raise gateway-level alert"]
    GWALERT -->|No| START
    RAISEGW --> START

    OK -->|Yes| CONVERT["Convert to engineering units<br/>raw x factor + offset"]
    CONVERT --> RANGE{"Within configured<br/>raw range?"}
    RANGE -->|No| UNCERTAIN["Tag UNCERTAIN<br/>Exclude from evaluation"]
    UNCERTAIN --> BUFFER
    RANGE -->|Yes| EDGECHK["Evaluate local threshold"]
    EDGECHK --> BUFFER["Append to buffer"]
    BUFFER --> BATCH{"Batch interval<br/>elapsed?"}
    BATCH -->|No| START
    BATCH -->|Yes| SEND["POST batch over TLS 1.3"]

    SEND --> REACH{"Backend<br/>reachable?"}
    REACH -->|No| SPOOL["Write to durable local store<br/>Replay on reconnect"]
    SPOOL --> START
    REACH -->|Yes| VALIDATE["Authenticate + validate schema"]
    VALIDATE --> VALID{"Valid?"}
    VALID -->|No| REJECT["Return 207 / 400<br/>with rejected reading list"]
    REJECT --> START
    VALID -->|Yes| DEDUP["Discard duplicates<br/>by machine+channel+timestamp"]
    DEDUP --> PERSIST["Persist to time-series store"]
    PERSIST --> EVAL["Authoritative threshold evaluation"]

    EVAL --> BREACH{"Threshold<br/>breached?"}
    BREACH -->|No| CLEARCHK{"Active alert<br/>on this channel?"}
    CLEARCHK -->|Yes| CLEARCNT{"Within limit for<br/>clearCount samples?"}
    CLEARCNT -->|Yes| CLEAR["Clear alert<br/>record clearedAt"]
    CLEARCNT -->|No| PUSH
    CLEARCHK -->|No| PUSH
    CLEAR --> PUSH

    BREACH -->|Yes| PERSIST_CNT{"Breaching for<br/>persistCount samples?"}
    PERSIST_CNT -->|No| PUSH["Update machine status<br/>Push to dashboards"]
    PERSIST_CNT -->|Yes| EXISTS{"Alert already<br/>active?"}
    EXISTS -->|Yes| UPDATE["Update existing alert<br/>no duplicate"]
    UPDATE --> ESCCHK{"WARNING, still active for<br/>escalateCount samples<br/>(= clearCount, default 5),<br/>not yet escalated?"}
    ESCCHK -->|Yes| UC03B["Invoke UC-03<br/>Auto-create work order<br/>origin WARNING_ESCALATION<br/>(FR-AL-065 / FR-WO-015)"]
    UC03B --> NOTIFY
    ESCCHK -->|No| PUSH
    EXISTS -->|No| RAISE["Raise alert<br/>assign severity"]
    RAISE --> SEV{"Severity =<br/>CRITICAL?"}
    SEV -->|No| NOTIFY["Notify subscribers"]
    SEV -->|Yes| UC03["Invoke UC-03<br/>Auto-create work order<br/>origin CRITICAL"]
    UC03 --> NOTIFY
    NOTIFY --> PUSH
    PUSH --> END(["Done"])
```

### 6.2 Work-order lifecycle

```mermaid
flowchart TD
    A(["Trigger"]) --> B{"Source?"}
    B -->|Critical alert, or Warning<br/>persisting 5 samples| C["Auto-create · UC-03<br/>(FR-WO-010 / FR-WO-015)"]
    B -->|Schedule due| D["Preventive create · UC-13"]
    B -->|Human observation| E["Manual create · UC-16"]
    C --> F["Status: NEW"]
    D --> F
    E --> F
    F --> G["Supervisor assigns · UC-04"]
    G --> H["Status: ASSIGNED"]
    H --> I["Technician accepts & starts"]
    I --> J["Status: IN_PROGRESS<br/>record startedAt"]
    J --> K{"Blocked?"}
    K -->|Yes, awaiting parts| L["Status: ON_HOLD<br/>SLA clock pauses"]
    L --> J
    K -->|No| M["Technician completes · UC-06<br/>root cause + action taken"]
    M --> N["Status: COMPLETED<br/>record completedAt"]
    N --> O{"Supervisor<br/>verifies?"}
    O -->|Rejected| P["Return to IN_PROGRESS<br/>with reason"]
    P --> J
    O -->|Approved| Q{"Condition still<br/>breaching?"}
    Q -->|Yes| R["Warn supervisor<br/>require confirmation"]
    R --> S
    Q -->|No| S["Status: CLOSED<br/>resolve alert<br/>update MTBF / MTTR"]
    S --> T(["End"])
    F -.->|Cancelled| U["Status: CANCELLED<br/>reason required"]
    H -.->|Cancelled| U
    J -.->|Cancelled| U
    U --> T
```

---

## 7. Interaction Models

### 7.1 Sequence — sensor breach to work order (UC-14 → UC-03 → UC-15)

This is the system's primary value path: the sequence that turns a physical event into assigned human work without anyone watching a screen.

```mermaid
sequenceDiagram
    autonumber
    participant PLC as Curing Press PLC<br/>(CP-001)
    participant GW as Edge Gateway<br/>(Node-RED)
    participant API as API Controller
    participant ING as Ingestion Service
    participant TS as Time-Series Store
    participant AE as Alert Engine
    participant WO as WorkOrder Service
    participant DB as SQL Server
    participant HUB as SignalR Hub
    participant NS as Notification Service
    participant SUP as Supervisor

    loop every 1s
        GW->>PLC: Modbus read (holding registers)
        PLC-->>GW: raw values [2085, 1982, 0028]
        Note over GW: convert → 208.5°C, 198.2 bar, 2.8 mm/s<br/>local threshold check: temp > 200 → flag
    end

    Note over GW: buffer interval (5s) elapses
    GW->>API: POST /api/v1/iot/readings<br/>(batch, TLS 1.3, API key)
    API->>API: authenticate gateway · validate schema · rate limit
    API->>ING: ProcessBatch(readings)
    ING->>ING: resolve machine + channel<br/>drop duplicates (idempotency)
    ING->>TS: write readings
    TS-->>ING: ack
    ING->>AE: Evaluate(readings)

    AE->>DB: load active ThresholdRule for channel
    DB-->>AE: rule (warn 195, crit 200, persistCount 3)
    AE->>AE: 208.5 > 200 for 3rd consecutive sample<br/>→ CRITICAL confirmed
    AE->>DB: check active alert for (CP-001, TEMP_MOLD)
    DB-->>AE: none
    AE->>DB: INSERT Alert (CRITICAL, triggerValue 208.5)
    DB-->>AE: alertId 4417

    AE->>WO: CreateFromAlert(4417)
    WO->>DB: check open WO for machine+channel
    DB-->>WO: none
    WO->>WO: priority = CRITICAL × criticality-1 → URGENT<br/>slaDueAt = now + 1h
    WO->>DB: INSERT WorkOrder WO-202608-0142 (NEW)
    WO->>DB: INSERT WorkOrderHistory (→ NEW, actor SYSTEM)
    DB-->>WO: ok
    WO-->>AE: workOrderId 8891

    par Real-time push
        AE->>HUB: broadcast MachineStatusChanged(CP-001, ALARM)
        HUB->>SUP: WebSocket push → tile turns red, alert panel updates
    and Notification fan-out
        AE->>NS: NotifyCritical(alert 4417, wo 8891)
        NS->>SUP: LINE push
        NS->>SUP: email
    end

    API-->>GW: 202 Accepted (3 stored, 0 rejected)
    Note over PLC,SUP: Elapsed: PLC read → supervisor notified ≤ 10s (NFR-PERF-010)
```

### 7.2 Sequence — assignment and repair (UC-04 → UC-05 → UC-06)

```mermaid
sequenceDiagram
    autonumber
    participant SUP as Supervisor<br/>(React SPA)
    participant API as REST API
    participant WO as WorkOrder Service
    participant DB as SQL Server
    participant HUB as SignalR Hub
    participant NS as Notification Service
    participant TECH as Technician<br/>(mobile)

    SUP->>API: GET /api/v1/workorders?status=NEW&sort=priority
    API->>WO: GetQueue(filter)
    WO->>DB: query with role scope
    DB-->>WO: work orders
    WO-->>API: list + technician workload summary
    API-->>SUP: 200 OK

    SUP->>API: POST /api/v1/workorders/8891/assign {technicianId: 33}
    API->>API: authorise role = Supervisor
    API->>WO: Assign(8891, 33, actor)
    WO->>DB: SELECT ... version check (optimistic concurrency)
    alt version conflict
        DB-->>WO: rowVersion mismatch
        WO-->>API: 409 Conflict
        API-->>SUP: reload current state
    else no conflict
        WO->>DB: UPDATE status=ASSIGNED, assignedTo=33
        WO->>DB: INSERT History (NEW → ASSIGNED, actor)
        DB-->>WO: ok
        WO->>NS: NotifyAssignment(8891, 33)
        NS->>TECH: LINE push "WO-202608-0142 assigned"
        WO->>HUB: broadcast WorkOrderChanged(8891)
        HUB->>SUP: live queue update
        WO-->>API: ok
        API-->>SUP: 200 OK
    end

    TECH->>API: POST /api/v1/workorders/8891/start
    API->>WO: Start(8891, actor)
    WO->>DB: UPDATE status=IN_PROGRESS, startedAt=now
    WO->>DB: INSERT History
    DB-->>WO: ok
    WO->>HUB: broadcast WorkOrderChanged(8891)

    Note over TECH: performs repair on shop floor

    TECH->>API: POST /api/v1/workorders/8891/complete<br/>{rootCause: "MOLD_TEMP_SENSOR_DRIFT",<br/> actionTaken: "...", photos: [...]}
    API->>WO: Complete(8891, payload, actor)
    WO->>DB: UPDATE status=COMPLETED, completedAt=now
    WO->>WO: repairDuration = completedAt − startedAt<br/>(excluding ON_HOLD intervals)
    WO->>DB: INSERT History
    WO->>NS: NotifyForVerification(8891)
    NS->>SUP: in-app notification

    SUP->>API: POST /api/v1/workorders/8891/close
    API->>WO: Close(8891, actor)
    WO->>DB: check linked alert still breaching?
    DB-->>WO: cleared
    WO->>DB: UPDATE status=CLOSED, resolve Alert 4417
    WO->>DB: UPDATE Machine CP-001 status=RUNNING
    WO->>DB: recalculate MTBF / MTTR aggregates
    WO->>HUB: broadcast MachineStatusChanged(CP-001, RUNNING)
    HUB->>SUP: tile returns to green
    API-->>SUP: 200 OK
```

### 7.3 Sequence — dashboard connection and live update (UC-01)

```mermaid
sequenceDiagram
    autonumber
    participant C as React SPA
    participant API as REST API
    participant HUB as SignalR Hub
    participant SVC as Monitoring Service
    participant DB as SQL Server
    participant TS as Time-Series Store

    C->>API: POST /api/v1/auth/login
    API-->>C: JWT access + refresh token
    C->>API: GET /api/v1/machines/status
    API->>SVC: GetCurrentStatus(userScope)
    SVC->>DB: machines + active alerts
    SVC->>TS: latest reading per channel
    SVC-->>API: snapshot
    API-->>C: 200 OK (initial render)

    C->>HUB: connect (JWT in query/header)
    HUB->>HUB: authenticate · join group by user role
    HUB-->>C: connected

    loop while connected
        SVC-->>HUB: MachineStatusChanged / AlertRaised / WorkOrderChanged
        HUB-->>C: push event
        C->>C: patch local state (no full reload)
    end

    Note over C,HUB: connection drops (shop-floor Wi-Fi, constraint C-05)
    C->>C: exponential backoff
    C->>HUB: reconnect
    HUB-->>C: connected
    C->>API: GET /api/v1/machines/status
    API-->>C: fresh snapshot (backfill missed state)
    Note over C: never trust cached state across a disconnect
```

---

## 8. Business Rules

| ID | Rule |
|---|---|
| **BR-01** | A reading is authoritative only if quality = `GOOD`. `BAD` and `UNCERTAIN` readings are stored for diagnostics but never drive alerts, status, or analytics. |
| **BR-02** | A threshold breach becomes an alert only after `persistCount` consecutive breaching samples (default 3). |
| **BR-03** | An alert clears only after `clearCount` consecutive in-range samples (default 5). The asymmetry is deliberate — be quick to alarm, slow to relax. |
| **BR-04** | At most one active alert may exist per (sensor channel, threshold rule) pair. |
| **BR-05** | Work-order priority is derived from severity × machine criticality: <br/>`CRITICAL` + criticality 1 → **URGENT** · `CRITICAL` + criticality 2–3 → **HIGH** · `WARNING` + criticality 1 → **HIGH** · `WARNING` + criticality 2–3 → **MEDIUM** |
| **BR-06** | SLA response targets by priority: URGENT 1 h · HIGH 4 h · MEDIUM 24 h · LOW 72 h. LOW applies to manually-created work orders (FR-WO-100) with no alert origin; BR-05 never derives LOW from an alert. *(Resolved 2026-08-21 — see [01-SRS.md](01-SRS.md) §6 OI-03.)* |
| **BR-07** | At most one open work order may exist per (machine, sensor channel). Subsequent alerts attach to it. |
| **BR-08** | The SLA clock pauses while a work order is `ON_HOLD` and resumes on return to `IN_PROGRESS`. |
| **BR-09** | Closure requires a root-cause category and an action-taken note. `UNDER_INVESTIGATION` is a valid root cause and flags the machine for follow-up. |
| **BR-10** | Only corrective work orders (`type = CORRECTIVE`) count as failures for MTBF. Preventive work does not degrade the MTBF figure. |
| **BR-11** | Downtime accrues only while the machine's status is `DOWN`, not for the full work-order duration. A repair performed during a planned changeover costs no downtime. |
| **BR-12** | User accounts are deactivated, never deleted, so that historical work-order attribution remains resolvable. |
| **BR-13** | A threshold rule change creates a new rule version; the previous version is retained with its `effectiveFrom`/`effectiveTo` range. |
| **BR-14** | Configuration authority (Administrator) and operational authority (Supervisor) are distinct. Neither role implies the other. |
| **BR-15** | No component of FMMS may write to a PLC under any circumstance (constraint C-01). |

---

## 9. Traceability Summary

| Use case | Requirements | Design element |
|---|---|---|
| UC-01 | FR-MO-010…060, FR-UI-030 | Monitoring Service, SignalR Hub, Dashboard |
| UC-02 | FR-AL-080, FR-AL-090 | Alert Engine, Notification Service |
| UC-03 | FR-WO-010…030, FR-WO-070 | Alert Engine → WorkOrder Service |
| UC-04 | FR-WO-060, FR-WO-130 | WorkOrder Service, Scheduler |
| UC-05 | FR-WO-040, FR-WO-050, FR-WO-090 | WorkOrder Service, mobile views |
| UC-06 | FR-WO-080…110 | WorkOrder Service, Analytics aggregates |
| UC-07 | FR-MO-040, FR-WO-120 | Monitoring Service, Time-Series Store |
| UC-08/09 | FR-AN-010…080 | Analytics Service, Export Service |
| UC-10/11/12 | FR-AD-020…070 | Configuration Service, Identity Service |
| UC-13 | FR-PM-010…040 | Scheduling Service |
| UC-14 | FR-DA-010…080, FR-AL-020…070 | Edge Gateway, Ingestion Service |
| UC-15 | FR-AL-090, FR-SI-040 | Notification Service |
| UC-16 | FR-WO-100 | WorkOrder Service |

---

## Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-08-16 | Warut Mumchanda | Initial analysis model |
