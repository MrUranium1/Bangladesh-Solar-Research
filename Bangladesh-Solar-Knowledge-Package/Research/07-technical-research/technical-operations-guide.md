# Technical Operations Guide — Solar EPC in Bangladesh

> **Access date:** 2026-12-13. **Scope:** C&I rooftop 10 kW–1 MW, with residential notes. **Tags:** VERIFIED · PARTIALLY VERIFIED · UNVERIFIED · ESTIMATED, per [`00-project/methodology.md`](../00-project/methodology.md). Design inputs are examples; re-check the exact datasheet before construction.

## 1. Bottom line / operating model

A solar EPC is a **five-gate process** — survey, design, install, commission, net-meter — plus a **twenty-year O&M annuity**. Equipment is imported and commoditised; the margin is engineering judgement, utility paperwork, installation quality and response time. **ESTIMATED**.

| Gate | Deliverable | Failure if missed |
|---|---|---|
| Survey | Load and roof report | Undersized system, roof overload, NEM rejection |
| Design | SLD, string plan, structural check | Fire risk, low yield, failed inspection |
| Install | Mounted, waterproofed, labelled array | Leaks, corrosion, loose MC4, call-backs |
| Commission | Test pack and as-built | Utility refuses energisation |
| NEM | Permission, meter, agreement | No export payment, months of delay |
| O&M | Cleaning, thermography, repairs | Soiling and battery failure, churn, no annuity |

**Operating rule:** never energise before the permission letter, and never commission without a signed test pack. **ESTIMATED**.

## 2. Site survey and feasibility

### 2.1 Roof measurement and structural check

Measure the **usable** roof. A 620 W module is 2.382 × 1.134 m = **2.70 m²**; at 22.95% efficiency that is ~230 W/m². One kWp needs ~4.35 m² of module and **5.5–6.5 m²** with walkways, rows and plant. **ESTIMATED** (datasheet). Record usable area per zone, RCC slab/beam/purlin, waterproofing and drains, access and crane pad, vents and lightning protection, corrosion/asbestos, and array dead load, typically **12–25 kg/m²**. **PARTIALLY VERIFIED** (Noor Solar, 2026). A licensed structural engineer must sign the roof check against **BNBC 2020**, not the EPC’s own one-pager. **ESTIMATED**.

### 2.2 Shading survey

Use a **Solar Pathfinder/SunEye** for the horizon, a **drone** for obstructions, and **PVsyst/Helioscope 3D** for inter-row and parapet shading. Survey 09:00–15:00 in December and June, record future obstructions, and redesign or reprice above **5% annual shading loss**. **ESTIMATED**.

### 2.3 Load analysis from 12-month bills

Collect 12 bills or the utility portal export: monthly kWh, maximum demand, power factor, tariff, sanctioned load and daytime share. Self-consumed units earn the retail tariff; exports earn the BERC bulk rate less a 10% maintenance charge. **VERIFIED** for the rule (`04-policy-and-regulation.md`); the split is **ESTIMATED**.

| Case | Annual kWh | Max demand | Daytime share | Sanctioned load | NEM cap (AC) | Recommended |
|---|---:|---:|---:|---:|---:|---|
| SME clinic | 42,000 | 9.2 kW | 55% | 12 kW | 12 kW | 10 kW AC / 11.16 kWp |
| Factory | 2,100,000 | 640 kW | 62% | 800 kW | 800 kW | 500 kW AC / 595 kWp |

The cap is **100% of sanctioned load, measured as inverter AC output** (Net Metering Guideline 2025); medium/EHT consumers are also capped at **80% of transformer capacity**, and a larger system needs a separate application and possibly the Grid Stability Committee. Exceeding approved AC output triggers a warning, then termination. **VERIFIED**.

### 2.4 Grid quality

Log the point of common coupling for **7 days** (Fluke 1770 or equivalent): voltage, frequency, THD, sags, outages, imbalance, PF. The NEM window is **−15%/+10% voltage** and **±1% frequency**, with anti-islanding disconnect within **2 seconds**. **PARTIALLY VERIFIED** (secondary summary of the guideline). Check the transformer tap where voltage runs high.

## 3. System design

### 3.1 String sizing — 10 kW

Jinko **JKM620N-66HL4M-BDV**: Pmax 620 W, Voc 49.08 V, Vmp 40.74 V, Isc 16.08 A, Imp 15.22 A, Voc coefficient −0.25%/°C. **VERIFIED** (datasheet). Assume a 10 kW three-phase hybrid with two MPPTs, 150–850 V window, 1,000 V maximum, 26 A per MPPT. **ESTIMATED**.

| Check | Calculation | Result | Pass? |
|---|---|---:|---|
| Modules | 10 kW / 0.62 kW → 18 for DC/AC 1.12 | 18 × 620 = 11,160 Wp | — |
| Configuration | 2 strings × 9 | 9 modules/string | — |
| Cold Voc at 5 °C | 49.08 × [1 + (−0.0025)(−20)] × 9 | 463.8 V | < 850 V |
| Hot Vmp at 65 °C | 40.74 × [1 + (−0.0035)(40)] × 9 | 315.4 V | > 150 V |
| String current | 15.22 A | < 26 A/MPPT | Yes |
| DC/AC | 11.16 / 10 | 1.12 | Yes |

The Voc coefficient is printed on the datasheet; the Vmp coefficient (**−0.35%/°C**) is not, and is a conservative planning value. Re-run the hot-Vmp check with the manufacturer's figure when it is available, and never size the string to the inverter's maximum voltage on the strength of a nominal Voc. **ESTIMATED**

### 3.2 String sizing — 500 kW

Use 960 modules = **595.2 kWp**, 48 strings of 20, five 100 kW inverters (1,100 V maximum, MPPT 200–1,000 V).

| Check | Calculation | Result | Pass? |
|---|---|---:|---|
| Modules | 500 kW × 1.19 | 960 | — |
| Strings | 960 / 20 | 48 | — |
| Cold Voc at 5 °C | 20 × 51.53 V | 1,030.7 V | < 1,100 V |
| Hot Vmp at 65 °C | 20 × 35.04 V | 700.8 V | 200–1,000 V |
| DC/AC | 595.2 / 500 | 1.19 | Yes |
| Strings/inverter | 48 / 5 | 9–10 | Within MPPT count |

### 3.3 Clipping and DC/AC ratio

For Bangladesh rooftop, **DC/AC 1.10–1.25** is the practical band: below 1.10 the inverter is under-used; above 1.30 clipping and derating become material. At 1.19, clipping costs roughly **0.3–0.8% of annual energy**; model **0.5%**. **ESTIMATED**. The NEM cap applies to **AC output**, so a 1.20 DC/AC system on a 500 kW AC inverter still counts as 500 kW. **VERIFIED** for the cap.

### 3.4 Cable and voltage drop

Use copper ρ = 0.0175 Ω·mm²/m at 20 °C; at 70 °C use ~0.021 and add ~20%. **ESTIMATED**. Accept **≤2% DC** and **≤3% AC** total; aim for ≤1% DC and ≤2% AC.

| Circuit | Cable | Length | Current | Drop | % |
|---|---|---:|---:|---:|---:|
| 10 kW string | 6 mm² DC | 25 m | 15.22 A | 2.22 V | 0.61% of 366 V |
| 10 kW AC | 4 mm² Cu | 20 m | 14.7 A | 2.23 V | 0.56% of 400 V |
| 500 kW LV | 4 × 185 mm² | 30 m | 736 A | 0.90 V | 0.23% of 400 V |
| 500 kW MV | 3 × 95 mm² | 200 m | 26.2 A | 1.67 V | 0.015% of 11 kV |

The 10 kW AC current is 10,000/(√3 × 400 × 0.98) = 14.7 A; the 500 kW LV current is 736 A. **ESTIMATED**. Size DC cable at **1.25 × Isc** and AC cable/breaker at **1.25 × inverter output**; use double-insulated, UV-rated **IEC 62930** DC cable derated for rooftop temperature.

### 3.5 Protection coordination

| Device | Rule | Example |
|---|---|---|
| String fuse | 1.56 × Isc, ≤ module max series fuse | 1.56 × 16.08 = 25.1 A → **25 A gPV** (max 35 A) |
| DC isolator | ≥ system Voc, DC-rated, IP66 | 1,000 V/32 A for 10 kW; 1,100 V for 500 kW |
| DC SPD | Type 2, 1,000/1,500 V | One per MPPT/combiner |
| AC breaker | ≥1.25 × inverter AC current | 20 A 3P for 10 kW; 800 A ACB for 500 kW |
| RCD | 300 mA Type A for fire; 30 mA for sockets | Confirm inverter DC-injection requirement |
| Earthing | ≤5 Ω commercial; ≤1 Ω large plant | Copper-bonded rods, equipotential bonding |

The 25 A fuse uses the module’s 16.08 A Isc and 35 A maximum series fuse. **VERIFIED** (datasheet) and **ESTIMATED** (1.56 factor). Selectivity: cable ampacity > breaker > expected current; SPD upstream; earth bar bonded to frame, inverter and building earth.

### 3.6 NEM meter and CT placement

The utility installs or approves a **bi-directional smart meter** at the point of common coupling. **VERIFIED**. For CT services: primary ≥1.5 × maximum load current, class **0.5S**, mounted on the **utility side ahead of the solar tap** so it sees import and export — never clamp the solar feeder alone. A separate generation meter is optional but useful for O&M and theft checks. Seal and photograph the meter/CT; record ratio, serials and constant. **ESTIMATED**.

## 4. Wind and structural engineering

### 4.1 BNBC 2020 design wind

BNBC 2020 Table 6.2.8 gives a **3-second gust at 10 m, Exposure B, 50-year return**: Chittagong **80.0 m/s**, Cox’s Bazar **80.0**, Barisal 78.7, Khulna 73.3, Dhaka **65.7**, Sylhet 61.1, Rajshahi 49.2. **PARTIALLY VERIFIED** (secondary tabulation).

Basic velocity pressure: **q₀ = 0.000613 V² kPa**. **VERIFIED** (BNBC/ASCE 7 form). At 80 m/s, q₀ = **3.92 kPa**; at 65.7, **2.65 kPa**; at 49.2, **1.48 kPa**. Design pressure **p = q₀ × Kz × Kd × Kzt × I × G × Cp**. Use Kz 1.0, Kd 0.85, Kzt 1.0, I 1.0, G 0.85, Cp −1.2. **ESTIMATED**.

Worked uplift per 2.70 m² module at Cox’s Bazar: q_design = 3.92 × 0.85 × 0.85 = **2.83 kPa**; uplift = 2.83 × 1.2 = **3.40 kPa**; force = 3.40 × 2.70 = **9.18 kN ≈ 936 kgf per module** (Dhaka: **~633 kgf**). **ESTIMATED**. Hence **ballast alone is not viable on an exposed coastal roof**: ~0.9 t per panel is impractical. Mechanically fix to RCC with chemical anchors or clamp to steel purlins; treat the number as an order-of-magnitude warning, not a stamped calculation.

### 4.2 Ballast vs penetration

| Roof / zone | Method | Acceptable when | Never |
|---|---|---|---|
| RCC, inland, low-rise | Ballast trays with deflectors | Wind ≤~55 m/s, 1.5 safety factor | Loose blocks/sandbags |
| RCC, coastal (≥70 m/s) | Chemical anchors + flashed feet | Engineered pull-out test | Ballast alone |
| Metal standing seam | Non-penetrating seam clamps | Clamp rated for seam | Drill through seam |
| Metal trapezoidal | Stitch screws at purlins + EPDM washers | Purlin gauge verified | Fix into the pan |
| Asbestos/fragile | Avoid or over-rail | Specialist assessment | Walk on sheets |

### 4.3 Waterproofing

**RCC:** raise feet **150–200 mm** above the membrane; set anchors in **PU sealant** with an **EPDM boot** and lead flashing; never puncture at a low point or drainage path; keep slope; flood-test 24 hours before and after; photograph every penetration. **ESTIMATED**.

**Metal:** neutral-cure silicone and EPDM washers; isolate aluminium from galvanised steel; verify purlin pull-out; re-tension after the first monsoon. **ESTIMATED**.

### 4.4 Cyclone-season windows

The Bay of Bengal cyclone season is **April–May and October–November**, the post-monsoon window being statistically more severe. **VERIFIED** (ReliefWeb/CENN). Install **November–March** where possible; never leave a partial array exposed in cyclone months; secure modules daily; monitor BMD warnings and keep a tie-down plan. **ESTIMATED** operational rule.

## 5. Installation workflow

### 5.1 Mobilisation and safety

Confirm the permission letter and structural sign-off before mobilising. **ESTIMATED**.

- **Working at height:** scaffold with guardrails, harness anchored above shoulder height, edge protection, tool lanyards; no work in lightning or high wind.
- **DC arc:** 1,000/1,500 V DC arcs do not self-extinguish. Isolate, verify dead, use DC-rated tools and PPE. **VERIFIED** general electrical safety.
- **Battery:** insulated tools, no jewellery, ventilated room, manufacturer’s SDS and torque specs.
- **Electrical:** lock-out/tag-out, permit to work, first-aid/CPR-trained supervisor on site.

### 5.2 Module handling and torque

Two-person lift; never lift by cables or junction box; do not stand on modules; store upright and shaded. Torque (verify the manual):

| Fastener | Typical torque | Tag |
|---|---:|---|
| MC4 gland nut (Stäubli) | 3.4–3.5 N·m | VERIFIED (Stäubli MA231) |
| Module clamp | 14–20 N·m | UNVERIFIED (installer practice) |
| Rail/top clamp bolt | 25–35 N·m | UNVERIFIED (installer practice) |

The MC4 figure is the connector maker's own published value. The clamp and rail figures are common installer practice, **not** a manufacturer specification: they vary with module frame, clamp type and rail gauge, so take them from the module installation manual and the structure supplier's data sheet on every project. **ESTIMATED** for the practice rows.

Use a calibrated wrench and mark each fastener: over-torque cracks the connector, under-torque arcs and leaks. **ESTIMATED**.

### 5.3 Commissioning tests

| Test | Standard / instrument | Acceptance |
|---|---|---|
| Earth continuity and insulation resistance | IEC 62446-1; ohmmeter, 1,000 V megohmmeter | ≤1 Ω; ≥1 MΩ per string |
| String Voc and Isc | Multimeter / clamp meter | ±5% and ±10% of expected, temperature-corrected |
| I-V curve | I-V tracer | FF ≥0.75; no steps |
| Thermography | IEC 62446-3, IR camera | ΔT <10 °C Class 1; 10–20 Class 2; >20 Class 3 |
| Anti-islanding and grid trip | IEC 62116; inverter test menu | Disconnect ≤2 s; −15%/+10% V; ±1% f |
| RCD and documentation | RCD tester; IEC 62446-1 pack | Within rated time/current; complete and signed |

The 1 MΩ threshold and 1,000 V test voltage are **VERIFIED** (IEC 62446-1); ΔT classes are **PARTIALLY VERIFIED** (IEC 62446-3); grid windows are **PARTIALLY VERIFIED** (NEM guideline).

### 5.4 Commissioning checklist

- [ ] Permission letter and approved SLD on site
- [ ] Structural sign-off and 24-hour flood test
- [ ] Array torque-marked; MC4 pairs matched and mated
- [ ] DC/AC cables labelled at both ends
- [ ] Earth continuity and earth resistance recorded
- [ ] String Voc/Isc recorded against expected
- [ ] Insulation resistance ≥1 MΩ per string
- [ ] I-V curves captured and filed
- [ ] Thermography of all strings and joints
- [ ] Anti-islanding and grid-trip tests passed
- [ ] Inverter firmware and grid code set for Bangladesh
- [ ] Monitoring online and alerts configured
- [ ] Meter/CT installed, sealed and photographed
- [ ] As-built SLD, string layout and serial list signed
- [ ] Warranty cards and O&M manual handed over
- [ ] Customer trained on shutdown and cleaning
- [ ] NEM second application and Annex-3 submitted

## 6. Net-metering process

Apply at **nem.powerdivision.gov.bd** (or hard copy, Annex-1). **VERIFIED** (Net Metering Guideline 2025).

| Step | Actor | Maximum time | Output |
|---|---|---|---|
| 1. Apply with consumer no., load, AC/DC, inverter/battery, GPS, SLD | Consumer/EPC | — | Application ID |
| 2. Acknowledge/evaluate; site inspection | Utility | — | Field report |
| 3. Permission to install | Utility | 10 working days from application | Permission letter |
| 4. Install; submit Annex-3 + second application | Consumer/EPC | 8 months from permission | Evaluation request |
| 5. Inspect/commission | Utility | — | Evaluation report |
| 6. Sign agreement | Both | 15 working days from second application | NEM agreement; COD |
| 7. Bi-directional meter installed/verified | Utility | — | Metered import/export |
| 8. Settlement | Utility | Quarterly, after Mar/Jun/Sep/Dec | Payment |

Exports offset imports monthly; **10% of net exported electricity** is deducted as a maintenance charge; the residual is paid at the **BERC bulk tariff for the voltage level**, quarterly by bank/mobile/cheque, not cash. **VERIFIED**. The **Tk 10.50/unit** incentive applies only to rooftop systems installed by **28 February 2027**, for three years to 28 February 2030. **VERIFIED**. If the utility misses a timeline, complain to **SREDA** with evidence; its decision binds the utility. **VERIFIED**.

## 7. Operations and maintenance

### 7.1 Cleaning and water use

| Segment | Dry season (Nov–Mar) | Monsoon (Jun–Sep) |
|---|---|---|
| Residential | Every 2 weeks | Monthly |
| Commercial/industrial | Weekly–fortnightly | Monthly |
| Coastal (salt) and construction-adjacent | Weekly | Fortnightly |

Water use is about **1 L/m²** of module area per wash in NREL's O&M guidance (relaying Naeem 2014, who also put cleaning cost at USD 0.25–1/m²); a 2025 review of ~250 studies reports **0.31–4.95 L/m², average 2.1 L/m²**. A 2.70 m² module therefore takes roughly **1–13 L** per wash. **VERIFIED** for both published figures, though the review does not state whether its figure is per wash or per year. A 500 kW plant of 960 modules (2,592 m²) needs **~2,600–5,400 L/wash**. **ESTIMATED**. Clean early morning or evening with a soft brush; no abrasives or high pressure near connectors, and never wash a hot array.

### 7.2 Soiling loss evidence (Dhaka)

| Contaminant | Average performance loss |
|---|---:|
| Natural dust | **15.8%** |
| Construction dust | **16.2%** |
| Biological debris | **16.6%** |
| Wood powder | **29.0%** |
| Domestic bird feathers | **40.7%** |

**VERIFIED** (Next Energy, 2026, DOI 10.1016/j.nxener.2026.100918; 141-day paired-panel study, uncertainty ±2.1% k=2). Bird droppings and fibrous debris are the largest losses: clean them specifically, not with a monthly hose-down.

### 7.3 Thermography, inverter and battery

- **Thermography:** annually, after hail/storm and after any string fault; look for hot cells, diode hotspots, junction-box heat and MC4 heating. **ESTIMATED** cadence.
- **Inverter:** monthly remote error-log/derating/DC-AC/temperature/firmware check; quarterly fans, filters, terminals.
- **Battery:** monthly SOC/SOH and cell balance; quarterly capacity test; annual full test and torque check. A battery losing >20% in year 1 is a warranty case, not “calibration.” **ESTIMATED**.

### 7.4 Spares and SLAs

Spares: gPV fuses, DC/AC SPDs, MC4 pairs, DC isolators, assorted AC breakers, inverter fan/filter kits, sealant/EPDM washers, one spare CT/meter. **ESTIMATED**.

| Priority | Example | Remote | Site | Restoration |
|---|---|---|---|---|
| P1 | Total outage, safety hazard | 2 h | 24–48 h | 3 days |
| P2 | Partial string/derating | 4 h | 72 h | 7 days |
| P3 | Cleaning, cosmetic, reporting | 1 day | 2 weeks | 30 days |

Target **98% energy-based availability** from the portal. **ESTIMATED**.

### 7.5 Pricing a monthly O&M contract (ESTIMATED)

**10 kW:** 6 visits × (technician Tk 1,500 + helper Tk 800 + vehicle Tk 700 + consumables Tk 250) = **Tk 19,500**; monitoring/admin **Tk 6,000**; subtotal **Tk 25,500**; 20% margin → **Tk 30,600/year = Tk 2,550/month = Tk 3,060/kW/year**. Round to **Tk 3,000–4,500/kW/year**.

**500 kW:** 24 visits × (2 technicians Tk 3,000 + vehicle Tk 1,200 + consumables Tk 800) = **Tk 120,000**; thermography **Tk 30,000**; monitoring **Tk 24,000**; admin **Tk 30,000**; subtotal **Tk 204,000**; 20% margin → **Tk 244,800/year = Tk 490/kW/year**. Round to **Tk 450–700/kW/year**.

Anchor: the CPD SHS survey found average repair costs of **Tk 152–270** and **2.72 days** average repair time, with battery faults at **77.3%** of repairs. **VERIFIED** (CPD 2026).

## 8. Monitoring and data

| Layer | Data | Cadence |
|---|---|---|
| Array | String DC V/I, irradiance, module/ambient temp | 5–15 min |
| Inverter | AC power/energy, efficiency, fault code, temp, grid V/f | 5 min |
| Meter, battery, weather | Import/export kWh, demand, PF; SOC, SOH, cell spread, cycles; rain and soiling proxy | 5–15 min |

**Alerts:** zero generation in daylight >30 min; string mismatch >10%; PR drop >10% month-on-month; inverter offline >2 h; grid V outside −15%/+10%; frequency outside ±1%; battery temp >45 °C; cell imbalance >50 mV. **ESTIMATED**.

**PR benchmarks:** 27 kWp Dhaka rooftop **82.4–82.6%** and ~1,341 kWh/kWp/yr (MDPI 2025); 200 kWp BBS rooftop **~0.81** (IEEE 2025); 6.7 MW floating Hatirjheel **0.81–0.87** (PVsyst); industry guide **75–85%** and **1,200–1,400 kWh/kWp/yr** — all **PARTIALLY VERIFIED**. Model **78–84% PR** and **1,250–1,400 kWh/kWp/yr**; investigate below 75%, treat below 70% as a fault. **ESTIMATED**.

**Underperformance:** compare PR year-on-year and string currents at equal irradiance; run an I-V curve on the weak string; thermograph; check soiling, shading and clipping; reconcile the meter with the inverter. **Theft/tamper:** night-time export, meter below inverter, bypassed CT, broken seal, or load rising when solar is off. Compare utility meter, portal and clamp meter; photograph seals; audit quarterly. **ESTIMATED**.

## 9. Team, tools and vehicle

| Resource | 1 crew | 5 crews |
|---|---|---|
| Field staff | 1 lead electrician/supervisor, 1 installer, 1 helper | 15 (5 leads, 5 installers, 5 helpers) |
| Office | Owner does design and sales | Design engineer, service manager, store/procurement, admin |
| Vehicle | 1 pickup/van | 5 pickups/vans + shared crane/lift |
| Kit and safety | Meters, torque wrench, shared IR camera, harnesses, first-aid | 5 sets + I-V tracer, thermal camera, power-quality analyser, scaffold inventory, hydraulic crimper |

**Training:** electrical supervisor licence, working-at-height certificate, first aid/CPR, manufacturer certification (Huawei, Sungrow, GoodWe, Deye), SREDA/IDCOL installer orientation, IEC 62446-1 commissioning. Keep a training matrix with expiry dates. **ESTIMATED**.

## 10. Quality failures seen in Bangladesh

| Failure | Root cause | Prevention |
|---|---|---|
| Water leak after monsoon | Penetration not flashed; sealant on wet surface | Raised feet, EPDM boot, PU sealant, 24-h flood test |
| Corroded structure/clamps | Painted mild steel, dissimilar metals, coastal salt | Hot-dip galvanised/anodised aluminium, stainless fasteners |
| Burnt MC4/junction box | Under-torque, wrong crimp, undersized cable | Calibrated crimper, 3.4–3.5 N·m, pull test, IR scan |
| Inverter tripping | Grid V/f outside window, poor earthing | 7-day PQ log, wide-range inverter, ≤5 Ω earth |
| String underperformance | Shading, mismatch, bypass-diode failure | Shading survey, same-model strings, I-V commissioning |
| Battery early death | Lead-acid on daily deep cycle, hot room, no BMS data | LFP for cycling, cool ventilated room, capacity test |
| Fire/safety incident | No DC isolator/SPD/RCD, live work | Protection coordination, LOTO, DC-rated tools |
| Warranty denied | Non-original mounting, no serial record, no test pack | Follow manual, register serials, keep commissioning pack |

A 2022 TBS investigation documented wattage relabelling, undersized DC cable and mislabelled MPPT controllers; the CPD 2025 survey found **~46%** of solar home systems non-functional, with battery faults causing **77.3%** of repairs. **VERIFIED** (TBS via `04-international-suppliers/README.md`; CPD). Most failures are installation and component-quality failures, not panel physics. **ESTIMATED**.

## Sources

All accessed **2026-12-13**. “Fetched” means the page or its search-result extract was read for this document.

| ID | Source | URL | Supports |
|---|---|---|---|
| T-01 | SREDA, Net Metering Guideline 2025 | https://www.nshd.sreda.gov.bd/page?pid=15 | NEM rules |
| T-02 | NEM portal | https://nem.powerdivision.gov.bd/ | Process steps |
| T-03 | NEM Guideline 2025 PDF | https://objectstorage.ap-dcc-gazipur-1.oraclecloud15.com/n/axvjbnqprylg/b/V2Ministry/o/office-powerdivision/2025/11/6edebef8-58b7-4ac6-a2ca-426882653183.pdf | Clauses 3.1–3.7 |
| T-04 | BNBC 2020, Part 6 Ch. 2, Table 6.2.8 (gazetted code) | https://www.dpp.gov.bd/upload_file/gazettes/39201_96302.pdf | City basic wind speeds |
| T-05 | Noor Solar structural guide | https://noorsolaren.com/en/blog/commercial-rooftop-solar-structural-assessment-bangladesh | Load, fixing |
| T-06 | Dhaka soiling study | https://doi.org/10.1016/j.nxener.2026.100918 | 15.8–40.7% losses |
| T-07 | CPD SHS survey | https://cpd.org.bd/resources/2026/10/Assessing-the-Decline-of-Solar-Home-Systems-in-Bangladesh.pdf | 46.9%, 77.3% |
| T-08 | Jinko JKM600-630N-66HL4M-BDV datasheet (manufacturer) | https://jinkosolar.com/uploads/JKM605-630N-66HL4M-BDV-F6-EN.pdf | Voc 49.08 V, Isc 16.08 A, −0.25%/°C Voc, 5400/2400 Pa |
| T-09 | IEC 62446-1:2016 commissioning tests | https://webstore.iec.ch/en/publication/24057 | Insulation resistance, test regime |
| T-10 | IEC TS 62446-3:2017 thermography | https://webstore.iec.ch/en/publication/28628 | IR inspection |
| T-11 | Stäubli MC4 assembly instructions (MA231) | https://www.staubli.com/content/dam/ecs/technical-documentation/assembly-instructions/RE/PV_MA231-en.pdf | 3.4–3.5 N·m gland torque |
| T-12 | Jinko module mechanical limits | https://jinkosolar.com/uploads/JKM605-630N-66HL4M-BDV-F6-EN.pdf | Clamp zones, 5400/2400 Pa |
| T-13 | Cyclone season | https://reliefweb.int/report/bangladesh/bangladesh-tropical-stormcyclone-disaster-summary-sheet-8-april-2018 | Apr–May, Oct–Nov |
| T-14 | 27 kWp Dhaka PR study | https://www.mdpi.com/1996-1073/18/24/6513 | PR 82.4–82.6% |
| T-15 | 200 kWp BBS PR study | https://ieeexplore.ieee.org/document/11014026 | PR ~0.81 |
| T-16 | O&M KPI guide | https://noorsolaren.com/en/blog/commercial-solar-plant-performance-monitoring-kpi-bangladesh | PR 75–85% |
| T-17 | NREL PV O&M best practices (3rd ed.) | https://docs.nrel.gov/docs/fy19osti/73822.pdf | Cleaning water ~1 L/m², cost USD 0.25–1/m² |
| T-18 | pv magazine, review of 250 cleaning studies | https://www.pv-magazine.com/2025/02/04/pressurized-water-cleaning-can-improve-pv-generation-efficiency-by-10 | Water 0.31–4.95 L/m², avg 2.1 |
