# BOS, Mounting and Quality — Where Systems Actually Fail

> Access date: 2026-12-13. Confidence tags per `00-project/methodology.md`. Prices are in the companion catalogue; this note covers engineering and specification.

## Bottom line

BOS is **20–30% of cost** (**ESTIMATED**) and most of the failures. Spend on a galvanised or anodised structure engineered for site wind, IEC 62930 DC cable, genuine MC4 connectors, DC/AC SPDs and proper earthing. On the coast, design for **80 m/s** and C5 corrosion; in Dhaka, **65.7 m/s** and heavy soiling. Never let an installer substitute unrated cable, mix connector brands or omit SPDs — those defects burn roofs and void warranties.

## 1. Wind loading

BNBC 2020 gives a 3-second gust at 10 m, Exposure B, 50-year return. **Dhaka is 65.7 m/s**; exposed coastal districts (Chattogram, Cox's Bazar, Patuakhali, Barguna, Sandwip, Teknaf) are **80.0 m/s**. **VERIFIED** (BNBC 2020 Table 6.2.8).

Dynamic pressure is **q0 = 0.000613 V² kPa** (0.5ρV², ρ ≈ 1.225 kg/m³). At 80 m/s: 0.000613 × 6,400 = **3.92 kPa**; at 65.7 m/s: 0.000613 × 4,316 = **2.65 kPa**. **VERIFIED** (physics).

Design uplift = q0 × Kz × Kzt × Kd × GCp. With Kz 0.72, Kzt 1.0, Kd 0.85 and GCp −1.3: 3.92 × 0.72 × 0.85 × 1.3 = **3.12 kPa** at 80 m/s; 2.65 × 0.72 × 0.85 × 1.3 = **2.11 kPa** at 65.7 m/s. **ESTIMATED** — a structural engineer must confirm the factors for the actual geometry.

| Site | V (m/s) | q0 (kPa) | Illustrative uplift (kPa) |
|---|---:|---:|---:|
| Dhaka | 65.7 | 2.65 | 2.11 |
| Exposed coast | 80.0 | 3.92 | 3.12 |

Edge/corner zones see higher suction: use 1.5× margin on anchors, pull-test fixings, no friction-only clamps. **ESTIMATED**.

## 2. Corrosion and salinity

Coastal sites are roughly C5. Specify hot-dip galvanising **≥80 µm** (ISO 1461), 304/316 stainless fasteners, 6005-T5 anodised rails, and isolating washers between dissimilar metals. Avoid mild-steel clamps and bare steel on aluminium. **PARTIALLY VERIFIED**.

Monsoon humidity accelerates corrosion: drain holes, no water traps, annual inspection; aluminium must not sit in standing water.

## 3. Roof penetration and waterproofing

Prefer ballasted mounting where wind uplift allows. Otherwise use chemical anchors, proper flashing, EPDM/silicone seals and sealant, and hose-test before the monsoon. Do not rely on mastic alone. Keep a 0.3–0.5 m walkway, check roof load (kg/m²), and distribute load rather than cantilevering. Penetrate at high points, not valleys.

## 4. DC/AC cable sizing and voltage drop

Target **≤2% DC** and **≤3% AC** drop, ≤5% total (**ESTIMATED**). For DC: Vdrop = 2LIρ/A. For three-phase AC: Vdrop = √3LIρ/A. Use ρ_copper ≈ 0.0175 Ω·mm²/m at 20 °C, ~0.023 at 90 °C.

- **DC example:** 30 m one-way, 16.7 A, 6 mm², 600 V → 2 × 30 × 16.7 × 0.0175 ÷ 6 = **2.92 V = 0.49%**. **ESTIMATED**.
- **AC example:** 40 m, 14.4 A, 6 mm², 400 V → 1.732 × 40 × 14.4 × 0.0175 ÷ 6 = **2.91 V = 0.73%**. **ESTIMATED**.

Use **IEC 62930** 1.5 kV DC cable, derated for temperature/grouping. Protect with the correct breaker/fuse; never use AC cable on DC.

## 5. SPD, earthing and isolation

- **DC SPD:** Type 2 per **IEC 61643-31**, 1,000/1,500 V, at the array and at the inverter.
- **AC SPD:** Type 2 at the distribution board.
- **Earthing:** equipotential bonding of frames and rails; single-point earth; target ≤10 Ω and test it. **ESTIMATED** (common design target).
- **Isolation:** lockable DC isolator at the array and inverter, IP66; string fuses where more than two strings; arc-fault detection where available.
- Label DC and AC circuits and fit a dual-supply warning.

## 6. Connectors and counterfeits

Use genuine Stäubli, Amphenol or Renhe connectors to **IEC 62852**, IP68; mate only same-brand male/female. Crimp with the correct tool, pull-test, and provide UV strain relief. Never mix brands or re-use old connectors.

Counterfeit MC4s overheat and start fires; Bangladesh investigations have found undersized cable and mislabelled components. Buy from an authorised distributor; inspect plating and click-fit. **PARTIALLY VERIFIED** (TBS; BEAMA).

## 7. Monitoring and commissioning

Monitor string current, energy and alarms; irradiance and module temperature are optional. Keep at least one year of data and agree who owns it.

| Commissioning check | Acceptance |
|---|---|
| Visual/torque | No damage; fixings torqued to spec |
| Insulation resistance | ≥1 MΩ at 1,000 V (typical) |
| String Voc/Isc | Within ±5% of expected, per string |
| Polarity | Correct at every string and combiner |
| Earth continuity | Low resistance; bonding complete |
| SPD | Correct type, indicator healthy |
| Anti-islanding | Test record or certificate |
| Thermal scan | No hot connectors or junction boxes |
| Documents | As-built, test sheet, O&M manual |

The insulation-resistance criterion is **PARTIALLY VERIFIED**; confirm against IEC 62548-1 and the manufacturer. The rest is **ESTIMATED** best practice.

## 8. What to specify in a tender / purchase order

1. **Structure:** hot-dip galvanised ≥80 µm or 6005-T5 anodised; stainless fasteners; design wind speed stated.
2. **Structural calc:** stamped calculation for the site; anchor pull-test.
3. **Roof:** penetration detail, flashing, waterproofing warranty.
4. **DC cable:** IEC 62930, 1.5 kV, 4–6 mm², UV-rated; voltage-drop calculation.
5. **AC cable:** copper, sized, ≤3% drop.
6. **Connectors:** IEC 62852, genuine brand, same-brand mating.
7. **SPD/earthing:** IEC 61643-31 DC SPD, Type 2 AC SPD, earth test.
8. **Isolation/labelling:** lockable DC isolators, dual-supply labels.
9. **Monitoring:** string-level, portal, data ownership.
10. **Commissioning:** test sheet, thermal scan, as-built, O&M manual.

## 9. Common failure modes in Bangladesh

| Failure | Root cause | Prevention |
|---|---|---|
| Connector burn/fire | Loose crimp, mixed or fake MC4 | Genuine same-brand, correct tool, thermal scan |
| DC cable cracking | UV, ozone, wrong cable | IEC 62930, UV-rated, conduit/strain relief |
| Roof leak | Poor flashing, mastic only | Engineered penetration, hose test |
| Structure corrosion | Coastal salt, mild steel | Galvanise/anodise, stainless, annual inspect |
| SPD missing/failed | Cost cutting, monsoon surge | Type 2 DC/AC, spare cartridge |
| Poor earthing | Loose bond, no test | Equipotential bonding, earth test |
| Inverter overheating | Mounted in sun | Shade, ventilation, 0.3 m clearance |
| Monsoon ingress | Gland/seal failure | IP65+, drip loop, correct gland |

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| BOS-01 | BNBC 2020 basic wind speeds (Table 6.2.8) | https://www.dpp.gov.bd/upload_file/gazettes/39201_96302.pdf | 2020-02-18 |
| BOS-02 | BNBC wind commentary (Dhaka 65.7, coast 80 m/s) | https://www.solaracks.com/resources/global-design-wind-speeds-for-solar-mounting-systems | 2026-07-29 |
| BOS-03 | IEC 62930:2017 — 1.5 kV DC PV cable | https://webstore.iec.ch/en/publication/28067 | 2017-12-13 |
| BOS-04 | IEC 62852:2014+AMD1:2020 — PV connectors | https://webstore.iec.ch/en/publication/66763 | 2020-03-25 |
| BOS-05 | IEC 61643-31:2018 — PV SPDs | https://webstore.iec.ch/en/publication/26931 | 2018-01-10 |
| BOS-06 | IEC 62548-1:2023 — PV array design | https://webstore.iec.ch/en/publication/64171 | 2023-12-07 |
| BOS-07 | TBS — solar market fraud | https://www.tbsnews.net/features/panorama/how-solar-market-fraud-impeding-renewable-growth-474050 | 2022-08-09 |
| BOS-08 | BEAMA — DC PV connectors/couplers | https://www.beama.org.uk/static/d1e02666-f8c9-4c72-af3998db429877f6/a3d8329e-059e-4994-9cc886d28a47dbf8/BEAMA-Technical-Bulletin-DC-PV-Connectors.pdf | 2026 |
| BOS-09 | Product comparison catalogue | `05-product-research/product-comparison-catalogue.md` | 2026-12-13 |
| BOS-10 | Policy & regulation — wind and net metering | `01-market-research/04-policy-and-regulation.md` | 2026-12-13 |
