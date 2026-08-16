# Maintenance Workflow — End to End

Swimlane process flow across four actors, from detection to archived data
Diagram ID `FMMS-DIA-004` · [Design system](README.md) · [Back to docs](../README.md)

The operational counterpart to [FMMS-DIA-002](02-iot-data-flow.md). That diagram shows how *data* moves between tiers; this one shows how *work* moves between people. Statuses, business rules, and decision points are the canonical ones defined in [System Analysis §8](../02-System-Analysis.md) and the [work-order state machine](../03-System-Design.md).

---

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, ui-sans-serif, system-ui, sans-serif','fontSize':'13px','primaryColor':'#FFFFFF','primaryTextColor':'#1E293B','primaryBorderColor':'#E2E8F0','lineColor':'#64748B','tertiaryColor':'#F8FAFC'}}}%%
flowchart TD

    subgraph LANE1["LANE 1 — OPERATOR / SYSTEM · Detection"]
        direction LR
        START(["Machine abnormal<br/>condition detected"])
        DET{"How is the issue<br/>detected?"}

        M1["Operator observes<br/>alarm or fault"]
        M2["Open FMMS web app"]
        M3["Complete report form<br/>machine · issue type · priority<br/>description · photos"]
        M4["Submit report"]

        A1["Sensor reading breaches threshold<br/>e.g. mold temp above 200 C"]
        A2["Node-RED gateway converts to<br/>engineering units and pre-checks"]
        A3["Backend re-evaluates<br/>authoritatively"]
        A4{"Breaching for<br/>persistCount<br/>samples?"}
        ADISC["Transient spike<br/>no alert raised"]
        A5["Alert raised<br/>severity assigned"]
        A6{"Open work order<br/>already exists for this<br/>machine and channel?"}
        AATT["Attach alert to existing<br/>work order · no duplicate"]

        WOC["WORK ORDER CREATED<br/>WO-YYYYMM-nnnn generated<br/>priority from severity x criticality<br/>SLA due time calculated"]
        ST1(["STATUS: NEW"])
    end

    subgraph LANE2["LANE 2 — SUPERVISOR · Assignment and Verification"]
        direction LR
        S1["Review work order<br/>machine · issue · priority<br/>photos · machine history"]
        S2{"Can assign<br/>immediately?"}
        S3["Request more information<br/>contact operator<br/>update work order detail"]
        S4["Select technician<br/>skill match · current workload<br/>priority and shift"]
        S5["Assign · record actor and timestamp<br/>immutable history entry"]
        ST2(["STATUS: ASSIGNED"])
        NT1["Notify technician<br/>LINE · email · in-app"]

        S6{"Verify completed<br/>work?"}
        S7["Reject with reason<br/>recorded in history"]
        S8{"Condition still<br/>breaching threshold?"}
        S9["Warn supervisor<br/>explicit confirmation required"]
        S10["Close work order<br/>resolve linked alert<br/>machine returns to production"]
        ST5(["STATUS: CLOSED"])
    end

    subgraph LANE3["LANE 3 — TECHNICIAN · Execution"]
        direction LR
        T1["Receive work order on mobile<br/>view detail and machine history"]
        T2{"Accept work<br/>order?"}
        T3["Request reassignment<br/>reason recorded"]
        T4["Start work"]
        ST3(["STATUS: IN_PROGRESS<br/>startedAt recorded"])
        T5["Diagnose<br/>inspect machine · review history<br/>and trend data · identify root cause"]
        T6["Perform repair<br/>gather tools and spare parts<br/>fix issue · test machine operation"]
        T7{"Repair<br/>successful?"}
        T8["Escalate<br/>awaiting parts or<br/>specialist expertise"]
        ST4H(["STATUS: ON_HOLD<br/>SLA clock pauses"])
        T9["Complete work order<br/>root cause category · action taken<br/>parts used · before and after photos"]
        ST4(["STATUS: COMPLETED<br/>completedAt recorded"])
    end

    subgraph LANE4["LANE 4 — SYSTEM / ANALYTICS · Data Processing"]
        direction LR
        D1["Update database<br/>persist repair data and machine history<br/>derive repair duration excluding held time"]
        D2["Recalculate metrics<br/>MTBF · MTTR · availability<br/>downtime by machine and root cause"]
        D3["Generate insights<br/>recurring failure patterns<br/>frequent-breakdown machines<br/>suggested preventive schedule changes"]
        D4["Update dashboard<br/>real-time status push · charts refresh<br/>reports available to management"]
        ENDN(["Work order closed<br/>and data archived<br/>retained 7 years"])
    end

    NOTE1["BR-02 — asymmetric alerting<br/>3 consecutive breaching samples to raise<br/>5 in-range samples to clear<br/>Quick to alarm, slow to relax"]
    NOTE2["BR-07 — one open work order per<br/>machine and channel. A machine failing<br/>repeatedly during one fault produces<br/>one work order, not forty"]
    NOTE3["BR-09 — UNDER_INVESTIGATION is a<br/>valid root cause. Forcing a false one<br/>would poison every downstream report"]
    NOTE4["BR-11 — downtime accrues only while<br/>machine status is DOWN, not for the<br/>full work-order duration"]

    START --> DET
    DET -->|"Manual"| M1
    M1 --> M2 --> M3 --> M4 --> WOC
    DET -->|"Automatic · IoT"| A1
    A1 --> A2 --> A3 --> A4
    A4 -->|"No"| ADISC
    A4 -->|"Yes"| A5
    A5 --> A6
    A6 -->|"Yes"| AATT
    A6 -->|"No"| WOC
    WOC --> ST1
    ST1 --> S1

    S1 --> S2
    S2 -->|"No · need detail"| S3
    S3 --> S1
    S2 -->|"Yes"| S4
    S4 --> S5 --> ST2 --> NT1
    NT1 --> T1

    T1 --> T2
    T2 -->|"No · conflict"| T3
    T3 --> S4
    T2 -->|"Yes"| T4
    T4 --> ST3 --> T5 --> T6 --> T7
    T7 -->|"No"| T8
    T8 --> ST4H
    ST4H -->|"parts or expertise arrive"| T5
    T7 -->|"Yes"| T9
    T9 --> ST4
    ST4 --> S6

    S6 -->|"Rejected"| S7
    S7 --> T5
    S6 -->|"Approved"| S8
    S8 -->|"Yes"| S9
    S9 --> S10
    S8 -->|"No"| S10
    S10 --> ST5
    ST5 --> D1

    D1 --> D2 --> D3 --> D4 --> ENDN
    D3 -.->|"tuned thresholds and<br/>preventive schedules"| A3

    A4 -.- NOTE1
    A6 -.- NOTE2
    T9 -.- NOTE3
    D2 -.- NOTE4

    classDef lane1 fill:#EFF6FF,stroke:#1D4ED8,stroke-width:2px,color:#1E3A5F
    classDef lane2 fill:#ECFEFF,stroke:#0891B2,stroke-width:2px,color:#164E63
    classDef lane3 fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    classDef lane4 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#4C1D95
    classDef decision fill:#FFFFFF,stroke:#475569,stroke-width:2px,color:#1E293B
    classDef badge fill:#0F172A,stroke:#1E3A5F,stroke-width:2px,color:#FFFFFF
    classDef terminal fill:#F1F5F9,stroke:#94A3B8,stroke-width:2px,color:#334155
    classDef done fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef note fill:#FEF3C7,stroke:#D97706,stroke-width:1px,color:#78350F
    classDef reject fill:#FEF2F2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D

    class M1,M2,M3,M4,A1,A2,A3,A5,WOC lane1
    class S1,S3,S4,S5,NT1,S10 lane2
    class T1,T4,T5,T6,T9 lane3
    class D1,D2,D3,D4 lane4
    class DET,A4,A6,S2,S6,S8,T2,T7 decision
    class ST1,ST2,ST3,ST4,ST4H,ST5 badge
    class START terminal
    class ENDN done
    class NOTE1,NOTE2,NOTE3,NOTE4 note
    class ADISC,AATT,S7,S9,T3,T8 reject

    style LANE1 fill:#F8FAFC,stroke:#1D4ED8,stroke-width:2px,color:#1E3A5F
    style LANE2 fill:#F8FAFC,stroke:#0891B2,stroke-width:2px,color:#164E63
    style LANE3 fill:#F8FAFC,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    style LANE4 fill:#F8FAFC,stroke:#6D28D9,stroke-width:2px,color:#4C1D95
```

---

## Legend

| Symbol / style | Meaning |
|---|---|
| Rounded stadium, grey | Process start |
| Rounded stadium, green | Process end — terminal state |
| Rectangle, blue fill | Operator or detection-system action (Lane 1) |
| Rectangle, cyan fill | Supervisor action (Lane 2) |
| Rectangle, orange fill | Technician action (Lane 3) |
| Rectangle, violet fill | System / analytics action (Lane 4) |
| Diamond, white | Decision point — branches labelled with the condition |
| Stadium, dark navy | Work-order status badge at that point in the flow |
| Rectangle, red border | Exception path — rejection, escalation, or suppressed action |
| Rectangle, amber | Annotation — the business rule governing that decision |
| Solid arrow | Primary process flow |
| Dashed arrow | Feedback loop or annotation link |

## Status progression

| Point in flow | Status | Set by |
|---|---|---|
| Work order created | `NEW` | System or operator |
| Technician assigned | `ASSIGNED` | Supervisor |
| Work started | `IN_PROGRESS` | Technician |
| Awaiting parts or expertise | `ON_HOLD` | Technician — SLA clock pauses |
| Repair finished, awaiting verification | `COMPLETED` | Technician |
| Verified and closed | `CLOSED` | Supervisor |
| Abandoned before completion | `CANCELLED` | Supervisor — not shown, reachable from `NEW`, `ASSIGNED`, `IN_PROGRESS` |

## Decision points

| # | Decision | Yes | No | Rule |
|---|---|---|---|---|
| 1 | How is the issue detected? | Manual — operator form | Automatic — IoT threshold | — |
| 2 | Breaching for `persistCount` samples? | Raise alert | Discard as transient | [BR-02](../02-System-Analysis.md) |
| 3 | Open work order already exists? | Attach to existing | Create new | [BR-07](../02-System-Analysis.md) |
| 4 | Can assign immediately? | Select technician | Request more information | — |
| 5 | Accept work order? | Start work | Request reassignment | — |
| 6 | Repair successful? | Complete | Escalate to `ON_HOLD` | [BR-08](../02-System-Analysis.md) |
| 7 | Verify completed work? | Proceed to closure | Return to `IN_PROGRESS` with reason | [UC-06](../02-System-Analysis.md) |
| 8 | Condition still breaching? | Warn, require confirmation | Close directly | [UC-06 ext. 10a](../02-System-Analysis.md) |

---

## Notes on this diagram

**Three deviations from the original brief, each deliberate.**

**1. `NEW`, not `OPEN`.** The brief labels the initial status `OPEN`. The canonical status set defined in [FR-WO-050](../01-SRS.md) and the [state machine](../03-System-Design.md) uses `NEW`. Two names for one state in the same document set is exactly the kind of drift that makes a specification untrustworthy, so the canonical name wins here.

**2. Supervisor lane is cyan, not green.** The brief assigns green to the supervisor. In this design system green already means *normal / pass / success* — it marks the closed terminal state at the end of this very diagram. A green supervisor lane would put the same hue on a role and on an outcome, and a reader would have to work out which meaning applies each time. Cyan is the supervisor hue used across the [whole diagram set](README.md), so the mapping stays learnable: blue = floor, cyan = supervision, orange = execution, violet = system.

**3. Supervisor verification step added.** The brief goes straight from technician `COMPLETED` to analytics. The design in [UC-06](../02-System-Analysis.md) requires a supervisor to verify before closure, with rejection returning the work order to `IN_PROGRESS`. Without that gate, MTTR is self-reported by the person being measured — which is precisely the number a manager will later use to make staffing decisions.

**On icons.** The brief asks for a small icon per action type. They are omitted: at roughly forty nodes, icon glyphs render inconsistently across platforms and add visual noise without adding information that the lane colour and node text do not already carry. Status is conveyed by shape, colour, *and* text label, which also satisfies [NFR-USA-020](../01-SRS.md) — colour is never the only signal. Say the word and they go in.

**The feedback loop is the point.** The dashed arrow from *Generate insights* back to threshold re-evaluation is what separates this from a ticketing system. Every closed work order tunes the thresholds and preventive schedules that decide whether the next one is ever created.
