# 05 — Product Research

> Access date: 2026-12-13. Confidence tags as per `00-project/methodology.md`.
> **Prices in this section are indicative retail/market bands, not quotations.** They move with FX, duty and stock. Re-quote before purchase.

## Contents

| File | What it covers |
|---|---|
| [`product-comparison-catalogue.md`](product-comparison-catalogue.md) | Brand-by-brand panels, inverters, batteries with specs, price bands, warranty, BD availability |
| [`panel-technology.md`](panel-technology.md) | Cell technology (PERC → TOPCon → HJT/ABC), bifacial, temperature, degradation, Bangladesh fit |
| [`inverter-selection.md`](inverter-selection.md) | Grid-tie vs hybrid vs off-grid, sizing, grid-code compliance, failure modes |
| [`battery-storage.md`](battery-storage.md) | LFP vs lead-acid, cycle life, BMS, sizing, Bangladesh heat, safety |
| [`bos-mounting-and-quality.md`](bos-mounting-and-quality.md) | Structures, wind loading, cables, protection, connectors, counterfeits |

## The 10 product decisions that actually matter

1. **Panel technology:** buy **n-type TOPCon** (or HJT/ABC at a premium); avoid p-type PERC unless heavily discounted. TOPCon is now the volume mainstream and has better temperature coefficient and degradation.
2. **Panel brand:** Tier-1 Chinese (Jinko, LONGi, Trina, JA, Canadian, Astronergy) is the value/quality sweet spot. REC is the premium verified channel. Avoid unknown relabels.
3. **Module wattage:** 550–620 W is the residential/commercial sweet spot; 620–720 W for large roofs where handling allows.
4. **Inverter topology:** **hybrid** for residential/SME (backup + net metering); **grid-tie string** for C&I where export/self-consumption dominates; **off-grid** only where there is no usable grid.
5. **Inverter brand:** Huawei/Sungrow/GoodWe for bankable C&I; Deye/Growatt/Solis for value hybrid; SMA for premium.
6. **Battery chemistry:** **LFP** for daily cycling; tubular lead-acid only for occasional backup. Do not put lead-acid on daily deep cycle.
7. **Battery brand:** Pylontech/Dyness/BYD/Huawei for warranty; HiTHIUM/Deye/Growatt for value; verify BMS and cycle claim.
8. **Mounting:** engineered for **80 m/s coastal wind** and corrosion; galvanised/aluminium, not painted mild steel.
9. **Protection:** DC SPD, AC SPD, proper earthing, DC isolator, RCD/RCBO; this is where cheap installs fail.
10. **Certification:** every model must be on the **SREDA approved list** (modules, inverters) and have **IEC 61215/61730** (panels) / **IEC 62109** (inverters) certificates naming the exact model.

## Price anchors (2026)

| Item | Indicative price | Tag | Source |
|---|---|---|---|
| Tier-1 panel, retail BD | ৳40–50/W | PARTIALLY VERIFIED | SolQis, Aug 2026 |
| Budget panel, retail BD | ৳27–36/W | PARTIALLY VERIFIED | SolQis |
| 750 W panel, retail | ~৳15,000 (~USD 121) | PARTIALLY VERIFIED | NDTV/Bloomberg, Nov 2026 |
| Panel, China FOB TOPCon | USD 0.107–0.115/W | PARTIALLY VERIFIED | pv magazine/SRI, Oct 2026 |
| Grid-tie inverter, 3–10 kW | ৳6,000–9,000/kW | PARTIALLY VERIFIED | SolQis |
| Hybrid inverter, 3–5 kW 1-ph | ৳75,000–1.6 lakh | PARTIALLY VERIFIED | SolQis |
| Hybrid inverter, 8–12 kW 3-ph | ৳1.8–3.2 lakh | PARTIALLY VERIFIED | SolQis |
| Grid-tie inverter, 50–110 kW | ৳5,000–8,000/kW | PARTIALLY VERIFIED | SolQis |
| LFP battery | ৳18,000–44,000/kWh | PARTIALLY VERIFIED | SolQis, Nov 2026 |
| 5.12 kWh LFP 48 V | ৳1.18–1.4 lakh | PARTIALLY VERIFIED | Enerzo, Info Ghor, Dec 2026 |
| Tubular 200 Ah 12 V (~2.4 kWh) | ৳22,000–30,000 | PARTIALLY VERIFIED | SolQis |
| Installed 5 kW on-grid | ৳2.6–3.6 lakh | PARTIALLY VERIFIED | samiulhasan, Sep 2026 |
| Installed 10 kW hybrid + 15–20 kWh | ৳7.9–11.4 lakh | PARTIALLY VERIFIED | samiulhasan |
| 1 MW rooftop EPC | ৳3.5–4.5 crore | PARTIALLY VERIFIED | RANCON via Daily Star |

## What "Tier 1" means — and what it does not

BloombergNEF's tiering is a **bankability** rating based on manufacturing capacity and track record, not a laboratory quality ranking. A "Tier 1" label does **not** guarantee that a specific model is good, that the panel is genuine, or that warranty will be honoured in Bangladesh. Use it as a filter, then verify the **model-level certificate and serial number**. **VERIFIED** (BNEF tiering methodology).

## The Bangladesh-specific product risks

1. **Heat.** Module temperature can exceed 60–70 °C; a panel with a poor temperature coefficient (−0.35%/°C or worse) loses more output. TOPCon/HJT are better than old PERC.
2. **Humidity and corrosion.** Coastal salinity attacks frames, clamps and connectors. Specify anodised aluminium, stainless fasteners, IP68 connectors.
3. **Soiling.** Dhaka dust causes 15.8–16.6% loss; bird feathers up to 40.7%. Cleaning is not optional. **VERIFIED** (ScienceDirect, 2026).
4. **Cyclones.** Coastal wind design speed 80 m/s. Mounting must be engineered; many local installs are not.
5. **Grid quality.** Voltage swings (−15%/+10%), frequency excursions, and outages. Inverters must have robust anti-islanding and wide voltage tolerance.
6. **Counterfeits and relabels.** Documented wattage inflation and mislabelled components. Serial-trace everything.
7. **Warranty distance.** No panel maker except REC publishes a BD distributor; battery channels are weakest. Assume warranty is only as good as your importer.

## Sourcing implication

For a new business, the rational product portfolio is:
- **Panels:** one Tier-1 line with SREDA approval and verifiable serials (e.g., Jinko/LONGi/Trina/JA via an authorised importer), plus a value line.
- **Inverters:** one bankable C&I line (Huawei/Sungrow/GoodWe) and one value hybrid line (Deye/Growatt/Solis).
- **Batteries:** one warrantable LFP line (Pylontech/Dyness/BYD) and one value LFP line (HiTHIUM/Deye/Growatt).
- **BOS:** local structures (cost advantage), imported DC/AC protection from reputable brands (Schneider, ABB, CHINT, SOCAMEX).

Details and model-level tables in the companion files.
