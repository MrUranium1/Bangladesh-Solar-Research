# Major National Solar Companies — Bangladesh

**Workstream:** 02 — National companies (manufacturers, importers/distributors, wholesalers, large EPCs)
**Access date for all sources:** 2026-12-13
**Companion data:** [`company-database.csv`](company-database.csv) — 21 companies, field-by-field with source URLs and confidence tags.

> Scope note: this file covers *sellers* of solar equipment and services. Pure IPPs and unrelated conglomerates were researched and excluded (see §6). Every phone, email and address below was read from a page that was actually fetched; where a page failed, the field is `NOT FOUND` rather than guessed.

---

## 1. How this was built

1. Started from the hypothesis list (Rahimafrooz, Grameen Shakti, Omera, Parasol, Walton, Energypac, Electro Solar, Solarland, Solaric, Super Star, etc.).
2. Opened each company's own website, then its contact page, then product/price pages.
3. Where the official site was dead, parked or JavaScript-only, fell back to ENF Solar, Bangladesh business directories, LinkedIn and trade press — and tagged the row **PARTIALLY VERIFIED** with the word "directory" implied in the notes.
4. Tried to confirm, for each company: a legal identity, a reachable phone, a real address, a product scope, whether it manufactures or only trades, whether it publishes prices, and what warranty it claims.
5. Discarded candidates that turned out not to sell solar equipment at all (e.g. Smart Technologies BD — ICT distribution only) or that only generate power (IPPs).

Of 21 rows: **17 VERIFIED**, **4 PARTIALLY VERIFIED**, **0 UNVERIFIED**. Nothing in the CSV rests on a single unsourced claim.

---

## 2. The top twelve

| # | Company | Type | Why it matters | Channel role | Confidence |
|---|---|---|---|---|---|
| 1 | **Rahimafrooz Renewable Energy (RREL)** | Manufacturer + EPC | Only group with both a PV module line and what it calls the country's largest solar-battery plant; decades of rural distribution | Brand + project developer | VERIFIED |
| 2 | **Omera Solar** (Radiant Alliance / Omera Renewable) | Manufacturer + EPC | 600 MW/yr TOPCon module plant at Ashulia, 120 MW+ of EPC delivered, East Coast Group backing | The most credible local module *manufacturer* | PARTIALLY VERIFIED (directory contact) |
| 3 | **Walton Digi-Tech** | Manufacturer/brand | Only national brand publishing a full BDT price list for panels, IPS and LFP batteries; sells through Walton Plaza | Consumer/retail brand | VERIFIED |
| 4 | **Super Star Renewable Energy (SSREL)** | Importer/distributor + EPC | 2013-founded, ISO 9001/14001/45001, Global LEAP awards, own e-shop, multi-brand trading | Distributor + installer | VERIFIED |
| 5 | **Solaric** | EPC / C&I developer | CapEx and OpEx rooftop model, MegaROOF product, offices in Singapore/US | C&I project channel | VERIFIED |
| 6 | **Parasol Energy** (Paragon Group) | Manufacturer/developer | Module manufacturing claims plus mini-grid and utility JV projects | Brand + developer | PARTIALLY VERIFIED |
| 7 | **Electro Solar Power** | Manufacturer (est. 2009) | Widely described as Bangladesh's first PV module maker; IDCOL-approved | Legacy manufacturer | PARTIALLY VERIFIED (stale site) |
| 8 | **Energypac Electronics** | EPC + electrical manufacturer | Industrial group with solar EPC and its own electrical manufacturing base | EPC + equipment | PARTIALLY VERIFIED |
| 9 | **Solarland (SEDCOL)** | EPC/construction/O&M | Repositioned from module assembly to utility-scale EPC; 300+ MWp participation claimed | Utility EPC | VERIFIED |
| 10 | **Solar Electro Bangladesh (SEBL)** | Importer + mini-grid developer | Founded 2010, IDCOL/World Bank-backed mini-grids (Monpura, Kachikata, Noapara) | Importer + project developer | VERIFIED |
| 11 | **Grameen Shakti** | NGO / social enterprise | The historic SHS distribution machine; benchmark for rural reach and trust | Rural channel | VERIFIED |
| 12 | **TNS Engineering** | Licensed importer / wholesaler | Best-documented wholesale operation (UPS, batteries, panels, inverters, China sourcing office) | Wholesale | VERIFIED |

Two more deserve a place in any shortlist even though they are not in the twelve: **Visco Renewables** (the only clean Tier-1 brand authorisation found — Canadian Solar distributor, GCL sales partner) and **DeshSolar** (the best public BDT retail price evidence for Jinko, LONGi, GoodWe and HiTHIUM).

---

## 3. Who actually controls the channel

**The market has no single gatekeeper.** It splits into four fairly separate channels:

| Channel | Who holds it | What it means for a new entrant |
|---|---|---|
| **Brand manufacturing** | Rahimafrooz, Omera/Radiant Alliance, Walton, Parasol, Electro Solar | Capital-intensive and already over-supplied relative to domestic demand. Competing here means a factory, not a shop. |
| **Tier-1 import & distribution** | Visco (Canadian Solar/GCL), Super Star, TNS, SEBL, Noor Solar, DeshSolar | The realistic entry point. Brand authorisations are mostly informal and self-asserted, so a new distributor can sometimes take a line that is only weakly represented. |
| **EPC / project delivery** | Solaric, Energypac, Solarland, KFL Solartech, Super Star, Greenergy, New Nation | Fragmented, relationship-driven, and where the margin actually sits on C&I rooftop. Barriers are engineering credibility and net-metering paperwork, not capital. |
| **Rural / NGO programmes** | Grameen Shakti, BGEF, TMSS | Closed to newcomers except as a supplier. These organisations buy in volume and pay slowly. |

**Key structural point:** the manufacturers do not control retail. Walton is the exception — it owns its retail chain (Walton Plaza) and publishes prices. Everyone else sells through independents, which is why wholesale terms are almost never public and why published prices exist only for consumer-grade products (Walton) and online retailers (DeshSolar).

**Where the pricing power is:** importers who hold stock of Tier-1 modules (Jinko, LONGi, Canadian Solar, GCL) and can quote in 24–48 hours. Noor Solar advertises exactly this (64 districts, 24–48h warehouse dispatch); Visco advertises local stock plus customs handling. Speed of stock, not brand ownership, is the differentiator.

---

## 4. Manufacturer, assembler or trader?

The word "manufacturer" is used loosely in this market. What the evidence actually supports:

| Company | Makes cells? | Assembles modules? | Makes inverters/batteries? | Real classification |
|---|---|---|---|---|
| Omera Solar (Radiant Alliance) | No (imports cells) | **Yes** — 600 MW/yr TOPCon line, Ashulia | No | Module manufacturer (assembler of imported cells) |
| Rahimafrooz (RREL) | No | **Yes** — in-house PV module line | **Yes** — solar batteries | Module assembler + battery manufacturer |
| Walton | No | **Yes** (panel line; local assembly status of newest line unconfirmed) | **Yes** — IPS/inverters, LFP packs | Appliance manufacturer with solar line |
| Parasol Energy | No | **Claimed** — not independently confirmed | No | Claimed module manufacturer; verify on site |
| Electro Solar Power | No | **Yes, historically** (2009) | No | Legacy module assembler; current status uncertain |
| Solarland (SEDCOL) | No | **No longer** — product line dropped | No | EPC contractor |
| Super Star, SEBL, TNS, Visco, Noor, DeshSolar | No | No | No | Traders/importers/distributors |
| Solaric, Energypac, KFL, Greenergy, New Nation | No | No | Energypac makes switchgear/LED | EPC contractors |
| Grameen Shakti, BGEF, TMSS | No | Assembly/training at small scale | No | NGO programme owners |

**Nobody in Bangladesh makes solar cells.** Every "manufacturer" is a module assembler working from imported cells (typically Chinese). That matters for the feasibility study: local manufacturing is a packaging and logistics business with a thin technology moat, and it competes directly with imported finished modules that carry better-known brands.

---

## 5. Credible supplier/partner picks

Ranked by what a new distributor or EPC would actually gain.

### Tier A — worth a serious conversation
1. **Visco Renewables** — the only company found with an explicit, named Tier-1 authorisation (Canadian Solar authorized distributor; GCL authorized sales partner) plus Chisage storage. Small, focused, quote-based, transparent about documentation. Best first call for branded stock. *(Verify the authorisation with Canadian Solar's regional office — the claim is on Visco's own site.)*
2. **TNS Engineering** — genuine licensed importer with a published product catalogue, real engineering staff, a Guangzhou sourcing office and 50+ employees. Explicitly wholesale, explicitly not retail-priced. Strong for panels + inverters + batteries in one order.
3. **Super Star Renewable Energy** — the most complete local operator: importing, EPC, O&M, own e-shop, ISO-certified, 13 years old. Useful both as a supplier and as a competitor benchmark.

### Tier B — credible, with caveats
4. **Noor Solar** — fast-moving direct importer with in-house "Ultra Energy" brand, wholesale/indent and affiliate programmes. Young; verify trade licence and stock before prepaying.
5. **DeshSolar** — not a wholesaler, but the most useful *price reference* in the market; also a possible retail competitor.
6. **Solar Electro Bangladesh (SEBL)** — long-established importer with real mini-grid credentials; site is stale, so confirm current lines by phone.
7. **Greenergy Solutions** — small, clean EPC/importer with a live contact page; good for rooftop project work.

### Tier C — project partners rather than suppliers
8. **Solaric**, **Solarland (SEDCOL)**, **KFL Solartech**, **New Nation Solar** — EPC capability and C&I references. Approach for subcontracting or joint bids, not for stock.
9. **Rahimafrooz / Omera / Walton** — approach only if you intend to carry their brand; expect volume commitments.

### Avoid as a *supplier* (still relevant as customers/competitors)
- **Grameen Shakti, BGEF, TMSS** — buyers, not sellers, and slow payers.
- **Parasol, Electro Solar** — cannot currently confirm a working official web presence or current product availability.

---

## 6. Excluded after verification

These were researched and dropped because they do not sell solar equipment. Keeping them in a supplier database would inflate it with names that cannot supply anything.

| Entity | What it actually is | Why excluded |
|---|---|---|
| **Intraco Solar Power Ltd** | 30 MW IPP, Kaliganj (COD 2022) | Generates power; buys EPC, does not sell equipment |
| **Summit Power** | 1,664 MW across 17 plants; solar arm is project development | IPP only |
| **Beximco / Teesta Solar** | 200 MW IPP, Gaibandha (modules from LONGi) | IPP only; a *customer* of LONGi, not a channel |
| **United Group** | 1,146 MW IPP portfolio | IPP only |
| **Confidence Group** | HFO plants; 400 MW solar planned to 2028 | IPP only |
| **Smart Technologies (BD) Ltd** | HP/Dell/Cisco/Huawei ICT distribution | Not a solar business at all |
| **Deshbandhu Group** | Conglomerate incl. 10 MW captive power | No confirmed solar equipment trading arm |

**Do not confuse DeshSolar with Deshbandhu Group.** They are unrelated; DeshSolar is a Bangla Motor online retailer.

---

## 7. Price evidence actually found

Only two sources published usable BDT prices on the access date.

**Walton (official list prices, waltonbd.com):**

| Product | Price (BDT) |
|---|---|
| Mono panel 230 W | 8,250 |
| Mono panel 460 W | 13,750 |
| Mono panel 200 W | 12,300 |
| Solar hybrid IPS 1200 VA | 79,500 |
| Solar hybrid IPS 2050 VA (with 3×620 W panels + LFP) | 154,500 |
| Solar hybrid IPS 3000 VA | 229,990 |
| Solar hybrid IPS 5500 VA (with 10 panels) | 465,000 |

**DeshSolar (retail, deshsolar.com):**

| Product | Price (BDT) |
|---|---|
| Jinko 590 W | 13,570 |
| Jinko 625 W | 14,375 |
| Jinko 715 W | 16,445 |
| LONGi 355 W | 9,940 |
| GoodWe 20 kW on-grid | 145,000 |
| LVTOPSUN 51.2 V 100 Ah LiFePO4 | 99,990 |
| 18 kW / 15 kWh off-grid system | 1,052,000–1,192,500 |

Implied module price is roughly **BDT 22–25 per watt** for Tier-1 product at retail. Everything above that is BOS, inverter, battery and installation margin. Every other company in the database is quote-only — that silence is itself a finding, and the reason the pricing workstream (06) has to rely on quotes rather than published lists.

---

## 8. Red flags and cautions

1. **"Authorized distributor" is almost always self-asserted.** The only way to confirm is the manufacturer's own where-to-buy page. Only Visco names its brand authorisations specifically enough to test.
2. **Dead or parked official sites are common.** `solaricbd.com` returned HTTP 402; `parasol-energy.com` timed out and previously showed a HugeDomains parking page; `electrogroupbd.com` did not respond; `bgef.org` is an unrelated US foundation. A dead site does not mean a dead company, but it means you cannot verify anything from the desk.
3. **Copyright dates lie.** SEBL's site footer still says 2017; Electro Solar's site is 2017-era. Neither is evidence of current trading.
4. **Two companies publish prices and both are consumer-facing.** B2B pricing is opaque by design. Expect to be quoted differently on different days.
5. **Warranty claims are mostly unverifiable.** Walton publishes exact terms (20-year panel, 36-month LFP, 18-month inverter). Electro Solar claims 20 years. KFL says "1–25 years depending on component". Grameen Shakti, BGEF, TMSS, Solaric, Super Star, Omera, Parasol, SEBL and DeshSolar publish none.
6. **Manufacturing claims need a factory visit.** No company in this database makes cells. Visit before believing a "manufacturer" label, and check whether the line is running.
7. **The NGO channel is not a sales channel.** Grameen Shakti, BGEF and TMSS are programme buyers with procurement cycles measured in months.
8. **Directory data rots fast.** Two of the four PARTIALLY VERIFIED rows rest on directory records (Omera via ENF, Parasol via group site + directories). Both need a phone call before use.

---

## 9. Sources

All accessed **2026-12-13**.

1. Rahimafrooz Solar — contact page — https://rahimafrooz-solar.com/contact-us/
2. Rahimafrooz Solar — factory page — https://rahimafrooz-solar.com/factory/
3. Grameen Shakti — contact — https://gshakti.org/contact-us/
4. Solaric — contact — https://solaricglobal.com/contact/
5. ENF Solar — Omera Solar profile (updated 27 Apr 2026) — https://www.enfsolar.com/omera-solar
6. Paragon Group — Parasol Energy company page — https://www.paragongroup-bd.com/companies/parasol-energy-ltd
7. Super Star Renewable Energy — home — https://superstarsolarbd.com/
8. Bright Green Energy Foundation — contact — https://greenenergybd.com/contact/
9. TMSS — contact — https://tmss-bd.org/contact/
10. ENF Solar — Electro Solar Power profile — https://www.enfsolar.com/electro-solar-power
11. Energypac Electronics — home — https://energypacelectronics.com/
12. Solarland / SEDCOL — contact — https://www.solarland.com.bd/contact/
13. Solar Electro Bangladesh — home — https://www.solarelectrobd.com/
14. Walton — Solar Hybrid IPS range with prices — https://waltonbd.com/solar-hybrid-ips
15. Walton — 5500VA IPS product page (warranty table) — https://waltonbd.com/solar-hybrid-ips-5500va
16. Walton Digi-Tech — panel specification — https://waltondigitech.com/products/power/solar-hybrid-ips/walton-solar-hybrid-ips-solar-panel-2?tab=specs
17. New Nation Solar — contact — https://newnationbd.com/contact-us/
18. Supernova Engineering — home — https://www.supernova.com.bd/
19. Greenergy Solutions — contact — https://greenergy.com.bd/contact/
20. Noor Solar Energy — contact — https://noorsolaren.com/en/contact
21. DeshSolar — home and price catalogue — https://deshsolar.com/
22. DeshSolar — contact — https://deshsolar.com/contact/
23. TNS Engineering — home / FAQ — https://tnsgroup.com.bd/
24. TNS Engineering — contact — https://tnsgroup.com.bd/contact-us
25. TNS Engineering — solar panel range — https://tnsgroup.com.bd/products/category/solar-panel
26. Visco Renewables — contact — https://viscorenewables.com/contact-visco/
27. Visco Renewables — product catalogue — https://viscorenewables.com/products/
28. KFL Solartech — home and contact — https://kflsolartech.com/
29. SREDA stakeholder database (leads only, self-registered) — https://stdb.sreda.gov.bd/
30. IDCOL DRS approved module brands — https://drs.idcol.org/

---

## 10. What could NOT be verified

- **Official websites:** Parasol Energy has no confirmed working site; Electro Solar's group domain did not respond; Solaric's original domain is paywalled (HTTP 402). Omera Solar's own domain did not resolve — only the East Coast Group parent site and an ENF listing.
- **Parasol-specific contact details.** Only Paragon Group switchboard numbers and a group email were readable. Directory listings give 09678882064/2062 but could not be confirmed on a Parasol-owned page.
- **Factory reality.** No site visit was possible. Whether Omera's 600 MW line, Parasol's module line, Electro Solar's Ashulia plant or Walton's panel line are actually running at stated capacity is unconfirmed.
- **Dealership / wholesale programmes.** Not one company publishes dealer margins, MOQs, credit terms or territory rules. Every row says `NOT FOUND` for good reason. These must be collected by phone.
- **Warranty behaviour.** Published terms exist only for Walton (precise) and three vague claims (Electro Solar 20 years, KFL 1–25 years, others). Who actually honours an RMA in Dhaka, and how long it takes, is unknown.
- **Legal identity and ownership.** Trade licences, TIN/BIN, import registrations and true ownership were not checked. Group relationships (e.g. Super Star ↔ SSG, Omera ↔ East Coast, Solarland ↔ SEDCOL) are as stated by the companies.
- **Branch networks.** Only Grameen Shakti, BGEF and TMSS state branch counts. Dealer counts for everyone else are unknown.
- **Market share and revenue.** No reliable figures exist publicly. Any ranking in this document is an analyst judgement based on capacity claims, tenure, certifications and channel breadth — not on audited sales.
- **Current stock and lead times.** Not verifiable from the desk; all "in stock" labels are the companies' own.
- **Excluded but possibly relevant:** Deshbandhu Group, PRAN-RFL, Akij and other conglomerates may have solar procurement or trading arms that were not confirmed. They are not in the database because no solar-selling entity could be verified.
