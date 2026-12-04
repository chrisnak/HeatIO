# HeatIO — Report, Validation & Edge Cases (v0.1)

The parts of the design that decide whether a professional trusts the output.

---

## 1. Printed report (A4 portrait)

Generated from the same `Results` object as the screen. No separate calculation
path — if the report and the screen ever disagree, that is a bug.

### Page 1 — Cover
- Project name, client, address
- Date, engineer / organisation
- Climate zone + location, heated floor area
- Software version and **TOTEE revision date** used for constants
- One-line scope statement: "Υπολογισμός θερμικών απωλειών και ενεργειακής
  κατανάλωσης — σταθερή μηνιαία μέθοδος"

### Page 2 — Summary
| Output | Value |
|---|---|
| Heat loss coefficient H | W/K and W/(m²·K) |
| Peak heating load Φ_H | kW and W/m² |
| Peak cooling load Φ_C | kW and W/m² |
| Annual heating | kWh and kWh/m² |
| Annual cooling | kWh and kWh/m² |
| Annual DHW | kWh |
| Cost / CO₂ | €/yr, kg/yr |
| H breakdown | bar chart by component |

### Page 3 — Zones
Per-zone table: area, volume, setpoints, H, Φ_H, Φ_C, annual kWh. This is the
page a installer uses to size emitters and splits.

### Page 4+ — Envelope schedule
One table per zone:

| Element | Boundary | Orientation | A (m²) | U | b | ψ·L | H (W/K) | % |
|---|---|---|---|---|---|---|---|---|

Openings appear as indented rows under their parent wall, so the schedule can be
checked against a drawing.

### Page 5 — Monthly energy
Stacked bar chart (heating / cooling / DHW) with outdoor temperature line, plus
the monthly table: θ_e, Q_heat, Q_cool, Q_dhw.

### Page 6 — DHW
Draw, standby, distribution, solar fraction, delivered electricity, cost.

### Page 7 — Assumptions and limitations
**Mandatory.** Printed even when everything is filled in:
- Data source and revision of climate constants
- U-values: measured / from layers / assumed from archetype (count each)
- Thermal bridges: catalog ψ / user ψ / percentage uplift
- Ventilation: infiltration rate assumed, mechanical flow assumed
- Ground floor: equivalent U, EN ISO 13370 not applied
- Latent cooling: included / excluded
- Dynamic effects, thermal bridging at openings, shading beyond `F_sh`: not modelled
- Method: EN ISO 13790 monthly, not hourly simulation

This page is the difference between a toy and a tool. It is also what protects
the user when a client disputes a number.

### Page 8 — Recommendations (optional, v2)
Auto-ranked from the H breakdown: "walls are 34 % of losses; +5 cm EPS on the
south wall saves X kWh/yr". Only shown when the engine can compute the delta
honestly.

---

## 2. Validation rules

Severity: **error** blocks that element's contribution; **warning** computes but
flags; **info** is contextual.

### 2.1 Field level

| Field | Range | Severity if violated |
|---|---|---|
| Area | 0.1 – 10 000 m² | error |
| U-value | 0.05 – 8 W/(m²·K) | error outside, warning > 6 |
| λ | 0.01 – 3.0 W/(m·K) | error |
| Layer thickness | 0.001 – 1.0 m | error |
| b factor | 0 – 1 | error |
| ACH | 0 – 10 h⁻¹ | error, warning > 3 |
| Heat recovery | 0 – 0.95 | error |
| g-value | 0 – 0.9 | error |
| Frame fraction | 0 – 0.5 | error |
| Shading factor | 0 – 1 | error |
| Temperatures | −30 – 60 °C | error |
| Occupants | 0 – 50 | warning > 20 |
| DHW draw | 0 – 300 L/person/day | warning outside 20–120 |

### 2.2 Element level

| Rule | Severity | Message |
|---|---|---|
| Σ opening area > wall gross area | error | "Τα ανοίγματα υπερβαίνουν την επιφάνεια του τοίχου" |
| Openings > 70 % of gross area | warning | "Ασυνήθιστα μεγάλο ποσοστό ανοιγμάτων" |
| Window with no orientation | warning | "Χωρίς προσανατολισμό δεν υπολογίζονται ηλιακά κέρδη" |
| Window on an interior boundary | warning | "Παράθυρο σε εσωτερικό όριο" |
| Layer stack thinner than 2 cm | warning | "Έλεγχος στρώσεων" |
| `b > 0` on a neighbour boundary | warning | "Γειτονικό διαμέρισμα με ίδιες συνθήκες: b = 0" |
| Element with zero bridges and no note | info | "Δεν δηλώθηκαν θερμογέφυρες" |

### 2.3 Zone level

| Rule | Severity |
|---|---|
| Conditioned zone with no elements | warning |
| Setpoint heating ≥ setpoint cooling | error |
| Volume deviates > 15 % from area × height | warning |
| Unheated zone with a heating setpoint | info |
| Zone area > building area | warning |

### 2.4 Project level

| Rule | Severity |
|---|---|
| No zones | error state (not a crash) |
| No climate zone selected | error |
| HDD = 0 while heating is requested | warning |
| H per m² outside 0.3 – 3.0 W/(m²·K) | warning |
| Peak heating outside 10 – 150 W/m² | warning |
| Peak cooling < 10 W/m² in a cooling-dominated climate | warning |
| Total floor area 0 | error |

Every warning carries `zoneId` / `elementId` / `field` so the UI can link
straight to the input.

---

## 3. Edge cases

| # | Case | Expected behaviour |
|---|---|---|
| 1 | Middle-floor apartment, no ground contact | Floor is `zone` boundary to a neighbour → b = 0, still listed |
| 2 | Unheated attic above | Roof boundary `unheated`, b = 0.9 default, editable |
| 3 | Balcony door | Category `window`, U from window composite; treated as glazing for solar gains |
| 4 | Party wall to identical flat | b = 0; element kept for completeness and area auditing |
| 5 | Sealed building, n_inf = 0 | Warning "no ventilation declared"; H_ve = 0 but peak load flags it |
| 6 | Cooling-only climate (HDD = 0) | Heating results zero, no division by zero, cooling still computed |
| 7 | Duplicate element for a retrofit scenario | Copy retains id lineage; results can diff |
| 8 | Zone with 0 m² area | Excluded, error badge, does not poison the total |
| 9 | Import of a file with an unknown element type | Element skipped with a warning listing it; rest of project loads |
| 10 | User enters U in W/(m²·°C) | Same unit; help text states the equivalence |
| 11 | Very large building (200 elements) | Table virtualised; calculation still < 20 ms |
| 12 | Solar gains exceed losses in winter | `Q_nd` floored at 0, never negative |
| 13 | `η_gn` formula with γ = 1 | Limit case handled (returns `a/(a+1)`), no NaN |
| 14 | Window U computed with missing perimeter | `l_g` estimated from √A_g, flagged in assumptions |

---

## 4. Design acceptance criteria

The design phase is done when:

- [x] Decisions D1–D9 recorded with rationale
- [x] Data model covers zones, elements, openings, bridges, ventilation, DHW
- [x] Every calculation has a standard reference and a worked test case
- [x] Screen inventory and flows defined
- [x] Report layout and assumptions page defined
- [x] Validation and edge cases enumerated
- [x] Open questions resolved (D10–D13)
- [ ] TOTEE data assets transcribed (P0)
- [ ] Engine test cases green (P1–P2)

---

## 5. Resolved decisions

| Question | Answer | Consequence |
|---|---|---|
| Report in v1? | **Yes, printable A4** (D10) | Print stylesheet is a P8 deliverable, not a later add-on |
| Compliance flags? | **Yes, against TOTEE limits** (D11) | `data/limits.json` becomes a P0 blocker, not optional |
| Energy prices | **Per carrier** (D12) | Three price fields + three CO₂ factors in settings and report |
| Archetypes | **Three eras** (D13) | `data/archetypes.json` with pre-1980, 1980–2000, post-2010 |

### Consequences worth stating plainly

- The compliance badge must show **which revision of TOTEE** it checked against.
  A pass today can be a fail after a revision; the report prints the revision.
- `data/limits.json` is now on the critical path. Until it is transcribed, the
  compliance panel shows "όρια μη διαθέσιμα" rather than a green tick.
- Three price fields means the DHW and cooling results each need their own
  carrier, not a shared "electricity" assumption.

