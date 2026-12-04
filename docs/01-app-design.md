# HeatIO — Building Energy Loss Calculator
## Application Design (v0.2)

**Status:** design draft — zones and cooling now in v1 scope
**Last updated:** 2026-12-04

---

## 1. Decisions log

| # | Decision | Choice | Rationale |
|---|---|---|---|
| D1 | Calculation basis | EN ISO 6946 / 10077 / 13789 / 13790 + Greek TOTEE 20701-1 data | Physics is standardised; TOTEE supplies climate, HDD, cold-water, solar and U-limit tables |
| D2 | U-value entry | Manual U **or** layer build-up | Survey users have U; design users don't |
| D3 | Ventilation & thermal bridges | Both, with defaults pre-filled | Omitting them undercounts losses by 15–30 % |
| D4 | DHW | Draw + standby + system efficiency + solar fraction | Needed for a believable kWh/yr and payback |
| D5 | Platform | Next.js + TypeScript + Tailwind, local-first, no backend | Offline, portable JSON projects, no accounts |
| D6 | Granularity | **Zones / rooms from v1** | Per-room heat loss is needed to size emitters; different setpoints are real |
| D7 | Cooling | **Heating + cooling from v1** | Greek climate makes cooling a first-class load, not an afterthought |
| D8 | Language | Greek + English, i18n from day one | Greek market; standards vocabulary stays English |
| D9 | Zone coupling | Independent zones, inter-zone `b` by explicit adjacent temperature | Full multi-zone linear solve is v2; explicit is transparent and auditable |
| D10 | Report | **Printable A4 in v1**, generated from the same `Results` object | The report is the client-facing product; screen-only output doesn't get used |
| D11 | Compliance | **Flag against TOTEE limits** (specific heat loss, U-values) | The user works in a regulated market; a number without a pass/fail is half the job |
| D12 | Energy cost | **Per carrier** (heating, cooling, DHW) | Heat pump electricity and gas are not the same price; blending hides the comparison |
| D13 | Archetypes | **Three eras**: pre-1980, 1980–2000, post-2010 KENAK | Covers most Greek housing stock without a fourth, confusing option |

### Resolved in review
- Report format → printable A4 (D10)
- Compliance check → included (D11)
- Energy prices → per carrier (D12)
- Archetype set → three eras (D13)

---

## 2. Scope

### In scope (v1)
- Project + building metadata, climate zone selection
- **Zones**: named rooms or groups, each with its own setpoints, ventilation and envelope
- Envelope per zone: wall, **wall group with openings**, roof, floor on ground, ceiling to unheated, partition, window, door
- U-value: direct entry, layered build-up, or window composite (glass + frame + ψ_g)
- Thermal bridges per element (ψ·L) or global uplift
- Infiltration + mechanical ventilation with heat recovery, per zone
- **H [W/K]** per zone and for the building, with component breakdown
- **Peak heating load** Φ_H [kW] per zone (EN 12831) — sizes radiators
- **Peak cooling load** Φ_C [kW] per zone (sensible; latent optional)
- **Monthly/annual heating and cooling energy** (EN ISO 13790)
- DHW: draw, standby, system efficiency, solar fraction
- Cost and CO₂ per year, per carrier
- **Compliance flags** against TOTEE limits (specific heat loss, U-values)
- **Printable A4 report** with mandatory assumptions page
- JSON save/load

### Out of scope (v1)
- Hourly / dynamic simulation
- Full multi-zone thermal coupling solve
- PV sizing, battery dispatch, heat-pump control strategy
- EPC document generation
- Duct and pipe distribution losses beyond a single factor

---

## 3. Information architecture

```
/                          Project list + "New project"
/p/[id]                    Project shell
  /building                Climate, location, prices, zone list
  /zones/[zoneId]          Zone detail: setpoints, geometry, envelope table
  /zones/[zoneId]/element/[eid]   Element editor (drawer)
  /ventilation             Building-level defaults, per-zone overrides
  /dhw                     Water heating
  /results                 Per-zone + building results
  /report                  Printable report, JSON export
/settings                  Material library, ψ catalog, archetypes, language
```

### Navigation model

```
Building ──► Zones ──► Zone ──► Envelope ──► Element
   │           │         │          │
   │           │         └─ setpoints, ventilation, internal gains
   │           └─ add / duplicate / reorder / delete
   └─ climate + zone table drives every calculation
```

A persistent **completeness meter** in the shell shows what is still missing
(e.g. "Zone «Καθιστικό» has no floor element", "no ventilation entered").
It never blocks results; it explains why a number looks low.

---

## 4. Data model (TypeScript sketch)

```ts
interface Project {
  schemaVersion: 2;
  id: string;
  name: string;
  client?: string;
  createdAt: string;
  updatedAt: string;
  building: Building;
  zones: Zone[];
  dhw: Dhw;
  settings: ProjectSettings;
}

interface Building {
  name: string;
  address?: string;
  climateZone: 'A' | 'B' | 'C' | 'D' | 'custom';
  location?: string;
  // resolved from data/climate-zones.json, overridable
  thetaEDesignHeat: number;   // °C
  thetaEDesignCool: number;   // °C
  hdd: number;                // K·day
  cdd?: number;               // K·day, optional
  thetaEMonthly: number[];    // 12 values
  thetaColdMonthly: number[]; // 12 values
}

interface Zone {
  id: string;
  name: string;
  kind: 'living' | 'bedroom' | 'kitchen' | 'bath' | 'circulation' | 'unheated' | 'other';
  conditioned: boolean;          // false => unheated buffer space
  floorArea: number;             // m²
  ceilingHeight: number;         // m
  volume: number;                // m³, derived = area × height, editable
  thetaHeat: number;             // °C, default 20
  thetaCool: number;             // °C, default 26
  internalGainsWm2: number;      // W/m², default 4
  infiltrationAch: number;       // h⁻¹, natural leakage
  mechanicalVent?: {
    flowM3h: number;
    heatRecovery: number;        // 0..0.9
  };
  elements: Element[];
}

interface Element {
  id: string;
  name: string;
  category: 'wall' | 'roof' | 'floor' | 'ceiling' | 'window' | 'door' | 'partition';
  boundary:
    | { type: 'exterior'; orientation: Orientation }
    | { type: 'ground' }
    | { type: 'unheated'; thetaAdj?: number }
    | { type: 'zone'; zoneId: string; thetaAdj?: number }
    | { type: 'neighbour' };
  geometry:
    | { mode: 'area'; area: number }
    | { mode: 'dims'; width: number; height: number; count: number }
    | { mode: 'wallGroup'; width: number; height: number; count: number; openings: Opening[] };
  uSource: UManual | ULayers | UWindow;
  thermalBridges: ThermalBridge[];
  note?: string;
}

interface UManual { mode: 'manual'; u: number; }
interface ULayers {
  mode: 'layers';
  layers: Layer[];
  deltaU?: number;
  surface: 'horizontal' | 'up' | 'down';
}
interface UWindow {
  mode: 'window';
  uGlass: number; uFrame: number;
  frameFraction: number;      // 0..0.5
  psiGlass: number;           // W/(m·K), edge spacer
  perimeterPerWindow?: number;// m, for the ψ_g·l correction
}

interface Opening {
  id: string; name: string;
  kind: 'window' | 'door';
  width: number; height: number; count: number;
  uSource: UManual | UWindow;
  gValue?: number;            // solar factor of the glazing
  shadingFactor?: number;     // 0..1, combined shading + frame
  orientation?: Orientation;  // inherits the wall's
}

interface ThermalBridge { id: string; type: string; psi: number; length: number; note?: string; }

interface Dhw {
  occupants: number;
  litresPerPersonDay: number;
  thetaDhw: number;                 // °C, default 50
  tankVolume: number;               // L
  standbyKwhDay: number;            // thermal, from EU label
  heater: 'heatpump' | 'gas' | 'electric' | 'oil';
  seasonalCop: number;
  distributionLossFactor: number;   // default 1.10
  solarFraction: number[];          // 12 monthly values, 0..1
}

interface ProjectSettings {
  language: 'el' | 'en';
  currency: string;
  prices: { heating: number; cooling: number; dhw: number };  // €/kWh
  co2: { heating: number; cooling: number; dhw: number };     // kg/kWh
}
```

**Persistence:** `localStorage`, key `heatio:project:<id>` plus an index key.
Write-through, debounced 500 ms. Export is one `.heatio.json` file with
`schemaVersion`, validated by Zod on import with a migration hook.

---

## 5. Calculation engine

Pure TypeScript in `lib/calc/`, no React imports. Full formulas in
[`02-calculation-spec.md`](./02-calculation-spec.md).

| Module | Output | Standard |
|---|---|---|
| `uValue.ts` | U from layers | EN ISO 6946 |
| `windowU.ts` | U_w from glass/frame/ψ_g | EN ISO 10077-1 |
| `boundary.ts` | `b` factors, incl. inter-zone | EN ISO 13789 |
| `transmission.ts` | H_tr per zone | EN ISO 13789 |
| `ventilation.ts` | H_ve per zone | EN ISO 13789 / 12831 |
| `peakHeat.ts` | Φ_H per zone | EN 12831 |
| `peakCool.ts` | Φ_C per zone, sensible (+latent if data) | EN 15255 simplified |
| `annualHeat.ts` | Q_H monthly | EN ISO 13790 |
| `annualCool.ts` | Q_C monthly | EN ISO 13790 |
| `dhw.ts` | Q_dhw yearly | TOTEE 20701-1 / EN 15316-3 |

`calculate(project): Results` is pure and memoised on a project hash. It returns
per-zone and building aggregates, so the results screen can drill down without
recomputation.

**Zone aggregation:** building H = Σ zone H. Because zones are independent
(D9), there is no iteration; each zone is evaluated at its own setpoints against
the same climate. Inter-zone partitions get a `b` from the two setpoints, so a
20 °C living room next to a 16 °C bedroom shows the real (small) transfer.

---

## 6. Results screen

1. **KPI row** — H [W/K], Φ_H [kW], Φ_C [kW], Q_heat, Q_cool, Q_dhw, cost/yr, CO₂/yr
2. **Zone selector** — building total or one zone; every chart follows it
3. **H breakdown** — bars by component (walls, roof, floor, glazing, doors, bridges, ventilation) with % share
4. **Monthly chart** — stacked heating / cooling / DHW against outdoor temperature
5. **Per-zone table** — area, H, W/m²K, Φ_H, Φ_C, Q_heat — the radiator-sizing view
6. **Benchmarks** — kWh/m²·yr and W/m²K against zone limits (informational until TOTEE limits are transcribed)
7. **Sensitivity strip** — +5 cm insulation, HR 80 %, setpoint ±1 K, shading 0.7 → recomputed from the same engine

---

## 7. UX principles

1. **Progressive disclosure.** Three input depths: *Quick* (area + U per
   category), *Standard* (wall groups + openings), *Detailed* (layers +
   bridges). The same data model underneath; depth only changes how much is
   asked at once.
2. **Archetypes as a starting point.** `data/archetypes.json` holds typical
   Greek constructions (pre-1980 uninsulated, 1980–2000, post-2010 KENAK) with
   U-values and ACH. "Start from archetype" fills a zone in one click, then the
   user corrects what they measured. Most users will not know every U-value.
3. **Live numbers.** H updates as you type; every element row shows its own
   contribution so the user sees what matters.
4. **Never a dead end.** Missing data produces a warning with a link to the
   field, never a blocked calculation.
5. **Auditability.** Every derived number can be expanded to show its formula
   and inputs. A professional will be asked "why 0.52?" and must be able to
   answer.

---

## 8. Tech stack

| Concern | Choice |
|---|---|
| Framework | Next.js (App Router), static export capable |
| Language | TypeScript strict |
| Styling | Tailwind CSS + shadcn/ui |
| State | Zustand + `persist` (localStorage) |
| Validation | Zod, shared with import/export |
| Charts | Recharts |
| Forms | react-hook-form + zod resolver |
| Tests | Vitest (engine), Playwright (one smoke flow) |
| i18n | Typed dictionary (`el`, `en`) |
| Report | Print stylesheet first; `@react-pdf/renderer` only if print proves insufficient |

No server, no auth, no database.

---

## 9. Data assets (Phase 0)

| Asset | Used for | File |
|---|---|---|
| Zones A–D, prefecture → zone | zone picker | `data/climate-zones.json` |
| θ_e,design (winter + summer), HDD | peak loads | same |
| Monthly mean outdoor temperature | monthly method | same |
| Monthly cold-water temperature | DHW | same |
| Monthly irradiation by orientation/tilt | solar gains | `data/solar.json` |
| Peak design-day irradiance by orientation | peak cooling | `data/solar-peak.json` |
| Design humidity ratio (optional) | latent cooling | `data/humidity.json` |
| Material λ, density, cp | U-value builder, thermal mass | `data/materials.json` |
| ψ catalog | bridges | `data/thermal-bridges.json` |
| Max U-values, specific heat loss limits | compliance flags | `data/limits.json` |
| Construction archetypes | quick start | `data/archetypes.json` |

Transcription rules and status in [`data/README.md`](../data/README.md).

---

## 10. Build phases

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **P0** | TOTEE data assets + Zod schemas | JSON validates, 10 % spot-checked |
| **P1** | Calc engine: U, H, ventilation, zones | Test cases U1–U3, H1–H2, V1, Z1 pass |
| **P2** | Heating peak + annual, cooling peak + annual | Cases P1, Q1, C1–C2 pass |
| **P3** | Project shell, building tab, zones CRUD | Zones persist, completeness meter works |
| **P4** | Envelope table + element editor + wall groups | Full envelope entered, live H per zone |
| **P5** | U-value builder (layers + window composite) | U2/U3 match manual entry |
| **P6** | Results screen + sensitivity strip | Per-zone drill-down correct |
| **P7** | DHW | Case D1 passes |
| **P8** | Report, export, i18n | Printable A4, Greek/English |

P1–P2 are the gate: no UI work before the engine matches hand calculations.

---

## 11. Risks

- **Regulatory drift** — TOTEE is revised. All constants in JSON with `revisionDate`.
- **False precision** — monthly method is an estimate. Round outputs, label them, show the dominant uncertainty.
- **Cooling is harder than heating** — solar gains and latent loads dominate. v1 is explicit about excluding latent unless humidity data exists.
- **Zone proliferation** — users may create 15 zones and abandon data entry. Archetypes + duplicate-zone + "apply to all" mitigate.
- **Ground floors** — EN ISO 13370 deferred to a user-editable equivalent U, stated in the UI.
