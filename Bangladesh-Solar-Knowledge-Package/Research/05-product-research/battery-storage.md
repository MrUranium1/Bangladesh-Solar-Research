# Battery Storage — Chemistry, Sizing and Survival in Heat

> Access date: 2026-12-13. Confidence tags per `00-project/methodology.md`. Prices are in the companion catalogue; this note covers engineering and specification.

## Bottom line

Use **LFP** for daily cycling. Tubular lead-acid is for shallow backup, not daily deep cycling; NMC does not belong indoors in a Bangladeshi home. Buy modular 5–20 kWh LFP (**ESTIMATED**) with a real BMS, IEC 62619/63056 evidence, closed-loop inverter comms, and a Bangladeshi importer replacing within 30 days. Keep the battery at or below **30–35 °C** — heat, not cycling, is the warranty killer. Size on **usable kWh** after depth of discharge (DoD), round-trip and degradation, not nameplate.

## 1. Chemistry comparison

| Chemistry | Energy density | Cycle life (DoD) | Usable DoD | C-rate | Round-trip | BD fit | Confidence |
|---|---|---|---|---|---|---|---|
| **LFP** | 90–120 Wh/kg | 6,000+ (80–90%) | 90–95% | 0.5C cont/1C peak | 90–95% | **Best** | VERIFIED (catalogue) |
| Tubular lead-acid | 30–40 Wh/kg | 1,200–1,500 (50%) | 50% | 0.1–0.2C charge | 75–80% | Backup only | PARTIALLY VERIFIED |
| AGM/gel lead-acid | 30–40 Wh/kg | 600–1,000 (50%) | 50% | 0.1–0.2C charge | 75–80% | Short backup | PARTIALLY VERIFIED |
| NMC | 150–200 Wh/kg | 2,000–4,000 (80%) | 80–90% | 1C | 90–95% | Avoid indoors | PARTIALLY VERIFIED |

LFP wins on cycle life, efficiency and safety. Lead-acid is cheap upfront but heavy, short-lived and damaged by deep discharge. NMC is lighter but has a lower thermal-runaway threshold — wrong for a Dhaka apartment.

## 2. Cycle life vs DoD, and C-rate

Cycle life is quoted at a DoD and temperature. LFP gives 6,000+ cycles at 80–90% DoD; tubular lead-acid 1,200–1,500 at 50%; AGM/gel 600–1,000; NMC 2,000–4,000. **PARTIALLY VERIFIED**. Doubling lead-acid DoD roughly halves its life; LFP tolerates 100% but 80–90% is the warranty sweet spot. High C-rate and heat shorten life.

Lifecycle arithmetic: LFP at Tk 25,000/kWh nameplate, 90% usable, 6,000 cycles = **Tk 4.6 per usable kWh-cycle** (25,000 ÷ 0.9 ÷ 6,000). Lead-acid at Tk 10,800/kWh, 50% usable, 1,200 cycles = **Tk 18.1** (10,800 ÷ 0.5 ÷ 1,200). LFP is ~4× cheaper/cycle. **ESTIMATED**.

## 3. BMS: the part that actually fails

The BMS must monitor cell voltage/temperature, balance cells, trip on over/under-voltage and over-current, estimate SoC/SoH, and cut charging below 0 °C. It should expose **CAN or RS485** for closed-loop control; the inverter then stops charging on a BMS alarm.

Demand the BMS test report, firmware version and a spare BMS. In Bangladesh, BMS failure — not cell failure — is the most common warranty claim. **PARTIALLY VERIFIED**.

## 4. Heat, derating and calendar ageing

A 2025 LFP ageing study found **35 °C to 50 °C doubles capacity loss**, with high temperature the dominant driver. **VERIFIED** (ScienceDirect, 2025). Using that 15 K doubling, cycle life falls by about 1.6× per 10 K above 25 °C:

| Battery temperature | Relative cycle life |
|---|---:|
| 25 °C | 100% |
| 30 °C | ~80% |
| 35 °C | ~62% |
| 40 °C | ~50% |
| 45 °C | ~40% |

**ESTIMATED** by interpolating the 35→50 °C doubling. Calendar ageing is ~2–3%/year at 25 °C and 4–6%/year at 35–40 °C; store spare packs at 30–50% SoC. **ESTIMATED**.

Shade and ventilate the battery room, keep it out of a tin shed, allow 0.2 m between modules, and use fan/AC cooling above ~20 kWh. Measure the temperature at the top of the rack in April, not at the door.

## 5. Sizing method

**E_nominal = daily kWh × autonomy days ÷ (DoD × η_round-trip × η_inverter)**

For 10 kWh/day, one day of autonomy, 90% DoD, 90% round-trip and 95% inverter efficiency: **10 ÷ (0.9 × 0.90 × 0.95) = 13.0 kWh**. Add 10–20% for end-of-life capacity fade → **14–16 kWh**. **ESTIMATED**. Power check: 5 kW peak on 13 kWh is 0.38C, inside a 0.5C rating.

Do not size on nameplate alone. A 5.12 kWh module at 90% DoD is 4.6 kWh usable when new, and less at year 10.

## 6. Safety and thermal runaway

LFP thermal-runaway onset is around **270 °C**, versus roughly **150–210 °C** for NMC; propagation in NMC-811 is about **nine times faster** than LFP in one study. **VERIFIED** (ScienceDirect, 2024). LFP is not risk-free: a shorted pack still makes toxic smoke and intense heat.

Install in a non-combustible, ventilated room with smoke/heat detection, keep the pack out of living spaces, and follow manufacturer clearances. Do not apply water to a lithium fire; isolate and evacuate. Require **IEC 62619** (industrial lithium safety), **IEC 63056** (electrical energy storage) and, for off-grid, **IEC 61427-1** (PV off-grid performance). **VERIFIED** (IEC scopes).

## 7. Second-life and warranty

Second-life automotive modules can cut cost, but history is unknown, cells are unmatched, BMS integration is hard, and warranty is usually absent. Capacity-test them and use only for non-critical loads. **PARTIALLY VERIFIED**.

Warranty conditions to demand in writing: energy throughput (MWh) or cycle count, 10-year term, temperature window, certified installer, firmware logging, DoD/SoC limits, annual capacity test, and exclusions (water, lightning, off-grid misuse). **Bangladesh warranty routing is unconfirmed for most brands.**

## 8. What to specify in a tender / purchase order

1. **Chemistry/model:** LFP, nominal and usable kWh, 10-year warranty.
2. **Certificates:** IEC 62619, IEC 63056; IEC 61427-1 for off-grid; BDS equivalent.
3. **Cycle life:** at stated DoD and temperature; energy-throughput guarantee.
4. **BMS:** functions, CAN/RS485 protocol, closed-loop compatibility, spare BMS.
5. **C-rate:** continuous charge/discharge and peak.
6. **Temperature:** operating range, derating, cooling requirement.
7. **Safety:** cell maker, enclosure, fire test evidence, ventilation.
8. **Traceability/warranty:** cell lot, serials, capacity test on arrival; Bangladeshi importer, RMA address, freight and replacement SLA.

## 9. Common failure modes in Bangladesh

| Failure | Root cause | Prevention |
|---|---|---|
| BMS failure | Heat, cheap electronics, moisture | Reputable brand, spare BMS, dry room |
| Cell imbalance | Weak cell, no balancing | Matched cells, balancing BMS, capacity test |
| Overcharge/over-discharge | Open-loop or wrong settings | Closed-loop comms, correct limits |
| Capacity loss in heat | Battery room >35 °C | Shade, ventilation, fan/AC |
| Water ingress | Monsoon leak, flooded room | Raised rack, sealed enclosure |
| Counterfeit cells | Grey-market packs | Cell lot, serial, capacity test |
| Comms mismatch | Inverter/battery protocol | Compatibility test before order |
| Warranty refusal | No logging, wrong install | Log data, certified installer, written terms |

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| BAT-01 | IEC 62619:2022 — industrial lithium safety | https://webstore.iec.ch/en/publication/64073 | 2022-05-24 |
| BAT-02 | IEC 63056:2020 — lithium EES safety | https://webstore.iec.ch/en/publication/29224 | 2020-03-27 |
| BAT-03 | IEC 61427-1:2013 — PV off-grid battery performance | https://webstore.iec.ch/en/publication/5449 | 2013-04-23 |
| BAT-04 | Thermal runaway, NMC-811 vs LFP (eTransportation) | https://www.sciencedirect.com/science/article/pii/S2590116823000802 | 2024-01 |
| BAT-05 | LFP degradation, J. Energy Storage | https://www.sciencedirect.com/science/article/pii/S2352152X25014872 | 2025-07 |
| BAT-06 | Product comparison catalogue | `05-product-research/product-comparison-catalogue.md` | 2026-12-13 |
| BAT-07 | Policy & regulation — battery tax treatment | `01-market-research/04-policy-and-regulation.md` | 2026-12-13 |
| BAT-08 | Rahimafrooz solar battery warranty | https://www.rahimafrooz-solar.com/solar-and-cleantech-solutions | 2026-12-13 |
