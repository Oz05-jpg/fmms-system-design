# Production Process — Tire Manufacturing

Complete vertical flow, raw materials to finished goods · 7 production stages
Diagram ID `FMMS-DIA-001` · [Design system](README.md) · [Back to docs](../README.md)

Failure modes shown per stage are the conditions [FMMS](../README.md) is built to detect. Stages carrying an instrumented machine are marked; the mapping to sensor channels is in [SRS §2.1](../01-SRS.md).

---

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, ui-sans-serif, system-ui, sans-serif','fontSize':'14px','primaryColor':'#FFFFFF','primaryTextColor':'#1E293B','primaryBorderColor':'#E2E8F0','lineColor':'#64748B','tertiaryColor':'#F8FAFC'}}}%%
flowchart TD
    RM["STAGE 1 — RAW MATERIALS<br/>Natural Rubber · Synthetic Rubber · Chemicals<br/>Steel Wire · Fabric"]

    MIX["STAGE 2 — INTERNAL MIXING<br/>Internal Mixer, Banbury type<br/>Mix rubber plus chemicals under high pressure and heat<br/>Output: rubber compound sheets"]
    MIXR["Failure modes<br/>Temperature control deviation<br/>Bearing wear and failure<br/>Rotor speed irregularity"]
    MIXS(["INSTRUMENTED — BM-001<br/>bearing vibration · motor temp · power draw"])

    EXT["STAGE 3A — EXTRUDER<br/>Tread · Sidewall · Bead filler"]
    EXTR["Failure modes<br/>Heater failure<br/>Screw clogging"]
    EXTS(["INSTRUMENTED — EX-002<br/>heater-zone temp · motor current · screw speed"])

    CAL["STAGE 3B — CALENDER<br/>Body ply · Inner liner · Steel belts"]
    CALR["Failure modes<br/>Roll alignment<br/>Thickness control"]

    BEAD["STAGE 3C — BEAD WINDING<br/>Bead assembly"]
    BEADR["Failure modes<br/>Wire tension control<br/>Winding consistency"]

    TBM["STAGE 4 — TIRE BUILDING<br/>Tire Building Machine, TBM<br/>Assemble all components into green tire<br/>Output: uncured green tire"]
    TBMR["Failure modes<br/>Sensor accuracy<br/>Pneumatic system failure<br/>Component misalignment"]

    CURE["STAGE 5 — CURING — MOST CRITICAL PROCESS<br/>Curing Press · Vulcanization<br/>170 C · 200 bar · 10 to 20 min<br/>Output: cured tire with tread pattern"]
    CURER["Failure modes<br/>Temperature deviation<br/>Pressure loss or drop<br/>Mold condition and wear<br/>Under-cure or over-cure defect"]
    CURES(["INSTRUMENTED — CP-001 · criticality 1<br/>mold temp · main pressure · vibration"])

    XRAY["STAGE 6A — X-RAY<br/>Internal structure inspection<br/>Detects voids, separations, inclusions"]
    BAL["STAGE 6B — BALANCING<br/>Weight distribution check<br/>Dynamic balance measurement"]
    UNI["STAGE 6C — UNIFORMITY<br/>Consistency verification<br/>Force variation and runout test"]

    QC{"QC PASS?"}
    REWORK["REWORK or SCRAP<br/>Root cause analysis"]
    FG["STAGE 7 — FINISHED GOODS<br/>Quality approved<br/>Export and ship to market"]

    RM --> MIX
    MIX --> EXT
    MIX --> CAL
    MIX --> BEAD
    EXT --> TBM
    CAL --> TBM
    BEAD --> TBM
    TBM --> CURE
    CURE --> XRAY
    CURE --> BAL
    CURE --> UNI
    XRAY --> QC
    BAL --> QC
    UNI --> QC
    QC -->|"PASS"| FG
    QC -->|"FAIL"| REWORK
    REWORK -.->|"reprocess"| MIX

    MIX -.- MIXR
    MIX -.- MIXS
    EXT -.- EXTR
    EXT -.- EXTS
    CAL -.- CALR
    BEAD -.- BEADR
    TBM -.- TBMR
    CURE -.- CURER
    CURE -.- CURES

    classDef stage fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A5F
    classDef crit fill:#FEF2F2,stroke:#DC2626,stroke-width:3px,color:#7F1D1D
    classDef warn fill:#FEF3C7,stroke:#D97706,stroke-width:1px,color:#78350F
    classDef sensor fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    classDef qc fill:#FFFFFF,stroke:#475569,stroke-width:2px,color:#1E293B
    classDef ok fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef neutral fill:#F1F5F9,stroke:#94A3B8,stroke-width:1px,color:#334155

    class RM neutral
    class MIX,EXT,CAL,BEAD,TBM,XRAY,BAL,UNI stage
    class CURE crit
    class MIXR,EXTR,CALR,BEADR,TBMR,CURER warn
    class MIXS,EXTS,CURES sensor
    class QC,REWORK qc
    class FG ok
```

---

## Legend

| Style | Meaning |
|---|---|
| Blue card | Standard production stage |
| Red card, heavy border | Critical process — unplanned downtime stalls every downstream stage |
| Amber card | Known failure modes for that stage |
| Orange rounded card | Stage carries an FMMS-instrumented machine |
| Green card | Quality-approved output |
| Solid arrow | Material flow |
| Dashed arrow | Rework loop / annotation |

## Notes

**Why curing is singled out.** Vulcanization is irreversible. A temperature or pressure deviation during the 10–20 minute cycle produces an under- or over-cured tire that no downstream step can correct — the defect is only discovered at Stage 6, after all material and machine time has been spent. This is why `CP-001` is criticality level 1 and why its alerts map to `URGENT` priority with a 1-hour SLA ([BR-05, BR-06](../02-System-Analysis.md)).

**Coverage gap, stated plainly.** Three of seven stages are instrumented in the initial deployment: mixing (BM-001), extrusion (EX-002), and curing (CP-001). Calendering, bead winding, tire building, and inspection are not. The architecture supports adding them by configuration alone ([NFR-MNT-020](../01-SRS.md)), but until then their failure modes are listed here as documented, not detected.

**Inspection is out of scope.** Stages 6A–6C are product-quality systems. FMMS monitors the machines that perform inspection, not the inspection results — that boundary is set in [SRS §1.2](../01-SRS.md).
