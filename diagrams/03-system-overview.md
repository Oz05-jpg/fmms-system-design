# System Overview

End-to-end IoT-driven maintenance cycle
Diagram ID `FMMS-DIA-003` · [Design system](README.md) · [Back to docs](../README.md)

The one-page view. Four components, one closed loop — insight from the last breakdown changes how the next one is prevented.

---

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, ui-sans-serif, system-ui, sans-serif','fontSize':'14px','primaryColor':'#FFFFFF','primaryTextColor':'#1E293B','primaryBorderColor':'#E2E8F0','lineColor':'#64748B','tertiaryColor':'#F8FAFC'}}}%%
flowchart LR
    C1["1 · SHOP FLOOR<br/>Machines and Sensors<br/><br/>Machines with IoT sensors monitor<br/>temperature, vibration and pressure in real time<br/><br/>Curing Press · Extruder · Mixer"]

    C2["2 · EDGE GATEWAY<br/>Data Collection<br/><br/>Collects sensor data, checks thresholds<br/>and triggers alerts automatically<br/><br/>Node-RED · Modbus · MQTT"]

    C3["3 · FMMS WEB APPLICATION<br/>Maintenance System<br/><br/>Work order management, technician<br/>assignment and repair tracking<br/><br/>.NET Core 8 · SQL Server"]

    C4["4 · DASHBOARD AND REPORTS<br/>Analytics and Insights<br/><br/>Real-time monitoring, MTBF and MTTR analysis<br/>and preventive maintenance planning<br/><br/>Supervisors · Technicians · Managers"]

    HUB(["FMMS<br/>FACTORY MAINTENANCE<br/>MANAGEMENT SYSTEM<br/><br/>Reduce downtime<br/>Preventive maintenance<br/>Data-driven decisions"])

    C1 -->|"Sensor Data"| C2
    C2 -->|"Alerts and Events"| C3
    C3 -->|"Work Orders"| C4
    C4 -.->|"Insights — thresholds and schedules tuned"| C1

    C1 -.- HUB
    C2 -.- HUB
    C3 -.- HUB
    C4 -.- HUB

    classDef l1 fill:#EFF6FF,stroke:#1D4ED8,stroke-width:2px,color:#1E3A5F
    classDef l2 fill:#ECFEFF,stroke:#0891B2,stroke-width:2px,color:#164E63
    classDef l3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#4C1D95
    classDef l4 fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    classDef hub fill:#0F172A,stroke:#1E3A5F,stroke-width:3px,color:#FFFFFF

    class C1 l1
    class C2 l2
    class C3 l3
    class C4 l4
    class HUB hub
```

---

## The loop, stated as outcomes

| Stage | Input | Output | Value delivered |
|---|---|---|---|
| Shop Floor | Physical machine condition | Raw sensor signals | Condition becomes observable |
| Edge Gateway | Raw signals | Normalised readings, threshold verdicts | Observation becomes a judgement |
| FMMS Web App | Threshold verdicts | Assigned, tracked work orders | Judgement becomes committed human work |
| Dashboard | Completed work history | MTBF, MTTR, downtime, trends | Work becomes evidence |
| *(loop back)* | Evidence | Revised thresholds and PM schedules | Evidence prevents the next failure |

The dashed return arrow is the point of the whole system. Without it this is a notification tool; with it, it is a maintenance programme that gets better each cycle.

## What changes for each role

| Role | Before FMMS | After FMMS |
|---|---|---|
| **Supervisor** | Learns of a fault when someone walks over to report it | Sees the machine tile change colour, with a work order already created |
| **Technician** | Paper job card, verbal handover, history in a filing cabinet | Work order on a phone with trigger value, threshold, and full machine history |
| **Manager** | "The curing press breaks a lot" | MTBF 412 h, MTTR 3.2 h, availability 99.2%, downtime by root cause |

## Notes

**This is the diagram that goes first.** It is the only one a non-technical stakeholder needs to understand what the system does. The other two ([production process](01-production-process.md), [data flow](02-iot-data-flow.md)) answer questions this one deliberately leaves out.

**Four components, not four tiers.** The layering in [FMMS-DIA-002](02-iot-data-flow.md) is an implementation concern. Here the split is by *what the stage contributes*, which is why analytics gets equal billing with the application server despite being a much smaller piece of software.

**The colours mean the same thing here as everywhere else.** Blue is shop floor, cyan is edge, violet is application, orange is presentation — consistent across all three diagrams ([design system](README.md)).
