# HeatIO — Screens & Flows (v0.1)

Companion to `01-app-design.md`. Wireframes are structural, not visual: they
define what is on each screen, what is editable, and what the user sees when
data is missing.

---

## 1. App shell

```
┌──────────────────────────────────────────────────────────────────────────┐
│ HeatIO   Αθήνα 2024 · Ζώνη Β        [Κατοικία Παπαδόπουλου]   EL ▾  💾  │
├──────────────────────────────────────────────────────────────────────────┤
│  Κτίριο   Ζώνες   Αερισμός   ΖΝΧ   Αποτελέσματα   Αναφορά               │
├──────────────────────────────────────────────────────────────────────────┤
│  ⚠ 2 ζώνες χωρίς στοιχεία περιβλήματος          Πληρότητα ████████░░ 78% │
└──────────────────────────────────────────────────────────────────────────┘
```

- Tabs, not a wizard. Users jump between zones and results constantly.
- The **completeness meter** is always visible and links to the offending zone.
- Save state is implicit (localStorage) with an explicit "Export" action.

---

## 2. Project list `/`

```
┌──────────────────────────────────────────────────────────┐
│  HeatIO                                    [+ Νέο έργο]  │
├──────────────────────────────────────────────────────────┤
│  Κατοικία Παπαδόπουλου      Ζώνη Β   112 m²   2 340 kWh  │
│  Αθήνα · ενημερώθηκε χθες                      [Άνοιγμα] │
├──────────────────────────────────────────────────────────┤
│  Γραφείο Κέντρου            Ζώνη Β    85 m²     890 kWh  │
│  Αθήνα · ενημερώθηκε 3 ημέρες                   [Άνοιγμα] │
└──────────────────────────────────────────────────────────┘
```

Empty state: one sentence, one button, plus "Άνοιγμα από αρχείο" for import.

---

## 3. Building tab `/building`

| Field | Type | Default | Notes |
|---|---|---|---|
| Project name | text | — | required |
| Client | text | — | optional, printed on report |
| Location | text + search | — | selecting a municipality sets the climate zone |
| Climate zone | select A–D | from location | manual override allowed |
| θ_e,design (winter) | number °C | from zone | editable, shows "TOTEE" badge when untouched |
| θ_e,design (summer) | number °C | from zone | editable |
| HDD | number K·day | from zone | editable |
| Language | select | el | affects UI and report |
| Prices | €/kWh | from `data/prices.json` | per carrier: heating, cooling, DHW |
| CO₂ factors | kg/kWh | from data | per carrier |

Overridden values get an "edited" badge and a "reset to TOTEE" link. This
matters: a professional must know when a number is theirs, not the standard's.

---

## 4. Zones tab `/zones`

```
┌────────────────────────────────────────────────────────────────────────┐
│  Ζώνες                                            [+ Προσθήκη ζώνης]   │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐        │
│  │ Καθιστικό        │ │ Κρεβατοκάμαρα    │ │ Μπάνιο           │        │
│  │ 28 m² · 20 °C    │ │ 16 m² · 18 °C    │ │ 6 m² · 22 °C     │        │
│  │ H  38.2 W/K      │ │ H  21.4 W/K      │ │ H  9.8 W/K       │        │
│  │ ΦΗ 0.84 kW       │ │ ΦΗ 0.47 kW       │ │ ΦΗ 0.22 kW       │        │
│  │ 7 στοιχεία       │ │ 5 στοιχεία       │ │ 4 στοιχεία       │        │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘        │
│  ┌──────────────────┐                                                  │
│  │ Αποθήκη (μθ)     │   ← unheated, excluded from totals              │
│  │ 9 m² · 12 °C     │                                                  │
│  └──────────────────┘                                                  │
└────────────────────────────────────────────────────────────────────────┘
```

Zone card actions: open, duplicate, apply setpoints to all, delete.
Unheated zones are visually distinct and carry a badge; they act as buffer
spaces, not conditioned volume.

**Add zone** is a 4-field dialog: name, kind (drives default setpoint), floor
area, ceiling height. Everything else inherits from the building.

---

## 5. Zone detail `/zones/[zoneId]`

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ‹ Ζώνες   Καθιστικό                                                     │
│  Εμβαδόν 28 m²   Όγκος 78 m³   Θέρμανση 20 °C   Ψύξη 26 °C   [Επεξεργασία]│
├──────────────────────────────────────────────────────────────────────────┤
│  Στοιχεία περιβλήματος                          [+ Στοιχείο]  [Αρχέτυπο] │
│  ┌────────────────┬────────┬──────┬─────┬───────┬─────────┬────────────┐ │
│  │ Στοιχείο       │ Τύπος  │  A   │  U  │   b   │  H W/K  │            │ │
│  ├────────────────┼────────┼──────┼─────┼───────┼─────────┼────────────┤ │
│  │ Νότιος τοίχος  │ τοίχος │ 22.0 │0.52 │ 1.00  │  11.4   │  ⋮         │ │
│  │  └ 2 παράθυρα  │ παρ.   │  3.6 │1.82 │ 1.00  │   6.6   │            │ │
│  │ Βόρειος τοίχος │ τοίχος │ 18.0 │0.52 │ 1.00  │   9.4   │  ⋮         │ │
│  │ Οροφή          │ οροφή  │ 28.0 │0.38 │ 1.00  │  10.6   │  ⋮         │ │
│  │ Δάπεδο         │ δάπεδο │ 28.0 │0.45 │ 1.00  │  12.6   │  ⋮         │ │
│  ├────────────────┼────────┼──────┼─────┼───────┼─────────┼────────────┤ │
│  │ Θερμογέφυρες   │        │      │     │       │   2.1   │  ⋮         │ │
│  │ Αερισμός       │        │      │     │       │   9.9   │  ⋮         │ │
│  ├────────────────┴────────┴──────┴─────┴───────┴─────────┼────────────┤ │
│  │ Σύνολο ζώνης                                            │ 62.6 W/K   │ │
│  └─────────────────────────────────────────────────────────┴────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
```

- The H column is live and right-aligned; the total row is pinned.
- Opening rows are indented under their wall, greyed, and read-only in place
  (edited through the wall's editor).
- "Αρχέτυπο" (archetype) opens a picker that appends a full element set for the
  zone — the fastest path from zero to a plausible envelope.

---

## 6. Element editor (drawer)

Opens over the zone, never a separate page, so the table stays in view.

```
┌────────────────────────────────────────────────────────────┐
│  Νέο στοιχείο                                        [×]   │
├────────────────────────────────────────────────────────────┤
│  Τύπος      [ Τοίχος ▾ ]                                   │
│  Όνομα      [ Νότιος τοίχος            ]                   │
│  Όριο       [ Εξωτερικό ▾ ]   Προσανατολισμός [ Ν ▾ ]      │
│                                                            │
│  Γεωμετρία  ( ) Εμβαδόν  (•) Διαστάσεις  ( ) Τοίχος+ανοίγμ.│
│             Πλάτος [ 6.00 ] Ύψος [ 2.80 ] Πλήθος [ 1 ]     │
│             → 16.80 m²                                     │
│                                                            │
│  U-value    ( ) Χειροκίνητο  (•) Στρώσεις  ( ) Παράθυρο     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Υλικό            d (cm)   λ        R                  │  │
│  │ Σοβάς            2.0      0.87     0.023             │  │
│  │ Τούβλο           20.0     0.60     0.333             │  │
│  │ EPS              5.0      0.035    1.429             │  │
│  │ Σοβάς            2.0      0.87     0.023             │  │
│  │ + Προσθήκη στρώσης                                   │  │
│  └──────────────────────────────────────────────────────┘  │
│  R_total 1.978   →   U 0.506 W/m²K        [αναλυτικά]      │
│                                                            │
│  Θερμογέφυρες   [ + ]   (καμία)                            │
│                                                            │
│  Συνεισφορά:  H = 8.50 W/K                                 │
│                              [ Άκυρο ]   [ Αποθήκευση ]    │
└────────────────────────────────────────────────────────────┘
```

Design rules:
- **Live U** while typing thickness; the number is the feedback loop.
- Material picker filters by category and inserts λ automatically; λ stays
  editable for proprietary products.
- Layer order is top (inside) to bottom (outside), with drag handles and an
  inside/outside label on the first and last row.
- The "Συνεισφορά" line shows the element's H before saving, so the user learns
  which elements matter.

### 6.1 Wall group sub-editor

```
  Τοίχος+ανοίγματα
  Πλάτος [ 6.00 ]  Ύψος [ 2.80 ]  Πλήθος [ 2 ]   → μικτό 33.60 m²
  ┌──────────────────────────────────────────────────────────┐
  │ Παράθυρο  1.20 × 1.40  ×2   U 1.82   g 0.60   F 0.70     │
  │ Μπαλκονόπορτα 0.90 × 2.20 ×1  U 2.10  g 0.60  F 0.70     │
  │ + Άνοιγμα                                                │
  ├──────────────────────────────────────────────────────────┤
  │ Καθαρή επιφάνεια τοίχου: 33.60 − 5.34 = 28.26 m²         │
  └──────────────────────────────────────────────────────────┘
```

The derived net area is shown explicitly — this is where users make mistakes.

---

## 7. Ventilation `/ventilation`

Building-level defaults with per-zone override:

| Field | Unit | Default | Notes |
|---|---|---|---|
| Infiltration n | h⁻¹ | 0.5 | presets: tight 0.25, normal 0.5, leaky 1.0 |
| Mechanical flow | m³/h | 0 | 0 = natural only |
| Heat recovery | % | 0 | 0–90 |
| Apply to | — | all zones | or per zone |

A small table lists each zone with its computed `H_ve` so the user sees the
effect without visiting each zone.

---

## 8. DHW `/dhw`

| Field | Unit | Default | Notes |
|---|---|---|---|
| Occupants | persons | 4 | |
| Specific draw | L/person/day | 50 | presets 30 / 50 / 80 |
| DHW temperature | °C | 50 | |
| Tank volume | L | 0 | 0 = instantaneous |
| Standby loss | kWh/day | 0 | from EU label; helper text explains |
| Heater | select | heat pump | heat pump / gas / electric / oil |
| Seasonal COP | – | 3.5 | label changes to "efficiency" for boilers |
| Distribution factor | – | 1.10 | |
| Solar fraction | 12 × % | 0 | monthly, with a "flat" quick entry |

Live readout: kWh(th)/day, kWh(e)/day, kWh/yr, cost/yr, split draw vs standby.

---

## 9. Results `/results`

```
┌──────────────────────────────────────────────────────────────────────────┐
│  [ Κτίριο ] [ Καθιστικό ] [ Κρεβατοκάμαρα ] [ Μπάνιο ]                   │
├──────────────────────────────────────────────────────────────────────────┤
│  H 62.6 W/K   ΦΗ 1.38 kW   ΦΨ 2.62 kW   Θέρμ. 2 340 kWh   Ψύξη 810 kWh   │
│  ΖΝΧ 1 059 kWh   Κόστος 612 €/έτος   CO₂ 2.1 t/έτος                      │
├──────────────────────────────────────────────────────────────────────────┤
│  Απώλειες H                                      Μηνιαία ενέργεια       │
│  Τοίχοι      ████████████ 34%                    ▁▂▄▆█▆▃▁  Θέρμανση     │
│  Ανοίγματα   ████████ 22%                        ▁▁▁▁▂███  Ψύξη         │
│  Οροφή       ██████ 17%                          ████████  ΖΝΧ          │
│  Δάπεδο      █████ 14%                                                  │
│  Αερισμός    ████ 9%                                                    │
│  Γέφυρες     █ 4%                                                       │
├──────────────────────────────────────────────────────────────────────────┤
│  Ανά ζώνη:  Ζώνη | m² | H | W/m²K | ΦΗ | ΦΨ | kWh/έτος                   │
└──────────────────────────────────────────────────────────────────────────┘
```

- Zone chips switch every panel; "Κτίριο" aggregates.
- The per-zone table is the radiator/AC sizing deliverable.
- Benchmarks and the sensitivity strip sit below the fold.

---

## 10. Key flows

### 10.1 First run (5 minutes to a number)

1. New project → name + location (climate auto-fills).
2. "Add zone" → name, area, height. Repeat for rooms.
3. Per zone: "Αρχέτυπο" → pick construction era → elements pre-filled.
4. Correct the areas and U-values you actually measured.
5. Results appear continuously; completeness meter nudges what is missing.

### 10.2 Detailed survey

Same, but elements are entered one by one with layers and measured openings,
and thermal bridges are added per element.

### 10.3 Retrofit comparison (v2 hook)

Duplicate project → change insulation layers → results screen gains a "compare"
mode showing ΔH, ΔkWh, Δcost and payback. The data model already supports it
because everything is derived from element properties.

---

## 11. States

| State | Behaviour |
|---|---|
| Empty project | Results show zeros with "προσθέστε ζώνη" call to action, not an error |
| Zone without elements | H = 0, warning badge on the zone card |
| Invalid element | Row highlighted, excluded from totals, warning lists the field |
| Import of newer schema | Refuse with a clear message; offer the file's version |
| Import of older schema | Migrate silently, log the migration in the report |
| Long zone list | Cards collapse to a compact table above 8 zones |

---

## 12. Accessibility and language

- All labels from the typed dictionary; no hard-coded Greek or English strings.
- Numbers formatted with `Intl.NumberFormat` (Greek uses comma decimals).
- Units always shown next to the input, never only in a placeholder.
- Keyboard: full tab order through the element drawer; Enter saves, Esc cancels.
