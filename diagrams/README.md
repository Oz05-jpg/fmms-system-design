# FMMS Diagrams & Design System

Version-controlled diagrams for the [FMMS documentation set](../README.md). All diagrams are Mermaid, rendered natively by GitHub — no image files, no external hosting, no publish step.

## Diagrams

| # | Diagram | Shows |
|---|---|---|
| 01 | **[Production Process](01-production-process.md)** | 7-stage tire manufacturing flow, per-stage failure modes, QC gate, and which stages FMMS instruments |
| 02 | **[IoT Data Flow Architecture](02-iot-data-flow.md)** | Four-layer path from PLC register to dashboard, with protocols, payload shape, and persistence split |
| 03 | **[System Overview](03-system-overview.md)** | The closed maintenance cycle: sensor data → alerts → work orders → insights |
| 04 | **[Maintenance Workflow](04-maintenance-workflow.md)** | Swimlane process across Operator, Supervisor, Technician, and Analytics — manual and automatic detection through to archived data, with status badges and decision rules |

---

## Design System

The tokens below were **extracted from the computed styles of the original Figma prototypes**, not re-invented — so the in-repo diagrams and the original design work share one palette.

### Typography

| Role | Family | Usage |
|---|---|---|
| Primary | **Inter** | All labels, headings, body text |
| Monospace | **JetBrains Mono** | JSON payloads, code, register values, identifiers |

Fallback stack: `Inter, ui-sans-serif, system-ui, -apple-system, sans-serif`

### Neutrals — slate

| Token | Hex | Role |
|---|---|---|
| `slate-900` | `#0F172A` | Darkest text, gradient origin |
| `slate-800` | `#1E293B` | Primary text |
| `slate-700` | `#334155` | Secondary text |
| `slate-600` | `#475569` | Connector strokes, tertiary text |
| `slate-500` | `#64748B` | Muted text, default flow lines |
| `slate-400` | `#94A3B8` | Faint labels, inactive strokes |
| `slate-200` | `#E2E8F0` | Card borders, dividers |
| `slate-100` | `#F1F5F9` | Page background |
| `slate-50` | `#F8FAFC` | Alternate surface |
| `white` | `#FFFFFF` | Card surface |

### Layer accents

Each architectural layer owns one hue. The mapping is fixed across every diagram, so a colour always means the same thing.

| Layer | Accent | Hex | Tint | Tint hex |
|---|---|---|---|---|
| **L1 · Shop Floor** | Blue | `#1D4ED8` / `#2563EB` | blue-50/100 | `#EFF6FF` / `#DBEAFE` |
| **L2 · Edge** | Cyan | `#0891B2` / `#0284C7` | cyan-50 | `#ECFEFF` |
| **L3 · Application** | Violet | `#6D28D9` / `#7C3AED` | violet-50 | `#F5F3FF` |
| **L4 · Presentation** | Orange | `#EA580C` / `#F97316` | orange-50 | `#FFF7ED` |

### Status colours

| Status | Accent | Hex | Tint | Tint hex |
|---|---|---|---|---|
| Normal / pass | Green | `#16A34A` | green-100 | `#DCFCE7` |
| Warning / risk | Amber | `#D97706` | amber-100 | `#FEF3C7` |
| Critical / fail | Red | `#DC2626` | red-50 | `#FEF2F2` |
| Accent / emphasis | Orange | `#F97316` | orange-50 | `#FFF7ED` |

Deep navy `#1E3A5F` and the gradient `linear-gradient(135deg, #0F172A, #1E3A5F)` are reserved for hero/centre elements.

### Design principles

Carried over from the original brief — *modern flat, minimalist, professional corporate*:

- **Flat.** No drop shadows, bevels, or gradients except the reserved hero gradient.
- **Blue and grey carry structure; orange carries attention.** Orange is never decorative — if something is orange, it is the thing to look at.
- **Colour is never the only signal.** Every critical or warning element is also labelled in text, per [NFR-USA-020](../01-SRS.md).
- **One hue per layer, always.** A reader who learns the mapping once can read every diagram in the set.

### Mermaid theme block

Paste as the first line of any Mermaid block to inherit the system:

```
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, ui-sans-serif, system-ui, sans-serif','fontSize':'14px','primaryColor':'#FFFFFF','primaryTextColor':'#1E293B','primaryBorderColor':'#E2E8F0','lineColor':'#64748B','tertiaryColor':'#F8FAFC'}}}%%
```

### Standard class definitions

```
classDef l1     fill:#EFF6FF,stroke:#1D4ED8,stroke-width:2px,color:#1E3A5F
classDef l2     fill:#ECFEFF,stroke:#0891B2,stroke-width:2px,color:#164E63
classDef l3     fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#4C1D95
classDef l4     fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
classDef ok     fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
classDef warn   fill:#FEF3C7,stroke:#D97706,stroke-width:1px,color:#78350F
classDef crit   fill:#FEF2F2,stroke:#DC2626,stroke-width:3px,color:#7F1D1D
classDef neutral fill:#F1F5F9,stroke:#94A3B8,stroke-width:1px,color:#334155
classDef store  fill:#FFFFFF,stroke:#475569,stroke-width:2px,color:#1E293B
```
