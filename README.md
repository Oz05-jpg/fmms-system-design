# FMMS — Factory Maintenance Management System
### System Analysis & Design Documentation

An IoT-driven maintenance management system for a tire manufacturing plant. Sensor data from PLC-connected machinery is acquired at the edge, evaluated against configurable thresholds, and converted automatically into assigned maintenance work orders — replacing a reactive, paper-based maintenance process with a measurable one.

**Role:** System analysis and design — requirements elicitation, use case modelling, domain modelling, architecture, and data design.

> **Scope note.** FMMS is an independent design exercise modelled on a *generic* tire manufacturing process. It does not describe, and is not derived from, the systems of any specific facility or employer. Process stages, equipment classes, protocols, and parameter ranges are drawn from publicly documented industry practice; machine identifiers, network addressing, and threshold values are illustrative.

---

## Documents

| # | Document | Standard | Contents |
|---|---|---|---|
| 01 | **[Software Requirements Specification](01-SRS.md)** | IEEE 830-1998 | Scope, constraints, 109 traceable requirements, capacity basis, open issues |
| 02 | **[System Analysis](02-System-Analysis.md)** | UML 2.5 | Actor model, 16 use cases, 4 expanded specifications, domain model, activity and sequence diagrams, 15 business rules |
| 03 | **[System Design](03-System-Design.md)** | IEEE 1016-2009 | Layered architecture, 9 architecture decisions, class design, 3 state machines, ER schema, API contract, deployment and security design |
| — | **[Diagrams & Design System](diagrams/README.md)** | Mermaid | Three reference diagrams plus the colour, typography, and diagram-style tokens they share |

Read in order. Each document traces forward to the next; §5 of the SRS, §9 of the Analysis, and §11 of the Design are the traceability matrices that connect them.

---

## Design vs what is built

The design below is deliberately larger than the application built from it. Code lives in separate repositories:

| Repo | Role |
|---|---|
| [FMMS-Machine-Monitoring](https://github.com/Oz05-jpg/FMMS-Machine-Monitoring) | The main portfolio build: a smaller scope (single ASP.NET Core MVC app, simulated sensor data) re-designed from this spec |
| [FMMS-Core](https://github.com/Oz05-jpg/FMMS-Core) | A full-feature base built ticket by ticket while learning |

| | Built app (FMMS-Machine-Monitoring) | Design capacity (this repo) |
|---|---|---|
| Machines / channels | 3 machines, 9 simulated channels | at least 100 machines, 500 channels (NFR-PERF-060) |
| Load | one simulated reading per channel every 5 s | ≈ 43 M readings/day (SRS capacity basis) |
| Architecture | single MVC app + background services | 4 layers: edge gateway, backend, time-series store, React SPA |

Everything labelled *Target* below is design intent, not shipped functionality.

## System at a glance

> **Target architecture (design capacity).** The diagram shows the full design. The built application implements a smaller version of it.

```mermaid
flowchart LR
    subgraph L1["L1 · Shop Floor"]
        M["Machines + PLCs<br/>Modbus TCP · OPC-UA"]
    end
    subgraph L2["L2 · Edge"]
        GW["Node-RED Gateway<br/>convert · threshold · buffer"]
    end
    subgraph L3["L3 · Application"]
        BE[".NET Core 8<br/>ingest · alert · work order · analytics"]
        DB[("SQL Server +<br/>Time-Series DB")]
        BE --- DB
    end
    subgraph L4["L4 · Presentation"]
        FE["React SPA<br/>monitor · manage · report"]
    end

    M -->|"poll 1s"| GW
    GW -->|"batch 5s<br/>JSON / TLS 1.3"| BE
    BE -->|"REST + SignalR"| FE

    style L1 fill:#3d2817,stroke:#c98b3a,color:#fff
    style L2 fill:#1a3d2e,stroke:#4ac98b,color:#fff
    style L3 fill:#1e3a5f,stroke:#4a90d9,color:#fff
    style L4 fill:#3d1e3f,stroke:#c94ad9,color:#fff
```

**Monitored equipment (target initial deployment — simulated in the built app)**

| Machine | Code | Stage | PLC | Protocol | Channels |
|---|---|---|---|---|---|
| Curing Press #1 | `CP-001` | 5 — Curing *(most critical)* | Mitsubishi Q-Series | Modbus TCP | Temperature, Pressure, Vibration |
| Extruder #2 | `EX-002` | 3A — Component Prep | Mitsubishi FX-Series | Modbus TCP | Heater temp, Motor current, Speed |
| Banbury Mixer #1 | `BM-001` | 2 — Internal Mixing | Mitsubishi iQ-R | OPC-UA | Bearing vibration, Motor temp, Power |

---

## Key design positions

These are the decisions where the obvious answer was the wrong one:

**Alerts and work orders are separate things.** An alert is an observation about a signal; a work order is a commitment of human labour. Collapsing them — as the original architecture sketch implied — makes deduplication impossible and corrupts MTBF, which must count failures rather than signal excursions. *(Analysis §5.1, BR-07, BR-10)*

**The edge detects, the backend decides.** Threshold evaluation runs in both tiers. The edge copy means a critical condition is still caught during a backend outage; the backend copy is authoritative because the edge holds a rule cache that can be stale. *(Design AD-01, AD-02)*

**Alerting is asymmetric on purpose.** Three consecutive breaching samples to raise, five in-range samples to clear. Quick to alarm, slow to relax. *(BR-02, BR-03)*

**Stale data is never shown as current.** A dashboard reporting a comfortable 180 °C because the last successful PLC read was twenty minutes ago is the most dangerous failure mode this class of system has. Unreachable channels are marked `BAD` quality and the machine goes `OFFLINE`. *(FR-HW-040, FR-MO-050)*

**Threshold rules are versioned.** An alert raised in March must be interpretable against March's rule. Without versioning, every historical alert becomes unauditable the first time a threshold is edited. *(BR-13, FR-AD-070)*

**The system can never write to a PLC.** Enforced twice: no write code path exists in any layer, and the shop-floor firewall permits no inbound connection. A configuration mistake alone must not be sufficient to move a setpoint. *(C-01, AD-09)*

---

## Diagrams

Version-controlled alongside the documents, rendered natively by GitHub. Palette and typography follow the [design system](diagrams/README.md), whose tokens are carried over from the original Figma prototypes.

| # | Diagram | Shows |
|---|---|---|
| 01 | **[Production Process](diagrams/01-production-process.md)** | 7-stage tire manufacturing flow, per-stage failure modes, QC gate, instrumented stages |
| 02 | **[IoT Data Flow Architecture](diagrams/02-iot-data-flow.md)** | Four-layer path from PLC register to dashboard, with protocols, payload, and latency budget |
| 03 | **[System Overview](diagrams/03-system-overview.md)** | The closed maintenance cycle: sensor data → alerts → work orders → insights |
| 04 | **[Maintenance Workflow](diagrams/04-maintenance-workflow.md)** | Swimlane process across four actors — detection, assignment, execution, analytics — with status badges and decision rules |

---

## Notation

Diagrams are Mermaid, rendered natively by GitHub. UML 2.5 conventions: `«include»` for mandatory sub-behaviour, `«extend»` for conditional. Requirement keywords follow RFC 2119 — **shall** is mandatory, **should** is recommended.

## Status

Design study, latest revision **v1.2 (2026-08-21)** — see the [revision history](01-SRS.md#revision-history). The five open issues from v1.0 are resolved in [SRS §6](01-SRS.md#6-open-issues) as documented author assumptions (for example illustrative threshold values), not as values confirmed by a plant. This repository contains design documents only, no code.
