# Inverter Selection — Grid Interface, Efficiency and Uptime

> Access date: 2026-12-13. Confidence tags per `00-project/methodology.md`. Prices are in the companion catalogue; this note covers engineering and specification.

## Bottom line

Buy a string or hybrid inverter from Huawei, Sungrow or GoodWe for C&I, and Deye, Growatt or GoodWe for homes, with IEC 62109 safety, IEC 61727 or IEEE 1547:2018 grid-interface and IEC 62116 anti-islanding evidence, plus SREDA approval and a named Bangladesh service partner. Size DC:AC at 1.15–1.3, keep the unit out of direct sun, and check hot/cold string voltages against the MPPT window. The inverter is roughly 20% of system cost (**ESTIMATED**) but nearly all of the grid-compliance and downtime risk; unbranded units are a false economy.

## 1. Topology: match the inverter to the job

| Topology | Best use | Trade-off | Bangladesh availability |
|---|---|---|---|
| String grid-tie | 3–125 kW rooftop/C&I | Distributed MPPT, easy service; many units for MW | VERIFIED (catalogue) |
| Central | >500 kW plants | Fewer units; engineered DC, single point of failure | Limited |
| Hybrid | Home/SME with battery + backup | One box; battery port limits PV | VERIFIED (Deye/GoodWe/Growatt) |
| Off-grid | No grid/mini-grid | Needs battery and generator support | VERIFIED (Victron/Deye) |
| Micro | Shade-tolerant roofs | High cost and maintenance | Niche |

Transformerless units are lighter and ~0.5–1% more efficient, but need proper DC/AC isolation, insulation monitoring and PID care. Galvanic isolation suits harsh grids and some industrial sites. **VERIFIED** (topology/textbook).

## 2. Efficiency: read the curve, not the headline

Catalogue maximum efficiency is 98.2–99%. **VERIFIED**. That peak occurs at 40–60% load; at 10% load expect 95–97%, at 100% about 98%, and European/CEC weighted efficiency is typically 97.5–98.5%. **ESTIMATED** from typical datasheet curves.

Bangladesh heat derates the unit above roughly 40–45 °C ambient. An outdoor enclosure in direct sun can reach 60 °C, cutting output and life. Mount it shaded and ventilated with 0.3 m clearance, avoid a west wall, and size the enclosure for 50 °C. **PARTIALLY VERIFIED** (datasheet derating curves). Overload headroom is typically 1.1× continuous and ~1.2× for 10–60 s; do not rely on it in 45 °C ambient. **ESTIMATED**.

## 3. MPPT window and DC:AC sizing

Illustrative inverter: 1,000 V max DC, MPPT 200–850 V, 26 A per MPPT. Cold Voc must stay below 1,000 V and hot Vmp above 200 V. A 16-module 620 W string (Voc 55.0 V, Vmp 46.0 V) gives 913 V cold and 645 V hot — comfortable. **ESTIMATED** (see panel note for the arithmetic).

DC:AC of 1.15–1.3 is normal in Bangladesh to cover heat and soiling. At 1.3, clipping is typically 0.5–1.5% of annual energy. **ESTIMATED**. Do not exceed the inverter's maximum input current or Isc; combine and fuse strings per IEC 62548-1.

| DC:AC | Effect |
|---|---|
| 1.0 | No clipping, but under-sized in heat/soiling |
| 1.2 | Good balance |
| 1.4 | 2–4% clipping; only if cheap DC |

## 4. Grid code and protection

The Net Metering Guideline 2025 requires IEC 61727 or IEEE 1547:2018, anti-islanding to IEC 62116, voltage **−15%/+10%**, frequency **±1% of 50 Hz (49.5–50.5 Hz)**, and disconnection within **2 s**. **PARTIALLY VERIFIED** (secondary summary of the guideline; PDF not directly parsed).

IEC 62109-1 is the safety standard for PV power conversion equipment; IEC 61727 defines the utility interface; IEC 62116 is the islanding-prevention test. **VERIFIED** (IEC scopes). IEEE 1547:2018 ride-through settings may differ from the Bangladesh guideline; for net metering, the guideline prevails. Confirm reconnect delay and ramp rate with the utility.

Bangladesh grid voltage swings are widely reported but field data is **UNVERIFIED**. Specify a wide AC input range, event logging and Type 2 surge protection; do not rely on the inverter to absorb repeated surges.

## 5. AC vs DC coupling

| Coupling | Architecture | Round-trip | Best for | Trade-off |
|---|---|---|---|---|
| DC-coupled | PV and battery share the hybrid inverter's DC bus | ~90–95% | New builds, backup | One brand; higher capex |
| AC-coupled | PV grid-tie plus separate battery inverter | ~85–90% | Retrofit, mixed brands | Extra conversion; two units |

Arithmetic: battery round-trip 95% × inverter 97% = **92%** for the DC path. An AC-coupled path adds another conversion: 0.95 × 0.97 × 0.97 = **89%**. **ESTIMATED**. DC coupling saves roughly 3–5 points; AC coupling is easier to retrofit and lets PV keep running if the battery inverter fails.

## 6. Common failure modes in Bangladesh, and spares

| Failure | Root cause | Prevention / spare |
|---|---|---|
| DC arc or connector burn | Loose MC4, undersized cable | Torque/crimp, genuine MC4, thermal scan |
| IGBT/boost failure | Heat, lightning, overload | Shaded mount, SPD, spare board |
| Fan/filter clogging | Dust | Clean 6-monthly, spare fan |
| Capacitor ageing | Heat and operating hours | Design for 10 years; replace at 8–10 |
| SPD/lightning damage | Monsoon storms | Type 2 SPD, spare cartridge |
| Moisture ingress | Monsoon, poor IP/glands | IP65+, drip loop, correct gland |
| Firmware/comms loss | Network, update | Local logging, documented firmware |

Keep **one spare inverter per 10–20 units**, or one per critical site; stock fans, SPD cartridges, DC switches, comm dongles and a firmware copy. Target a 48–72 h service SLA. **ESTIMATED** best practice.

## 7. What to specify in a tender / purchase order

1. **Certificates:** IEC 62109-1/-2, IEC 61727 or IEEE 1547:2018, IEC 62116; SREDA approval number.
2. **Rating:** string/hybrid, AC kW at 45 °C, max DC input, MPPT count/window, max current per MPPT.
3. **Efficiency:** maximum and weighted, plus derating curve at 40/45/50 °C.
4. **Grid settings:** voltage/frequency trip, reconnect delay, ramp rate, anti-islanding test report.
5. **Battery interface:** DC voltage range, CAN/RS485 protocol, closed-loop compatibility.
6. **Protection:** DC/AC SPD, DC isolator, arc-fault/insulation monitoring, IP rating.
7. **Monitoring:** portal, Modbus, data ownership, local logging.
8. **Service:** Bangladesh partner, spares list, SLA, firmware support, warranty routing.

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| INV-01 | IEC 62109-1:2026 — PV power conversion safety | https://webstore.iec.ch/en/publication/86154 | 2026-11-27 |
| INV-02 | IEC 61727:2004 — utility interface | https://webstore.iec.ch/en/publication/5736 | 2004-12-14 |
| INV-03 | IEC 62116:2014 — anti-islanding test | https://webstore.iec.ch/en/publication/6479 | 2014-02-26 |
| INV-04 | Net Metering Guideline 2025 (SREDA PDF) | https://nshd.sreda.gov.bd/uploads/p/1767673466.pdf | 2025 |
| INV-05 | Policy & regulation — technical limits | `01-market-research/04-policy-and-regulation.md` | 2026-12-13 |
| INV-06 | Product comparison catalogue | `05-product-research/product-comparison-catalogue.md` | 2026-12-13 |
| INV-07 | SREDA approved 3-phase inverters | https://nsrra.sreda.gov.bd/solar/nem/gti3ph | 2026-10-11 |
| INV-08 | SREDA approved 1-phase inverters | http://nsrra.sreda.gov.bd/solar/nem/gti1ph | 2026-09-29 |
| INV-09 | IEC 62548-1:2023 — PV array design | https://webstore.iec.ch/en/publication/64171 | 2023-12-07 |
| INV-10 | BSTI mandatory certification list | https://www.bangladeshtradeportal.gov.bd/kcfinder/upload/files/Legal_1755751010.pdf | 2025-06-29 |
