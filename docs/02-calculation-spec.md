# HeatIO — Calculation Specification (v0.2)

Reference for the `lib/calc/` engine. All units metric. Every formula carries its
standard reference; every constant that comes from TOTEE lives in JSON, not code.

Changes from v0.1: zone-aware boundaries, cooling (peak + monthly), window U,
per-zone outputs.

---

## 1. Nomenclature

| Symbol | Meaning | Unit |
|---|---|---|
| U | thermal transmittance | W/(m²·K) |
| R | thermal resistance | m²·K/W |
| A | area | m² |
| b | temperature correction factor | – |
| ψ | linear thermal transmittance | W/(m·K) |
| L | junction length | m |
| H | heat transfer coefficient | W/K |
| Φ | heat flow / load | W |
| θ | temperature | °C |
| n | air change rate | h⁻¹ |
| V | volume | m³ |
| V̇ | volumetric air flow | m³/h |
| Q | energy | kWh |
| HDD | heating degree days | K·day |
| CDD | cooling degree days | K·day |
| g | solar energy transmittance | – |
| F_sh | shading factor | – |

---

## 2. U-value from layers — EN ISO 6946

```
R_total = R_si + Σ (d_i / λ_i) + Σ R_fixed + R_se
U       = 1 / R_total + ΔU
```

Surface resistances (EN ISO 6946 Table 1):

| Heat flow direction | R_si | R_se |
|---|---|---|
| Horizontal | 0.13 | 0.04 |
| Upward | 0.10 | 0.04 |
| Downward | 0.17 | 0.04 |

- `R_fixed` covers air layers and products with a stated R-value.
- `ΔU` is a manual correction (fasteners, air gaps, inverted roofs) per Annex C.
- Guard rails: reject `λ ≤ 0`, `d ≤ 0`, `Σd/λ > 50` (typo), `U > 8`.

**Test U1** — 0.20 m brick (λ 0.60) + 0.05 m EPS (λ 0.035), horizontal:

```
R = 0.13 + 0.3333 + 1.4286 + 0.04 = 1.9319
U = 0.5176 W/(m²·K)
```

---

## 3. Window U-value — EN ISO 10077-1

```
U_w = (A_g·U_g + A_f·U_f) / A_w + (ψ_g · l_g) / A_w
```

- `A_w` = whole window area, `A_g` = glazing area, `A_f` = frame area.
- `f_frame = A_f/A_w` is the input; `A_g/A_w = 1 − f_frame`.
- `l_g` = glazing perimeter; if the user does not supply it, estimate
  `l_g ≈ 4·√A_g` for a square pane (flagged as an estimate).

**Test U2** — 1.23 × 1.48 m window (A_w = 1.82 m²), f_frame = 0.25,
U_g = 1.40, U_f = 2.20, ψ_g = 0.08, l_g = 5.0 m:

```
A_g = 1.365, A_f = 0.455
U_w = (1.365×1.40 + 0.455×2.20)/1.82 + (0.08×5.0)/1.82
    = (1.911 + 1.001)/1.82 + 0.2198
    = 1.6006 + 0.2198 = 1.820 W/(m²·K)
```

---

## 4. Transmission heat loss — EN ISO 13789

```
H_tr = Σ_i (U_i · A_i · b_i) + Σ_k (ψ_k · L_k · b_k)
```

### 4.1 Boundary factors

| Boundary | `b` (heating) | `b` (cooling) |
|---|---|---|
| Exterior | 1.00 | 1.00 |
| Ground | `U_equiv/U` per §7, default 1.00 | 1.00 |
| Unheated space, user θ_adj | `(θ_i − θ_adj)/(θ_i − θ_e)` | `(θ_adj − θ_i)/(θ_e − θ_i)` |
| Adjacent zone, θ_adj | same formula | same formula |
| Neighbour dwelling, same setpoint | 0.00 | 0.00 |

The unheated-space temperature defaults to `θ_adj = θ_e + 0.5·(θ_i − θ_e)`
(i.e. `b = 0.5`) and is editable — attic and stairwell differ a lot in practice.

### 4.2 Zones

Each zone is solved independently at its own setpoints (decision D9):

```
H_zone = Σ elements of that zone
H_building = Σ H_zone
```

Transmission through a partition between zone A (θ_A) and zone B (θ_B):

```
b_heat = (θ_A − θ_B) / (θ_A − θ_e,design)
b_cool = (θ_B − θ_A) / (θ_e,design,cool − θ_A)
```

Note `b` differs between heating and cooling for the same partition — the engine
computes both. Identical setpoints give `b = 0`, which is the common case and
keeps the numbers intuitive.

**Test H1** — one zone, 100 m² floor:

| Element | A | U | b | U·A·b |
|---|---|---|---|---|
| Exterior wall | 100.0 | 0.50 | 1.00 | 50.00 |
| Windows | 20.0 | 2.80 | 1.00 | 56.00 |
| Roof | 100.0 | 0.40 | 1.00 | 40.00 |
| Floor on ground | 100.0 | 0.50 | 1.00 | 50.00 |
| Doors | 2.2 | 2.50 | 1.00 | 5.50 |
| Bridges | 60 m @ ψ 0.05 | | 1.00 | 3.00 |

```
H_tr = 204.5 W/K
```

**Test H2 (zones)** — living 20 °C, bedroom 16 °C, θ_e = 0 °C, a 12 m² partition
with U = 2.0 between them:

```
b_heat = (20 − 16)/(20 − 0) = 0.20
H_partition = 2.0 × 12 × 0.20 = 4.8 W/K
```

---

## 5. Ventilation and infiltration — EN ISO 13789 / EN 12831

Infiltration and mechanical ventilation are separate terms:

```
H_ve = 0.34 · [ n_inf · V + V̇_mech · (1 − η_HR) ]      [W/K]
```

- 0.34 = ρ·c_p/3600, Wh/(m³·K) at ~20 °C.
- `n_inf` = natural air change rate, h⁻¹ (default 0.5; 0.25 tight, 1.0 leaky).
- `V̇_mech` = mechanical supply/extract flow, m³/h.
- `η_HR` = heat recovery efficiency, 0 for exhaust-only.

For **peak heating** (EN 12831) the infiltration term uses the higher of
`n_inf` and the minimum hygienic rate `n_min = 0.5 h⁻¹`; for **annual energy**
the user's `n_inf` is used unchanged. This distinction is intentional: peak load
must be safe, annual energy must be honest.

**Test V1** — V = 250 m³, n_inf = 0.5 h⁻¹, no mechanical:

```
H_ve = 0.34 × 125 = 42.5 W/K
```

With 150 m³/h mechanical at η_HR = 0.80:

```
H_ve = 0.34 × (125 + 150×0.20) = 0.34 × 155 = 52.7 W/K
```

---

## 6. Peak heating load — EN 12831

```
Φ_H = H · (θ_int − θ_e,design) + Φ_RH
```

`Φ_RH` = reheat capacity for intermittent heating (Annex D), `f_RH` configurable,
default 0. Reported per zone and for the building.

**Test P1** — H = 247.0 W/K (204.5 + 42.5), θ_int = 20 °C, θ_e = −2 °C:

```
Φ_H = 247.0 × 22 = 5 434 W ≈ 5.43 kW
```

**Sanity bands** (flag, don't block): 25–35 W/m² new build, 40–60 W/m² insulated
existing, > 80 W/m² uninsulated.

---

## 7. Annual heating energy — EN ISO 13790 monthly

For each month with `θ_e,m < θ_set,heat`:

```
Q_ht,m = H · (θ_int − θ_e,m) · t_m / 1000        [kWh]   (t_m in h)
Q_gn,m = Q_sol,m + Q_int,m
γ_m    = Q_gn,m / Q_ht,m
η_gn,m = (1 − γ^a) / (1 − γ^(a+1))
a      = a₀ + τ/τ₀ ,  a₀ = 1, τ₀ = 15 h, τ = C_m / H
Q_nd,m = max(0, Q_ht,m − η_gn,m · Q_gn,m)
```

Solar gains (glazing only):

```
Q_sol,m = Σ_w A_w · g_gl · (1 − f_frame) · F_sh · I_m,orientation
```

- `I` from `data/solar.json` (monthly irradiation, kWh/m²).
- `Q_int = q_int · A_floor · t_m`, `q_int` default 4 W/m² — **verify the TOTEE
  value before shipping**.
- `C_m` from layer mass × c_p when densities exist, else a light/medium/heavy
  classifier.

Conversion to delivered energy:

```
Q_H,delivered = Q_nd / (η_em · η_dist · η_gen)
```

Defaults: `η_em` 0.88 radiators without controls → 0.96 underfloor;
`η_dist` 0.95; `η_gen` = SCOP 3.5–4.5 (heat pump), 0.92 condensing gas,
0.80 oil, 1.0 resistive.

**Test Q1** — H = 247 W/K, HDD = 1 100 K·day, no gains:

```
Q = 247 × 1100 × 24 / 1000 = 6 521 kWh/yr
```

Gains typically remove 20–35 % in a Greek dwelling → ~4 500–5 200 kWh net.

---

## 8. Cooling — peak and monthly

### 8.1 Peak sensible cooling load

```
Φ_C,sens = Φ_sol,peak + Φ_int + H_T·(θ_e,summer − θ_int,cool) + H_ve·(θ_e,summer − θ_int,cool)
Φ_sol,peak = Σ_w A_w · g_gl · (1 − f_frame) · F_sh · I_peak,orientation
```

- `I_peak` from `data/solar-peak.json` (design-day irradiance by orientation).
- Peak hour is assumed to be the hour of maximum solar gain on the dominant
  orientation; no hourly simulation.
- `H_T` and `H_ve` are the same coefficients as heating, evaluated at the summer
  design temperatures.

### 8.2 Latent load (optional, gated on data)

```
Φ_L = 0.83 · V̇ · (x_e − x_i)        [W]   x in g/kg
```

Requires `data/humidity.json` (design humidity ratio by zone). If absent, the
report states **"latent load excluded"** in the assumptions block. Never
silently omit it.

### 8.3 Monthly cooling energy

For each month with `θ_e,m > θ_int,cool`:

```
Q_gn,m = Q_sol,m + Q_int,m
Q_ht,m = H · (θ_int,cool − θ_e,m) · t_m / 1000      [kWh]  (negative = heat entering)
Q_C,nd,m = max(0, Q_gn,m − Q_ht,m)                  (no free cooling available)
```

For months with `θ_e,m ≤ θ_int,cool` (shoulder season), free cooling offsets part
of the gains and the utilization factor applies:

```
Q_ls,m = H · (θ_int,cool − θ_e,m) · t_m / 1000      [kWh]  (positive)
γ_m    = Q_ls,m / Q_gn,m
η_ls,m = (1 − γ^a) / (1 − γ^(a+1))
Q_C,nd,m = max(0, Q_gn,m − η_ls,m · Q_ls,m)
```

Delivered cooling energy:

```
Q_C,delivered = Q_nd / (η_em · η_dist · SEER)
```

Default `SEER` 3.0–4.0 for inverter splits, `η_dist` 0.95 (split), 0.90 (ducts).

**Test C1 (peak)** — 50 m² zone, H = 120 W/K, θ_int = 26 °C, θ_e,summer = 35 °C,
8 m² glazing, g = 0.6, f_frame = 0.2, F_sh = 0.7, I_peak = 500 W/m²,
q_int = 4 W/m²:

```
Φ_sol = 8 × 0.6 × 0.8 × 0.7 × 500 = 1 344 W
Φ_int = 4 × 50                   =   200 W
Φ_TV  = 120 × (35 − 26)          = 1 080 W
Φ_C   = 2 624 W ≈ 2.62 kW  (52 W/m²)
```

**Test C2 (monthly)** — same zone, July, θ_e = 28 °C, t = 744 h,
I_month = 190 kWh/m²:

```
Q_sol = 8 × 0.6 × 0.8 × 0.7 × 190 = 510.7 kWh
Q_int = 200 × 744 / 1000          = 148.8 kWh
Q_ht  = 120 × (26 − 28) × 744/1000 = −178.6 kWh
Q_C,nd = 510.7 + 148.8 − (−178.6)  = 838.1 kWh
```

Note the sign convention: `Q_ht` negative means heat entering through the
envelope, which *adds* to the cooling requirement.

---

## 9. Ground floors — deliberately deferred

EN ISO 13370 (B′ = A/(0.5·P), ground conductivity λ_g) is easy to get subtly
wrong. v1 exposes an **explicit, user-editable `U_equiv`** for ground floors,
seeded from the layered U with a visible note that ground-path effects are not
modelled. No invented formula.

---

## 10. Domestic hot water

```
Q_draw = 1.163 · V_litres · (θ_dhw − θ_cw,m) / 1000    [kWh/day]
Q_th   = Q_draw · f_dist + q_standby                   [kWh(th)/day]
Q_el   = Q_th / COP_seasonal    (heat pump)
Q_el   = Q_th / η_gen           (boiler, resistive)
```

Annual: sum over 12 months with the monthly cold-water temperature, then apply
the monthly solar fraction:

```
Q_el,year = Σ_m Q_el,m · (1 − f_solar,m)
```

**Test D1** — 4 × 50 L = 200 L/day, θ_dhw 50, θ_cw 15, COP 3.5,
standby 1.2 kWh(th)/day, f_dist 1.10:

```
Q_draw = 1.163 × 200 × 35 / 1000 = 8.14 kWh(th)/day
Q_th   = 8.14 × 1.10 + 1.2       = 10.16
Q_el   = 10.16 / 3.5             = 2.90 kWh(e)/day
Annual = 1 059 kWh(e)/yr
```

Sanity: 30–50 L/person/day low-consumption, 50–80 typical Greek household.
Flag outside 20–120.

---

## 11. Outputs contract

```ts
interface Results {
  building: ZoneResult;                 // aggregate
  zones: { zoneId: string; result: ZoneResult }[];

  monthly: {
    month: number;
    qHeat: number; qCool: number; qDhw: number;
    thetaE: number;
  }[];

  annual: { heat: number; cool: number; dhw: number; total: number };
  cost:   { heat: number; cool: number; dhw: number; total: number };
  co2:    { heat: number; cool: number; dhw: number; total: number };
  warnings: Warning[];
}

interface ZoneResult {
  zoneId: string;
  area: number;
  hTransmission: { total: number; byElement: { id: string; name: string; h: number }[] };
  hVentilation: number;
  hTotal: number;            // W/K
  peakHeat: number;          // W
  peakCoolSensible: number;  // W
  peakCoolLatent?: number;   // W, only when humidity data exists
  specificLoss: number;      // W/(m²·K)
  annualHeat: number;        // kWh delivered
  annualCool: number;        // kWh delivered
}

interface Warning {
  code: string;
  severity: 'info' | 'warning' | 'error';
  message: string;
  zoneId?: string;
  elementId?: string;
  field?: string;
}
```

`calculate()` is pure and memoised on the project hash. Errors block only the
affected element's contribution; everything else still computes.

---

## 12. Test plan (P1–P2 gate)

| ID | Case | Expected |
|---|---|---|
| U1 | Brick + EPS layers | 0.5176 W/m²K |
| U2 | Window composite | 1.820 W/m²K |
| U3 | Manual U passthrough | identical to input |
| H1 | Single-zone envelope | 204.5 W/K |
| H2 | Partition between zones | b = 0.20, H = 4.8 W/K |
| V1 | 250 m³, 0.5 ACH | 42.5 W/K |
| V2 | + 150 m³/h at 80 % HR | 52.7 W/K |
| P1 | H = 247, ΔT = 22 | 5 434 W |
| Q1 | HDD method | 6 521 kWh gross |
| C1 | Peak cooling | 2 624 W |
| C2 | July cooling energy | 838.1 kWh |
| D1 | 200 L/day, COP 3.5 | 1 059 kWh(e)/yr |
| Z1 | Two zones, one unheated | building H = sum, no iteration |
| E1 | Empty project | H = 0, no crash, one warning |
| E2 | Zero-area element | excluded, warning |
| E3 | Opening area > wall area | error on that element only |

Tolerances: 0.1 % on U, 0.5 W/K on H, 0.1 % on energy.
