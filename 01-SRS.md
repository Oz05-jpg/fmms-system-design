# Software Requirements Specification
## FMMS — Factory Maintenance Management System

| Field | Value |
|---|---|
| Document ID | FMMS-SRS-001 |
| Version | 1.0 |
| Status | Draft |
| Standard | IEEE Std 830-1998 |
| Date | 2026-08-16 |
| Author | Warut Mumchanda |

---

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements for **FMMS**, an IoT-driven maintenance management system for a tire manufacturing plant. It defines *what* the system must do; the architecture and implementation are covered in [02-System-Analysis.md](02-System-Analysis.md) and [03-System-Design.md](03-System-Design.md).

Intended audience: development team, plant maintenance supervisors, production management, and QA.

### 1.2 Scope

FMMS continuously acquires sensor data from production machinery, evaluates it against configurable thresholds, and converts threshold breaches into actionable maintenance work orders — replacing a reactive, paper-based maintenance process with a data-driven one.

**In scope**

- Real-time acquisition of temperature, pressure, vibration, current, speed, and power data from PLC-connected machines
- Edge-side unit conversion, threshold evaluation, and buffering
- Automatic alert generation and automatic work-order creation
- Work-order lifecycle management (create → assign → execute → close)
- Preventive maintenance scheduling
- Real-time dashboard and historical analytics (MTBF, MTTR, availability, downtime)
- Role-based access for Supervisors, Technicians, Managers, and Administrators

**Out of scope**

- Closed-loop control — FMMS **observes and reports only**; it never writes setpoints back to a PLC
- Production scheduling / MES / ERP functionality
- Product quality inspection results (X-ray, balancing, uniformity) — these are QC systems, referenced only as context
- Spare-parts procurement and purchasing workflows
- Machine-learning failure prediction (identified as a Phase 2 candidate, see §2.6)

### 1.3 Definitions, Acronyms and Abbreviations

| Term | Definition |
|---|---|
| **FMMS** | Factory Maintenance Management System — the subject system |
| **PLC** | Programmable Logic Controller; the industrial controller exposing machine data |
| **Modbus TCP** | Ethernet-based industrial protocol used by the Mitsubishi Q- and FX-series PLCs |
| **OPC-UA** | Open Platform Communications Unified Architecture; protocol used by the iQ-R PLC |
| **Edge Gateway** | Node-RED instance on the shop floor that polls PLCs and forwards normalised data |
| **Engineering units** | Human-meaningful values (e.g. 180.0 °C) derived from raw PLC integers (e.g. 1800) |
| **Work Order (WO)** | A tracked unit of maintenance work assigned to a technician |
| **Alert** | A detected threshold breach; may or may not result in a work order |
| **MTBF** | Mean Time Between Failures = total operating time ÷ number of failures |
| **MTTR** | Mean Time To Repair = total repair time ÷ number of repairs |
| **SLA** | Service Level Agreement — the target response/resolution time for a work order |
| **Green tire** | An assembled but uncured tire, output of the Tire Building Machine |
| **Curing** | Vulcanisation at 170 °C / 200 bar for 10–20 min; the most critical process stage |
| **Sensor channel** | One measurable signal on one machine (e.g. `CP-001 / TEMP_MOLD`) |

### 1.4 References

| Ref | Document |
|---|---|
| R1 | IEEE Std 830-1998 — Recommended Practice for Software Requirements Specifications |
| R2 | IEEE Std 1016-2009 — Standard for Information Technology, Systems Design, Software Design Descriptions |
| R3 | Production Process Diagram — Tire Manufacturing, 7 Stages (FMMS-DIA-001) |
| R4 | IoT Data Flow Architecture v2.4.1 (FMMS-DIA-002) |
| R5 | System Overview — Factory Maintenance Management System (FMMS-DIA-003) |
| R6 | Modbus Application Protocol Specification v1.1b3 |
| R7 | OPC Unified Architecture Specification, Part 1: Overview and Concepts |

### 1.5 Document Overview

Section 2 gives the system context and the broad capability set. Section 3 states individually testable requirements. Every requirement carries a stable identifier (`FR-xx-nnn` / `NFR-xx-nnn`) used for traceability in §5.

---

## 2. Overall Description

### 2.1 Product Perspective

FMMS is a new, self-contained system that sits between existing shop-floor automation and plant maintenance staff. It does not replace any existing system; it consumes data from PLCs that already exist for process control purposes.

```mermaid
flowchart TB
    subgraph EXT["External Entities"]
        PLC["PLCs / Machines<br/>Mitsubishi Q · FX · iQ-R"]
        SUP["Supervisor"]
        TECH["Technician"]
        MGR["Manager"]
        ADM["Administrator"]
        LINE["LINE Official Account"]
        MAIL["SMTP Mail Server"]
    end

    subgraph SYS["FMMS"]
        CORE["Maintenance Management<br/>& Monitoring Core"]
    end

    PLC -->|"sensor readings<br/>Modbus TCP / OPC-UA"| CORE
    CORE -->|"live status, alerts"| SUP
    SUP -->|"assign, acknowledge,<br/>configure thresholds"| CORE
    CORE -->|"assigned work orders"| TECH
    TECH -->|"repair progress,<br/>root cause, closure"| CORE
    CORE -->|"MTBF / MTTR reports"| MGR
    ADM -->|"master data, users"| CORE
    CORE -->|"push notification"| LINE
    CORE -->|"email notification"| MAIL

    style SYS fill:#1e3a5f,stroke:#4a90d9,color:#fff
    style CORE fill:#2d5a8c,stroke:#4a90d9,color:#fff
```

**Monitored equipment (initial deployment)**

| Machine | Code | Production stage | PLC | Protocol | Monitored channels | Criticality |
|---|---|---|---|---|---|---|
| Curing Press #1 | `CP-001` | Stage 5 — Curing | Mitsubishi Q-Series | Modbus TCP | Temperature, Pressure, Vibration | **1** |
| Extruder #2 | `EX-002` | Stage 3A — Component Prep | Mitsubishi FX-Series | Modbus TCP | Heater-zone temp, Motor current, Screw speed | 2 |
| Banbury Mixer #1 | `BM-001` | Stage 2 — Internal Mixing | Mitsubishi iQ-R | OPC-UA | Bearing vibration, Motor temp, Power consumption | 2 |

The curing press is designated **criticality level 1**: it is the single most critical process in the line, and unplanned downtime there stalls all downstream stages. The extruder and mixer are **criticality level 2** — significant but not line-stopping in isolation. The priority rule (BR-05, [02-System-Analysis.md](02-System-Analysis.md) §8) treats levels 2 and 3 identically, so a three-level scale exists for future machines without changing behaviour for these two; FR-WO-030 (§3.2.3) uses it to derive work-order priority (resolution of OI-03, §6).

**Threshold values (illustrative, resolves OI-01 — see A-04, §2.5):**

Two values already existed from earlier design work and are kept as-is: `TEMP_MOLD` (warn 195 °C / critical 200 °C, persist count 3, [02-System-Analysis.md](02-System-Analysis.md) §7.1) and CP-001 vibration critical (`> 5.0 mm/s`, R4 diagram). Every other value below is new, derived by one explicit rule so it stays defensible: **critical = normal reading ± 20%, warning = normal reading ± 10%**, in the direction of the failure risk already listed for that machine in the production-process diagram (R3) — e.g. curing-press pressure risk is "loss / drop," so its thresholds sit below the normal reading, not above.

| Machine | Channel | Normal reading (R4) | Warning | Critical | Direction |
|---|---|---|---|---|---|
| CP-001 | Temperature (`TEMP_MOLD`) | 170–180 °C | `> 195 °C` | `> 200 °C` | high (existing) |
| CP-001 | Pressure | 200 bar | `< 180 bar` | `< 160 bar` | low — loss/drop risk |
| CP-001 | Vibration | 2.5 mm/s | `> 3.75 mm/s`* | `> 5.0 mm/s` | high (critical existing) |
| EX-002 | Heater-zone temp | 165 °C | `> 180 °C` | `> 200 °C` | high — heater failure risk |
| EX-002 | Motor current | 42 A | `> 46 A` | `> 50 A` | high — screw-clogging risk |
| EX-002 | Screw speed | 1450 rpm | `< 1300 rpm` | `< 1150 rpm` | low — screw-clogging risk |
| BM-001 | Bearing vibration | 3.1 mm/s | `> 3.4 mm/s` | `> 3.7 mm/s` | high — bearing-wear risk |
| BM-001 | Motor temp | 72 °C | `> 80 °C` | `> 85 °C` | high — temp-deviation risk |
| BM-001 | Power consumption | 18.4 kW | `> 20 kW` | `> 22 kW` | high — rotor-irregularity risk |

*CP-001 vibration warning is the midpoint between the normal reading and the pre-existing critical value, not the ±10% rule — the critical value was fixed externally (R4), so the ±20% derivation doesn't apply to it.

### 2.2 Product Functions

| # | Capability | Summary |
|---|---|---|
| F1 | Data acquisition | Poll PLCs at 1 s intervals, convert to engineering units, buffer, and forward in 5 s batches |
| F2 | Threshold evaluation | Compare each reading against per-channel warning and critical thresholds |
| F3 | Alerting | Raise, deduplicate, acknowledge, and clear alerts; notify via in-app, LINE, and email |
| F4 | Automatic work-order creation | Convert qualifying critical alerts into work orders with severity-derived priority and SLA |
| F5 | Work-order management | Assign, track, update, complete, and close work orders with a full audit trail |
| F6 | Preventive maintenance | Schedule recurring maintenance by calendar interval or runtime hours |
| F7 | Real-time monitoring | Live dashboard of machine status, gauges, and active alerts |
| F8 | Analytics & reporting | MTBF, MTTR, availability, downtime and breakdown-trend reporting with PDF/Excel export |
| F9 | Administration | Machine master data, sensor channels, threshold rules, users, and roles |

### 2.3 User Characteristics

| Role | Count (est.) | Technical skill | Primary environment | Key needs |
|---|---|---|---|---|
| **Supervisor** | 3–6 | Moderate; familiar with plant systems | Desktop in line office; shared floor terminal | Fast situational awareness, one-click assignment |
| **Technician** | 15–25 | Low to moderate; mechanically expert, not IT-expert | Mobile phone / tablet on the shop floor, gloves, poor lighting | Large touch targets, minimal typing, offline tolerance |
| **Manager** | 2–4 | Moderate; spreadsheet-fluent | Desktop, office | Trends, exports, month-over-month comparison |
| **Administrator** | 1–2 | High | Desktop | Bulk configuration, audit visibility |

Technicians are the constraint that shapes the UI: requirements FR-WO-040 and NFR-USA-010 exist specifically because a technician holding a tool cannot type a paragraph on a phone.

### 2.4 Constraints

| ID | Constraint |
|---|---|
| C-01 | The system **shall not** write to any PLC register. Data flow from the shop floor is strictly read-only, to keep FMMS outside the safety-critical control loop. |
| C-02 | Existing PLCs cannot be firmware-modified; integration must use the protocols they already expose (Modbus TCP, OPC-UA). |
| C-03 | Shop-floor network segment is isolated from the corporate LAN; all traffic crosses a single firewalled gateway. |
| C-04 | Backend implementation is fixed to .NET Core 8 and SQL Server to match existing plant IT support capability. |
| C-05 | Shop-floor Wi-Fi coverage is intermittent near curing presses; mobile clients must tolerate short disconnections. |
| C-06 | Plant operates 3 shifts, 24/7; scheduled maintenance windows are limited to a 2-hour Sunday slot. |

### 2.5 Assumptions and Dependencies

| ID | Assumption / Dependency |
|---|---|
| A-01 | PLCs expose the required registers/nodes and permit a 1 Hz polling load without affecting control-loop timing. |
| A-02 | A LINE Official Account and SMTP relay are provisioned and available to the backend. |
| A-03 | Machine nameplate data and existing maintenance history are available for initial master-data load. |
| A-04 | Threshold values (§6 OI-01) are author-defined engineering assumptions consistent with the R4 IoT Data Flow diagram (FMMS-DIA-002), not values validated by a real process-engineering team — this is a design-spec exercise with no live plant, so that validation is neither available nor required. |
| A-05 | Edge Gateway hardware is powered by the plant UPS; a power event does not silently lose the gateway. |
| A-06 | MTBF "operating time" (FR-AN-010, §6 OI-04) is defined as cumulative duration in `RUNNING` status (§3.2.5) — powered-and-running, not actual production throughput. This is a deliberate V1 simplification: distinguishing idle-but-running from producing would need a machine-state input not currently in scope. |
| D-01 | Accurate MTBF/MTTR reporting depends on technicians closing work orders with truthful timestamps. |

### 2.6 Phase 2 candidates (not required in this release)

Recorded here so that current design decisions do not preclude them: anomaly detection on vibration signatures, remaining-useful-life estimation, spare-parts inventory integration, and multi-plant tenancy.

---

## 3. Specific Requirements

Requirement keywords follow RFC 2119: **shall** = mandatory, **should** = recommended, **may** = optional.

### 3.1 External Interface Requirements

#### 3.1.1 User Interfaces

| ID | Requirement |
|---|---|
| FR-UI-010 | The system shall provide a responsive web interface supporting desktop (≥1280 px) and mobile (≥360 px) viewports. |
| FR-UI-020 | Machine status shall be conveyed by both colour and a text/icon label, so that status is distinguishable without colour perception. |
| FR-UI-030 | The dashboard shall refresh live values at least every 5 seconds without a manual page reload. |
| FR-UI-040 | All destructive or state-changing actions (close work order, delete machine) shall require explicit confirmation. |

#### 3.1.2 Hardware Interfaces

| ID | Requirement |
|---|---|
| FR-HW-010 | The Edge Gateway shall connect to PLCs over Ethernet/PROFINET on the shop-floor segment. |
| FR-HW-020 | The Edge Gateway shall support Modbus TCP (function codes 3 and 4) for holding- and input-register reads. |
| FR-HW-030 | The Edge Gateway shall support OPC-UA subscription and polled reads for iQ-R class PLCs. |
| FR-HW-040 | The system shall detect PLC unreachability within 10 seconds and mark affected channels as `BAD_QUALITY` rather than reporting stale values as current. |

> FR-HW-040 is the requirement that prevents the most dangerous failure mode in this class of system: a dashboard that shows a comfortable 180 °C because the last successful read was 20 minutes ago.

#### 3.1.3 Software Interfaces

| ID | Requirement |
|---|---|
| FR-SI-010 | The Edge Gateway shall transmit readings to the backend as JSON over HTTPS (POST) or MQTT over TLS. |
| FR-SI-020 | The backend shall expose a versioned REST API (`/api/v1/...`) documented via OpenAPI 3.0. |
| FR-SI-030 | The backend shall push real-time updates to browser clients via SignalR (WebSocket, with long-polling fallback). |
| FR-SI-040 | The backend shall integrate with the LINE Messaging API for push notifications and with an SMTP relay for email. |
| FR-SI-050 | Time-series readings shall be persisted to a time-series store; relational entities to SQL Server. |

#### 3.1.4 Communications Interfaces

| ID | Requirement |
|---|---|
| FR-CI-010 | All traffic between Edge Gateway and backend shall use TLS 1.3. |
| FR-CI-020 | The Edge Gateway shall authenticate to the ingestion endpoint using a per-gateway API key or client certificate. |
| FR-CI-030 | Payloads exceeding 4 KB shall be gzip-compressed. |
| FR-CI-040 | All timestamps exchanged between components shall be ISO 8601 in UTC. |

### 3.2 Functional Requirements

#### 3.2.1 Data Acquisition (FR-DA)

| ID | Requirement | Priority |
|---|---|---|
| FR-DA-010 | The Edge Gateway shall poll each configured sensor channel at a configurable interval, default 1 second. | Must |
| FR-DA-020 | The Edge Gateway shall convert raw PLC integers to engineering units using a per-channel linear scaling factor and offset (e.g. raw `1800` → `180.0 °C`). | Must |
| FR-DA-030 | The Edge Gateway shall buffer readings in memory and transmit them to the backend in batches at a configurable interval, default 5 seconds. | Must |
| FR-DA-040 | If the backend is unreachable, the Edge Gateway shall retain readings in a local store for at least 30 minutes and replay them, in order, on reconnection. | Must |
| FR-DA-050 | Each transmitted reading shall include machine ID, channel code, UTC timestamp, engineering value, and a quality flag (`GOOD`, `BAD`, `UNCERTAIN`). | Must |
| FR-DA-060 | The backend shall reject payloads failing schema validation and return HTTP 400 with a machine-readable error body, without discarding the remainder of a valid batch. | Must |
| FR-DA-070 | The backend shall be idempotent with respect to replayed readings: a reading with an identical (machine, channel, timestamp) key shall not be double-counted. | Must |
| FR-DA-080 | The backend shall rate-limit ingestion per gateway and return HTTP 429 when the limit is exceeded. | Should |

#### 3.2.2 Threshold Evaluation & Alerting (FR-AL)

| ID | Requirement | Priority |
|---|---|---|
| FR-AL-010 | The system shall support per-channel threshold rules with separate **warning** and **critical** levels and a comparison operator (`>`, `<`, `outside range`). | Must |
| FR-AL-020 | The Edge Gateway shall evaluate thresholds locally so that a critical condition is detected even during a backend outage. | Must |
| FR-AL-030 | The backend shall re-evaluate thresholds authoritatively on receipt; the edge evaluation is an early-warning optimisation, not the system of record. | Must |
| FR-AL-040 | A rule shall only raise an alert after the condition persists for a configurable number of consecutive samples (default 3), to suppress transient spikes. | Must |
| FR-AL-050 | While an alert is active for a given (channel, rule), further breaches shall update the existing alert rather than create duplicates. | Must |
| FR-AL-060 | An alert shall auto-clear when the value returns within threshold for a configurable number of consecutive samples (default 5), and the clearing shall be recorded with a timestamp. | Must |
| FR-AL-065 | If a `WARNING` alert has not cleared after 5 consecutive samples (the same count used for auto-clear, FR-AL-060), the system shall automatically create a work order per FR-WO-015, so a persistent early-warning condition is not left unaddressed while a transient one does not create unnecessary work. | Must |
| FR-AL-070 | The system shall assign alert severity as `WARNING` or `CRITICAL` derived from the breached level. | Must |
| FR-AL-080 | A Supervisor shall be able to acknowledge an active alert; acknowledgement shall record the user and timestamp and suppress repeat notifications. | Must |
| FR-AL-090 | The system shall notify subscribed users of a new `CRITICAL` alert via in-app notification, LINE, and email within 30 seconds of detection. | Must |
| FR-AL-100 | An Administrator shall be able to suppress alerting for a machine during a planned maintenance window, with the suppression logged. | Should |

#### 3.2.3 Work Order Management (FR-WO)

| ID | Requirement | Priority |
|---|---|---|
| FR-WO-010 | The system shall automatically create a work order when a `CRITICAL` alert is raised and no open work order already exists for that machine and channel. | Must |
| FR-WO-015 | A work order created from an escalated `WARNING` alert (FR-AL-065) shall follow the same linkage and pre-population rules as FR-WO-020. Its origin is distinguishable from a `CRITICAL`-origin work order via the linked alert's `Severity` (no separate work-order field is needed), which reporting (FR-AN-040) can use to break down escalated-warning vs. critical work orders. | Must |
| FR-WO-020 | Automatically created work orders shall be linked to the originating alert and pre-populated with machine, channel, trigger value, threshold, and detection time. | Must |
| FR-WO-030 | Work-order priority shall be derived from alert severity and machine criticality level; the mapping shall be configurable. | Must |
| FR-WO-040 | A technician shall be able to advance a work order through its lifecycle using at most three taps, without free-text entry, up to the point of closure. | Must |
| FR-WO-050 | The system shall support these statuses: `NEW`, `ASSIGNED`, `IN_PROGRESS`, `ON_HOLD`, `COMPLETED`, `CLOSED`, `CANCELLED`. | Must |
| FR-WO-060 | A Supervisor shall be able to assign or reassign a work order to a technician; each change shall be recorded in an immutable history log. | Must |
| FR-WO-070 | The system shall calculate an SLA due time from priority at creation, and flag work orders that breach it. | Must |
| FR-WO-080 | Closure shall require a root-cause category (selected from a configurable list) and an action-taken note. | Must |
| FR-WO-090 | The system shall record `startedAt` and `completedAt` and derive repair duration and machine downtime from them. | Must |
| FR-WO-100 | Users shall be able to create work orders manually, independent of any alert, for observed problems and planned work. | Must |
| FR-WO-110 | A technician shall be able to attach photographs to a work order. | Should |
| FR-WO-120 | Work orders shall be filterable by status, priority, machine, assignee, and date range. | Must |
| FR-WO-130 | An unassigned work order older than a configurable escalation period shall notify the Supervisor's manager. | Should |

**Default priority/SLA mapping (FR-WO-030 initial configuration, resolves OI-03)** — this mirrors BR-05/BR-06 in [02-System-Analysis.md](02-System-Analysis.md) §8, the canonical source; reproduced here so the SRS is self-contained:

| Alert severity | Criticality 1 (Curing Press) | Criticality 2–3 (other machines) |
|---|---|---|
| `CRITICAL` | **Urgent** — 1 h SLA | **High** — 4 h SLA |
| `WARNING` (escalated, FR-AL-065) | **High** — 4 h SLA | **Medium** — 24 h SLA |

A fourth tier, **Low — 72 h SLA**, applies only to manually-created work orders (FR-WO-100) with no alert origin; no alert severity maps to Low.

#### 3.2.4 Preventive Maintenance (FR-PM)

| ID | Requirement | Priority |
|---|---|---|
| FR-PM-010 | The system shall support recurring maintenance schedules per machine, defined by calendar interval (days) or accumulated runtime hours. | Must |
| FR-PM-020 | The system shall automatically generate a `PREVENTIVE` work order a configurable lead time before each schedule falls due. | Must |
| FR-PM-030 | Completing a preventive work order shall advance the schedule's next-due date from the completion date. | Must |
| FR-PM-040 | The system shall display a forward-looking maintenance calendar for the next 90 days. | Should |

#### 3.2.5 Real-Time Monitoring (FR-MO)

| ID | Requirement | Priority |
|---|---|---|
| FR-MO-010 | The dashboard shall display all monitored machines in a status grid, colour- and label-coded as `RUNNING`, `WARNING`, `ALARM`, `DOWN`, `MAINTENANCE`, or `OFFLINE`. | Must |
| FR-MO-020 | Selecting a machine shall display live gauges for each of its channels, with the configured warning and critical thresholds marked on the scale. | Must |
| FR-MO-030 | The dashboard shall display an active-alert panel ordered by severity then age. | Must |
| FR-MO-040 | The system shall display a trend chart of any channel over a user-selected window (1 h, 8 h, 24 h, 7 d). | Must |
| FR-MO-050 | When a machine has not reported for more than 3 polling intervals, its tile shall be shown as `OFFLINE` and its last-known values visibly marked as stale. | Must |
| FR-MO-060 | Live updates shall be delivered by server push; the client shall reconnect automatically after a dropped connection and backfill any missed state. | Must |

#### 3.2.6 Analytics & Reporting (FR-AN)

| ID | Requirement | Priority |
|---|---|---|
| FR-AN-010 | The system shall calculate MTBF per machine over a user-selected period as total operating time ÷ number of failure events. | Must |
| FR-AN-020 | The system shall calculate MTTR per machine as total repair time ÷ number of completed corrective work orders. | Must |
| FR-AN-030 | The system shall calculate availability as MTBF ÷ (MTBF + MTTR) and present it as a percentage. | Must |
| FR-AN-040 | The system shall report breakdown frequency and total downtime, grouped by machine, production stage, and root-cause category. | Must |
| FR-AN-050 | The system shall present breakdown trends over time with period-over-period comparison. | Must |
| FR-AN-060 | Any report shall be exportable to PDF and Excel. | Must |
| FR-AN-070 | Reports shall be filterable by date range, machine, production stage, and technician. | Must |
| FR-AN-080 | The system shall report SLA compliance as the percentage of work orders resolved within their SLA. | Should |

**Operating-time definition (FR-AN-010, resolves OI-04):** "operating time" is cumulative duration in `RUNNING` status (§3.2.5) — see A-06, §2.5.

#### 3.2.7 Administration & Security (FR-AD)

| ID | Requirement | Priority |
|---|---|---|
| FR-AD-010 | The system shall authenticate users with username and password, issuing a JWT access token and a refresh token. | Must |
| FR-AD-020 | The system shall enforce role-based access control for the roles Supervisor, Technician, Manager, and Administrator. | Must |
| FR-AD-030 | An Administrator shall be able to create, modify, deactivate, and reactivate user accounts. Accounts shall be deactivated, never hard-deleted, to preserve historical attribution. | Must |
| FR-AD-040 | An Administrator shall be able to manage machine master data, sensor channels, and scaling parameters. | Must |
| FR-AD-050 | Threshold rules shall be editable without a system restart or redeployment, and shall take effect within 60 seconds. | Must |
| FR-AD-060 | The system shall maintain an audit log of every configuration change, recording actor, timestamp, entity, and before/after values. | Must |
| FR-AD-070 | Threshold-rule changes shall be versioned, so a historical alert can be interpreted against the rule that was in force at the time. | Should |

### 3.3 Non-Functional Requirements

#### 3.3.1 Performance (NFR-PERF)

| ID | Requirement |
|---|---|
| NFR-PERF-010 | End-to-end latency from PLC read to dashboard display shall not exceed **10 seconds** at the 95th percentile (1 s poll + ≤5 s batch + ≤2 s processing + ≤2 s push). |
| NFR-PERF-020 | A `CRITICAL` alert shall result in a persisted work order within **5 seconds** of the backend receiving the triggering reading. |
| NFR-PERF-030 | The ingestion endpoint shall sustain **1,000 readings per second** with no growth in queue depth. |
| NFR-PERF-040 | Dashboard initial load shall complete within **3 seconds** on the plant LAN. |
| NFR-PERF-050 | Analytics queries over 12 months of history shall return within **10 seconds**. |
| NFR-PERF-060 | The system shall support at least **100 machines** and **500 sensor channels** without architectural change. |
| NFR-PERF-070 | The system shall support **50 concurrent web clients**. |

> **Capacity basis.** 100 machines × 5 channels × 1 Hz = 500 readings/s steady state, ≈43 M readings/day. NFR-PERF-030 provides 2× headroom for replay bursts after a gateway outage (FR-DA-040), which is the real peak this system must survive.

#### 3.3.2 Availability & Reliability (NFR-REL)

| ID | Requirement |
|---|---|
| NFR-REL-010 | The backend shall achieve 99.5% monthly availability, excluding the agreed Sunday maintenance window. |
| NFR-REL-020 | No sensor reading shall be lost during a backend outage of up to 30 minutes (see FR-DA-040). |
| NFR-REL-030 | The system shall recover automatically from backend restart without operator intervention and without duplicate alerts. |
| NFR-REL-040 | Database backups shall run daily with a Recovery Point Objective of 24 hours and a Recovery Time Objective of 4 hours. |
| NFR-REL-050 | An Edge Gateway failure shall be detected and reported as a system-level alert within 2 minutes. |

#### 3.3.3 Security (NFR-SEC)

| ID | Requirement |
|---|---|
| NFR-SEC-010 | All external traffic shall use TLS 1.3; plaintext HTTP shall be redirected, not served. |
| NFR-SEC-020 | Passwords shall be stored using a memory-hard adaptive hash (Argon2id or bcrypt, work factor ≥12). |
| NFR-SEC-030 | JWT access tokens shall expire within 60 minutes; refresh tokens within 7 days and shall be revocable. |
| NFR-SEC-040 | Authorisation shall be enforced server-side on every endpoint. Client-side role checks are presentation only and shall never be the sole control. |
| NFR-SEC-050 | The ingestion endpoint shall accept requests only from registered gateway credentials and shall be reachable only from the shop-floor network segment. |
| NFR-SEC-060 | All data access shall use parameterised queries; string-concatenated SQL is prohibited. |
| NFR-SEC-070 | Authentication events, authorisation failures, and configuration changes shall be logged with actor and source address. |
| NFR-SEC-080 | The system shall never expose PLC write capability through any API surface (see C-01). |

#### 3.3.4 Usability (NFR-USA)

| ID | Requirement |
|---|---|
| NFR-USA-010 | Primary technician actions shall be operable one-handed on a phone with a minimum touch-target size of 44 × 44 px. |
| NFR-USA-020 | Machine status shall be identifiable without relying on colour alone (WCAG 2.1 AA, SC 1.4.1). |
| NFR-USA-030 | Text and interface contrast shall meet WCAG 2.1 AA (4.5:1 body, 3:1 large text and UI components). |
| NFR-USA-040 | The dashboard shall be legible at 2 m distance on a wall-mounted shop-floor display. |
| NFR-USA-050 | A new technician shall be able to complete the assign→execute→close flow after ≤15 minutes of training. |
| NFR-USA-060 | The interface shall support Thai and English, selectable per user. |

#### 3.3.5 Maintainability & Portability (NFR-MNT)

| ID | Requirement |
|---|---|
| NFR-MNT-010 | Business logic shall be independent of the persistence layer, so that the time-series store can be replaced without changing domain code. |
| NFR-MNT-020 | Adding a new machine or sensor channel shall require configuration only — no code change and no redeployment. |
| NFR-MNT-030 | Adding support for a new PLC protocol shall be confined to the Edge Gateway layer. |
| NFR-MNT-040 | Unit-test line coverage of the domain and service layers shall be ≥70%. |
| NFR-MNT-050 | All components shall emit structured logs with a correlation ID that traces a reading from ingestion through to any resulting work order. |
| NFR-MNT-060 | The application shall be deployable via container images with externalised configuration. |

#### 3.3.6 Data Retention (NFR-DAT)

| ID | Requirement |
|---|---|
| NFR-DAT-010 | Raw readings shall be retained at full resolution for 90 days. |
| NFR-DAT-020 | Readings older than 90 days shall be downsampled to 1-minute averages and retained for 3 years. |
| NFR-DAT-030 | Alerts, work orders, and audit records shall be retained for 7 years and shall never be downsampled. |
| NFR-DAT-040 | Retention and downsampling shall run automatically without manual intervention. |

---

## 4. Requirement Prioritisation

**Requirement totals**

| Category | Count |
|---|---|
| External interface requirements (§3.1) | 17 |
| Functional requirements (§3.2) | 56 |
| Non-functional requirements (§3.3) | 36 |
| **Total** | **109** |

**Prioritisation of functional requirements (§3.2)**

| Priority | Meaning | Count |
|---|---|---|
| **Must** | Release is not viable without it | 49 |
| **Should** | Significant value; deferrable to a follow-up release | 7 |
| **Could** | Desirable, opportunistic | 0 (see §2.6) |

Interface and non-functional requirements are all mandatory for release.

**Minimum viable release** = FR-DA-*, FR-AL-010…090, FR-WO-010…100, FR-MO-*, FR-AD-010…060, plus all NFR-SEC and NFR-PERF-010/020. Analytics (FR-AN) and preventive maintenance (FR-PM) can follow once six weeks of real data exist to make the numbers meaningful.

## 5. Traceability

Each requirement traces forward to a use case in [02-System-Analysis.md](02-System-Analysis.md) and to a design element in [03-System-Design.md](03-System-Design.md).

| Requirement group | Use cases | Design section |
|---|---|---|
| FR-DA | UC-14 | 3.1 Edge Gateway, 3.2 Ingestion pipeline |
| FR-AL | UC-02, UC-11 | 3.3 Alert Engine |
| FR-WO | UC-03…UC-07 | 3.4 Work Order Service, 4.2 Work-order state machine |
| FR-PM | UC-13 | 3.5 Scheduling Service |
| FR-MO | UC-01 | 3.6 Real-time push, 5.1 Dashboard |
| FR-AN | UC-08, UC-09 | 3.7 Analytics Service |
| FR-AD | UC-10, UC-11, UC-12 | 3.8 Identity & Configuration, 6. Security design |

## 6. Open Issues

All five issues below were open in Draft v1.0, addressed to plant roles (Process Eng., Maintenance Mgr., Production Mgr., Plant IT) that do not exist for this project — this is a design-spec portfolio exercise, not a live deployment. Each issue was therefore resolved by the author as an explicit design decision rather than left pending indefinitely. Resolved 2026-08-21.

| ID | Issue | Resolution |
|---|---|---|
| OI-01 | Confirm threshold values for all channels with process engineering; the values in R4 are illustrative operating points, not agreed limits. | **Resolved as A-04** (§2.5): values are author-defined assumptions, not externally validated — by design. Full per-channel table (all 9 channels) is in §2.1, "Threshold values (illustrative)"; two values (CP-001 `TEMP_MOLD`, CP-001 vibration critical) come from earlier R4/sequence-diagram work, the rest derived by one explicit ±10 %/±20 % rule stated there. |
| OI-02 | Confirm whether a `WARNING` alert should create a work order or only notify. Current spec: notify only. | **Resolved as FR-AL-065 / FR-WO-015**: neither "notify only" nor "always create a work order." A `WARNING` that persists 5 consecutive samples without clearing auto-creates a work order (reusing the FR-AL-060 auto-clear count for consistency); a transient `WARNING` that clears on its own does not. This also reconciles a pre-existing inconsistency between the §6.1/§6.2 flowcharts (WARNING never auto-created) and BR-05 (already defined a priority for `WARNING`, implying it should be able to reach a work order) in [02-System-Analysis.md](02-System-Analysis.md) — both diagrams updated to match. |
| OI-03 | Confirm SLA targets per priority level. | **Resolved** — see the priority/SLA mapping table under FR-WO-030 (§3.2.3), which mirrors BR-05/BR-06 ([02-System-Analysis.md](02-System-Analysis.md) §8, already fully specified there): four SLA tiers, 1 h (Urgent) to 72 h (Low, manual work orders only). |
| OI-04 | Confirm whether "operating time" for MTBF means powered-on time or producing time — the two give materially different numbers. | **Resolved as A-06** (§2.5): powered-on (`RUNNING`-status) time, not producing time — a deliberate V1 simplification, flagged as a known accuracy tradeoff since distinguishing idle-but-running from producing needs a machine-state input not currently in scope. |
| OI-05 | Confirm LINE OA availability, or select an alternative push channel. | **Resolved** — LINE OA confirmed per the R4 diagram's Alert Engine (Line OA · Email · Popup); FR-AL-090 already specifies this. No change needed. |

---

## Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-08-16 | Warut Mumchanda | Initial specification derived from process and architecture diagrams R3–R5 |
| 1.1 | 2026-08-21 | Warut Mumchanda | Resolved all 5 open issues from v1.0 (§6): added FR-AL-065/FR-WO-015 (WARNING-persistence escalation), priority/SLA mapping table (FR-WO-030), criticality levels for EX-002/BM-001, updated A-04 and added A-06 (threshold-value provenance, MTBF operating-time definition); reconciled with pre-existing content in 02-System-Analysis.md and 03-System-Design.md (BR-05/BR-06, UC-03, `ShouldRaiseWorkOrder()`) |
| 1.2 | 2026-08-21 | Warut Mumchanda | Filled in the full per-channel threshold table (§2.1) for all 9 monitored channels — previously only CP-001 temperature and vibration had values |
