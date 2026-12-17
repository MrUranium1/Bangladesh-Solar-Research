# Panel Technology — What to Buy, and Why, in Bangladesh

> Access date: 2026-12-13. Confidence tags per `00-project/methodology.md`. Prices are in the companion catalogue; this note covers engineering and specification.

## Bottom line

Buy **n-type TOPCon**, 550–620 W, from a Tier-1 maker whose exact model is on SREDA's approved list and whose IEC 61215/61730 certificate names the factory. TOPCon is mainstream: about −0.30%/°C, low LID/LeTID, 30-year power warranty. Pay for HJT or ABC only where a tender rewards efficiency or roof area binds. Do **not** finance a project on bifacial gain — most Bangladeshi roofs are dark, so plan **3–8%**, not 10–20%. Heat, soiling and counterfeit modules are the real risks.

## 1. Cell architecture

| Architecture | Module efficiency | Temp. coeff. Pmax | Bifaciality | First-year LID/LeTID | Bangladesh fit | Confidence |
|---|---|---|---|---|---|---|
| p-type PERC | 20.5–22.0% | −0.34 to −0.36%/°C | ~0.70 | 1–3% / 1–4% possible | Only if heavily discounted | VERIFIED (datasheets) |
| **n-type TOPCon** | 21.5–23.2% | −0.29 to −0.31%/°C | 0.75–0.80 | <1% / low | **Default** | VERIFIED (datasheets) |
| n-type HJT | 22.0–23.5% | −0.23 to −0.26%/°C | 0.85–0.90 | ~0% / very low | Premium; best heat | VERIFIED (REC) |
| n-type ABC/IBC | 23.0–24.5% | −0.24 to −0.27%/°C | 0.70–0.80 | Low | Area-constrained roofs | VERIFIED (AIKO/Maxeon) |

TOPCon's n-type silicon has less boron–oxygen, so less LID/LeTID than p-type PERC. Its coefficient is ~0.05%/°C better than PERC — about 2 points at Bangladesh cell temperatures. HJT is another ~0.05 better with near-zero LID, but costs more and has weaker warranty routing. ABC/IBC wins on area, not heat.

## 2. Heat and bifacial gain

A module is rated at 25 °C cell. At 35 °C ambient, NOCT 45 °C and 1,000 W/m²: **Tcell ≈ 35 + 25×1,000/800 = 66.3 °C**, a 41.3 K rise. At −0.30%/°C, a 620 W module makes **620 × (1 − 0.0030 × 41.3) = 543 W**; at −0.24%, 559 W; at −0.35%, 530 W. **ESTIMATED** from datasheet coefficients.

With soiling, conversion and cable loss, a good system delivers **75–85% of STC energy** annually. **ESTIMATED**. IEC 61730-1:2023 covers modules with 98th-percentile operating temperature ≤70 °C; Bangladesh roofs can exceed that, so require **IEC TS 63126** evidence for large/critical arrays. **VERIFIED**.

Bifacial gain = bifaciality × rear irradiance. On dark bitumen plan 0–3%; aged concrete 3–6%; white roof 8–12%. **ESTIMATED**. The honest rooftop number is **3–8%**, with a light roof and elevated array. Glass-glass modules weigh 30–38 kg.

## 3. Degradation, PID, hotspot, matching

| Mechanism | Practical number | Mitigation / test | Confidence |
|---|---|---|---|
| LID | 1–3% PERC; <1% n-type | Light-soak; MQT 19.3 | VERIFIED |
| LeTID | 1–4% PERC; lower TOPCon | Ask for data; avoid p-type on hot roofs | PARTIALLY VERIFIED |
| PID | 0–10%+ | IEC TS 62804-1/MQT 21; resistant encapsulant; earthing | VERIFIED |
| Hotspot | Can destroy module | MQT 09; bypass diodes; shade survey | VERIFIED |

LeTID worsens at high module temperature and can appear weeks after commissioning, not on the flash report. **Module matching:** strings are current-limited by the weakest module; buy one model/batch, sort by Imp. A 1–2% current mismatch costs 1–2% of output. **ESTIMATED**.

## 4. Certification and string sizing

IEC 61215 is **design qualification**, not a lifetime prediction; IEC 61730 is **safety qualification**. You need both, and the certificate must name the **exact model and factory**. Bangladesh adopts them as **BDS IEC 61215/61730**; modules are on BSTI's compulsory list and net-metered models must be on SREDA's approved list. **VERIFIED**.

Illustrative 620 W TOPCon: Voc 55.0 V, Vmp 46.0 V, Isc 14.2 A; Voc coefficient −0.25%/°C, Vmp −0.30%/°C. Inverter: 1,000 V max DC, MPPT 200–850 V.

- Cold check at 10 °C: Voc = 55.0 × [1 + 0.0025 × 15] = **57.1 V**; max modules = 1,000/57.1 = **17.5 → 17**.
- Hot check at 66 °C cell: Vmp = 46.0 × [1 − 0.0030 × 41] = **40.3 V**; min modules = 200/40.3 = **5**.
- 16 modules = **9.92 kWp**; cold Voc 913 V; hot Vmp 645 V; 1.24 DC:AC on an 8 kW inverter.

Check every string; 17 modules is ~970 V cold, with little margin.

## 5. Bangladesh-specific guidance

- **Soiling is a design parameter.** A 2026 Dhaka study measured average loss of **15.8% (natural dust), 16.2% (construction dust), 16.6% (biological debris), 29.0% (wood powder), 40.7% (bird feathers)** over 141 days. **VERIFIED** (ScienceDirect, 2026). A review reports **1.30%/day at 0°, 0.79%/day at 30°, 0.05%/day at 90°**. **PARTIALLY VERIFIED**.
- Design flat roofs at **10–15° minimum tilt** (**ESTIMATED**), never 0°. Budget **weekly cleaning in the dry season (Nov–Apr)** for dusty sites, monthly for clean residential; soft brush and water only.
- **Monsoon (Jun–Sep)** cleans the glass but exposes every roof penetration. Finish waterproofing and DC insulation tests before June.
- **Wind:** coastal design speed is **80 m/s** (Chattogram, Cox's Bazar, Patuakhali, Barguna, Sandwip, Teknaf); **Dhaka is 65.7 m/s** per BNBC 2020 Table 6.2.8. Do not mix them. **VERIFIED** (BNBC 2020).
- **Humidity/salinity:** IP68 connectors, anodised frames, stainless fasteners, sealed boxes.

## 6. What to specify in a tender / purchase order

1. **Technology:** n-type TOPCon (or HJT/ABC where justified); name cell type and maker.
2. **Model/wattage:** exact model, 550–620 W preferred; 620–720 W only if handling and roof load are checked.
3. **Certificates:** IEC 61215-1/-1-1/-2 and IEC 61730-1/-2 naming model and factory; BDS IEC equivalents; SREDA approval number.
4. **Temperature data:** Pmax/Voc coefficients, NOCT/NMOT, LeTID test data.
5. **PID:** IEC TS 62804-1 / MQT 21 evidence; PID-resistant encapsulant.
6. **Mechanical:** ≥5,400 Pa front / 2,400 Pa rear, frame/glass type, junction-box IP, connector brand.
7. **Traceability:** serial range, factory test report, packing list, EL image for large orders.
8. **Warranty:** product/power documents naming the **Bangladesh importer and RMA address**; who pays freight; incoming visual/EL inspection.

## 7. Common failure modes in Bangladesh

| Failure | Root cause | Prevention |
|---|---|---|
| Hotspots/burnt backsheet | Droppings, leaves, parapet shade, failed diode | Shade survey, cleaning, diode test |
| Relabelled wattage | Counterfeit/rebadged modules | Buy from importer with factory test report; flash-test sample |
| PID/power loss | High voltage + humidity + susceptible encapsulant | PID-resistant module, correct earthing, MQT 21 |
| Delamination/backsheet cracks | UV, humidity, cheap materials | IEC 61730 review; reputable brand |
| Junction-box ingress | Poor sealing, cable strain | IP68 box, drip loop, strain relief |

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| PT-01 | IEC 61215-1:2021 — design qualification | https://webstore.iec.ch/en/publication/61345 | 2021-02-23 |
| PT-02 | IEC 61730-1:2023 — module safety, construction | https://webstore.iec.ch/en/publication/59803 | 2023-09-13 |
| PT-03 | Dhaka soiling study, Next Energy 2026 | https://www.sciencedirect.com/science/article/pii/S2949821X26004084 | 2026-10 |
| PT-04 | BNBC 2020 basic wind speeds (Table 6.2.8) | https://www.dpp.gov.bd/upload_file/gazettes/39201_96302.pdf | 2020-02-18 |
| PT-05 | SREDA approved modules for net metering | http://nsrra.sreda.gov.bd/solar/nem/smodule | 2026-10-05 |
| PT-06 | SREDA net-metering mandatory standards | https://nshd.sreda.gov.bd/uploads/p/1767673466.pdf | 2025 |
| PT-07 | BSTI mandatory certification list (315 products) | https://www.bangladeshtradeportal.gov.bd/kcfinder/upload/files/Legal_1755751010.pdf | 2025-06-29 |
| PT-08 | Product comparison catalogue | `05-product-research/product-comparison-catalogue.md` | 2026-12-13 |
