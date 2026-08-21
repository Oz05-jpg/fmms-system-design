# IoT Data Flow Architecture

Factory machine monitoring — PLC register to dashboard
Diagram ID `FMMS-DIA-002` · [Design system](README.md) · [Back to docs](../README.md)

Traces the full path a sensor value takes through the four layers. Design rationale for each hop is in [System Design §2](../03-System-Design.md).

---

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, ui-sans-serif, system-ui, sans-serif','fontSize':'14px','primaryColor':'#FFFFFF','primaryTextColor':'#1E293B','primaryBorderColor':'#E2E8F0','lineColor':'#64748B','tertiaryColor':'#F8FAFC'}}}%%
flowchart TB
    subgraph L1["LAYER 1 — SHOP FLOOR · Physical"]
        direction LR
        CP["CURING PRESS · CP-001<br/>PLC: Mitsubishi Q-Series<br/>Protocol: Modbus TCP<br/>Temperature 180 C<br/>Pressure 200 bar<br/>Vibration 2.5 mm/s"]
        EX["EXTRUDER · EX-002<br/>PLC: Mitsubishi FX-Series<br/>Protocol: Modbus TCP<br/>Heater zones 165 C<br/>Motor current 42 A<br/>Speed 1450 rpm"]
        BM["BANBURY MIXER · BM-001<br/>PLC: Mitsubishi iQ-R<br/>Protocol: OPC-UA<br/>Bearing vibration 3.1 mm/s<br/>Motor temp 72 C<br/>Power draw 18.4 kW"]
    end

    NET["NETWORK — Ethernet / PROFINET<br/>Raw signals · polling interval 1 s"]

    subgraph L2["LAYER 2 — EDGE GATEWAY · Node-RED"]
        direction TB
        N1["1 · PROTOCOL INPUT<br/>Modbus TCP and OPC-UA readers<br/>Poll every 1 s"]
        N2["2 · UNIT CONVERTER<br/>raw x scalingFactor plus offset<br/>1800 becomes 180.0 C"]
        N3["3 · THRESHOLD PRE-CHECK<br/>Cached rule set, refreshed every 60 s<br/>Detects breaches during backend outage"]
        N4["4 · BUFFER AND DURABLE SPOOL<br/>Batch every 5 s<br/>30 min retention, replay in order"]
        N5["5 · PUBLISHER<br/>HTTPS POST or MQTT<br/>TLS 1.3 · gzip · gateway API key"]
        N1 --> N2 --> N3 --> N4 --> N5
    end

    PAYLOAD["PAYLOAD — application/json<br/>machineCode, channelCode, recordedAt,<br/>value, unit, quality, edgeStatus"]

    subgraph L3["LAYER 3 — APPLICATION SERVER · .NET Core 8"]
        direction TB
        API["API CONTROLLER<br/>POST /api/v1/iot/readings<br/>Authenticate gateway · validate schema<br/>Rate limit, 429 on excess"]
        ING["INGESTION SERVICE<br/>Resolve master data<br/>Drop duplicates on machine plus channel plus timestamp<br/>Persist readings"]
        AE["ALERT ENGINE<br/>Authoritative threshold evaluation<br/>Persist count 3 to raise, clear count 5 to clear<br/>Deduplicate against active alert"]
        WOS["WORK ORDER SERVICE<br/>Auto-create on critical alert, or on<br/>warning unclearing for 5 samples<br/>Priority from severity x criticality<br/>SLA due time · immutable history"]
        NOTS["NOTIFICATION SERVICE<br/>Transactional outbox<br/>Retry with backoff, dead-letter"]
        API --> ING --> AE --> WOS --> NOTS
    end

    SQL[("SQL SERVER<br/>Machines · SensorChannels<br/>ThresholdRules · Alerts<br/>WorkOrders · WorkOrderHistory<br/>Users · Roles · AuditLog")]
    TSDB[("TIME-SERIES DB<br/>sensor_readings — 90 d full resolution<br/>trend_rollup_1m and 1h — 3 y<br/>anomaly_log")]

    subgraph L4["LAYER 4 — PRESENTATION · React SPA"]
        direction LR
        MON["REAL-TIME MONITORING<br/>Live gauges with threshold bands<br/>Colour and label coded status grid<br/>Active alert panel<br/>Push updates, no polling"]
        WOUI["WORK ORDER MANAGEMENT<br/>Auto-created and manual work orders<br/>Filter by status, priority, machine, assignee<br/>Assign · update · close<br/>SLA tracking and escalation"]
        RPT["ANALYTICS AND REPORTS<br/>MTBF · MTTR · availability<br/>Breakdown trends and downtime Pareto<br/>Export to PDF and Excel"]
    end

    ROLES["USER ROLES<br/>Supervisor — monitor, acknowledge, assign, close<br/>Technician — receive, update, record root cause<br/>Manager — analytics and budget decisions<br/>Administrator — master data, rules, users"]

    EXTSVC["EXTERNAL — LINE Messaging API · SMTP relay"]

    CP --> NET
    EX --> NET
    BM --> NET
    NET --> N1
    N5 --> PAYLOAD
    PAYLOAD --> API
    ING --> TSDB
    AE --> SQL
    WOS --> SQL
    NOTS --> EXTSVC
    SQL --> MON
    TSDB --> MON
    SQL --> WOUI
    SQL --> RPT
    TSDB --> RPT
    MON --- ROLES
    WOUI --- ROLES
    RPT --- ROLES

    classDef l1 fill:#EFF6FF,stroke:#1D4ED8,stroke-width:2px,color:#1E3A5F
    classDef l2 fill:#ECFEFF,stroke:#0891B2,stroke-width:2px,color:#164E63
    classDef l3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#4C1D95
    classDef l4 fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    classDef pipe fill:#F1F5F9,stroke:#94A3B8,stroke-width:1px,color:#334155
    classDef store fill:#FFFFFF,stroke:#475569,stroke-width:2px,color:#1E293B

    class CP,EX,BM l1
    class N1,N2,N3,N4,N5 l2
    class API,ING,AE,WOS,NOTS l3
    class MON,WOUI,RPT l4
    class NET,PAYLOAD,ROLES,EXTSVC pipe
    class SQL,TSDB store
```

---

## Transport contract

| Hop | Protocol | Cadence | Security |
|---|---|---|---|
| PLC → Gateway | Modbus TCP (FC 3/4), OPC-UA | Poll 1 s | Shop-floor VLAN, read-only |
| Gateway → Backend | HTTPS POST or MQTT, JSON | Batch 5 s | TLS 1.3, gateway API key or mTLS |
| Backend → Browser | REST, JSON | On demand | TLS 1.3, JWT bearer |
| Backend → Browser | SignalR WebSocket | Server push | TLS 1.3, JWT, role-scoped groups |

## Sample payload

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
    }
  ]
}
```

## Latency budget

| Segment | Budget |
|---|---|
| PLC poll interval | ≤ 1 s |
| Edge batch interval | ≤ 5 s |
| Backend processing and persistence | ≤ 2 s |
| SignalR push to client | ≤ 2 s |
| **End to end, 95th percentile** | **≤ 10 s** ([NFR-PERF-010](../01-SRS.md)) |

Critical alert to persisted work order is a tighter, separate budget: **≤ 5 s** from the backend receiving the triggering reading ([NFR-PERF-020](../01-SRS.md)).

## Notes

**Thresholds are evaluated twice, deliberately.** The edge copy (node 3) means a critical condition is still caught when the backend is unreachable. The backend copy is authoritative because the edge holds a cached rule set that can be up to 60 seconds stale. Neither alone is sufficient — see [AD-01 and AD-02](../03-System-Design.md).

**Persistence is split by access pattern, not by preference.** Readings are append-only, high-volume, and queried by time range; work orders are transactional and relational. At 100 machines the reading stream is roughly 43 M rows per day, which makes retention policy and range queries painful in a relational engine ([AD-03](../03-System-Design.md)).

**Replay is the real peak load.** Steady state is ~500 readings/s. After a 30-minute gateway outage the spool replays, which is why the ingestion endpoint is specified at 1,000 readings/s and why writes must be idempotent ([AD-08](../03-System-Design.md)).

**No path writes to a PLC.** Every arrow crossing the shop-floor boundary points upward. This is enforced by the absence of any write code path *and* by a one-way firewall rule ([C-01, AD-09](../03-System-Design.md)).
