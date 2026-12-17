# Financial Feasibility

> **Access date 2026-12-13.** All outputs come from [`models/solar_financial_model.xlsx`](models/solar_financial_model.xlsx), which contains live formulas. This document interprets the model; it does not hardcode the conclusions.
> **These are planning scenarios, not forecasts.** Every driver is an ESTIMATED input derived from the market, price and policy evidence elsewhere in this project. Replace them with your own numbers before committing capital.

## 1. Bottom line

| Scenario | Year 1 revenue | Year 1 net profit | Net margin | Capital needed | Payback | 3-year ROI |
|---|---|---|---|---|---|---|
| **Small retail** (1 shop, 8 systems/month) | Tk 2.22 crore | Tk 21.4 lakh | **9.6%** | Tk 28.1 lakh | **1.1 years** | **347%** |
| **Medium installer** (110 kW/month C&I EPC) | Tk 5.83 crore | Tk 14.3 lakh | **2.5%** | Tk 1.03 crore | **>3 years** | **77%** |
| **Large distributor** (383 kW/month, container import) | Tk 11.78 crore | Tk 50.8 lakh | **4.3%** | Tk 2.37 crore | **2.7 years** | **101%** |

Three findings dominate:

1. **Small retail is the best risk-adjusted entry.** Lowest capital, fastest payback, highest margin percentage. It is also the most fragile in absolute terms — a bad quarter hurts.
2. **Medium EPC is the weakest of the three on these assumptions** — high revenue, thin margin, heavy working capital, and payback beyond three years. It only works if you hold gross margin above ~20% and keep opex under ~10% of revenue.
3. **Large distribution earns the most absolute profit but consumes the most capital** and depends on import duty, FX and stock turn. It is a scale game, not a startup.

This is why the recommended strategy is **retail first, EPC second, import third** — not because distribution is bad, but because it is the last capability you can afford to build.

## 2. How the model is built

Each scenario sheet has:

- a **drivers block** (the only editable cells),
- a **month-by-month Year 1** build with ramp-up, volume growth, price growth, cost inflation, opex, depreciation, interest and tax,
- a **3-year summary**,
- a **capital and returns** block (working capital, debt, equity, payback, ROI, break-even).

The Summary sheet pulls the three together. The Sensitivity sheet flexes price and volume on the medium case.

**Conventions**

| Item | Treatment |
|---|---|
| Currency | Bangladesh taka (Tk) |
| Tax | 25% on positive profit. **No solar tax exemption is assumed** — SRO 400 / SRO 211 exist but their scope is contested. Exemption is upside. |
| Depreciation | Straight line over the stated life |
| Interest | Fixed rate on original debt principal; no repayment schedule |
| Working capital | COGS ÷ 365 × working-capital days |
| VAT | Assumed passed through; not modelled |
| Export incentive (Tk 10.50/unit) | **Not modelled** — time-boxed upside |
| Grants / concessional refinance | Not modelled in base case; discussed in §6 |

## 3. Scenario 1 — Small retail (residential hybrid)

**Business:** one shop in a district town or Dhaka suburb selling and installing 3–10 kW hybrid systems, with 5–15 kWh LFP batteries.

| Driver | Assumption | Evidence / tag |
|---|---|---|
| Systems per month (steady state) | 8 | ESTIMATED; a good shop with 2 crews |
| Average selling price | Tk 2,20,000 | Deliberately conservative and skewed to 3 kW on-grid in a district town; a 5 kW hybrid mix would be Tk 3.5–4.5 lakh installed. The Tk 2.6–3.6 lakh band is Dhaka 5 kW on-grid — PARTIALLY VERIFIED |
| Cost of goods | Tk 1,58,400 (28% gross margin) | Retail minus installation labour and BOS — ESTIMATED |
| Ramp | 3 months | ESTIMATED |
| Volume growth | 2%/month in Y1; 20%/yr after | ESTIMATED |
| Monthly opex | Tk 2,55,000 (staff 1.0, rent 0.6, vehicles 0.3, marketing 0.4, admin 0.25 lakh) | ESTIMATED |
| Capex | Tk 15 lakh (van, tools, demo stock, shop fit-out) | ESTIMATED |
| Working capital | 30 days | Customers pay on delivery; light WC |
| Debt | None | Founder-funded |

**Year 1 result**

| Line | Tk |
|---|---|
| Revenue | 2,21,68,806 |
| Gross profit (28.0%) | 62,07,266 |
| Operating expenses | 30,60,000 |
| EBITDA (14.2%) | 31,47,266 |
| Depreciation | 3,00,000 |
| Profit before tax | 28,47,266 |
| Tax (25%) | 7,11,816 |
| **Net profit (9.6%)** | **21,35,449** |

**Capital and returns:** total investment Tk 28.12 lakh (capex 15 lakh + working capital 13.1 lakh). Payback **1.1 years**. Three-year cumulative net profit Tk 97.5 lakh (ROI 347%).

**Break-even:** Tk 9.1 lakh revenue per month, or **4.1 systems/month** — about half the planned volume. That is a comfortable buffer, and the main reason this model is attractive.

**Why it works:** 28% gross margin on a small ticket, low fixed cost, no debt, cash-on-delivery. It is a service business with a product attached.

**What kills it:** battery warranty claims, price competition from informal installers, and credit sales. If you extend 6-month instalments without provisioning bad debt, the 9.6% net margin disappears.

## 4. Scenario 2 — Medium installer (C&I EPC)

**Business:** 10–14 staff, 2–3 crews, installing 10–500 kW rooftop systems for factories, clinics, schools and commercial buildings, with a small retail arm.

| Driver | Assumption | Evidence / tag |
|---|---|---|
| kW installed per month | 110 | ESTIMATED; ~1.3 MW/year |
| Average price per kW | Tk 44,000 | 1 MW rooftop Tk 3.5–4.5 crore = Tk 35,000–45,000/kW — PARTIALLY VERIFIED |
| Cost per kW | Tk 35,200 (20% gross margin) | Panels ~55%, inverters ~20%, BOS/labour ~25% — PARTIALLY VERIFIED |
| Ramp | 4 months | ESTIMATED |
| Growth | 2%/month Y1; 25%/yr after | ESTIMATED |
| Monthly opex | Tk 6,50,000 | ESTIMATED |
| Capex | Tk 45 lakh (vehicles, tools, office, testing equipment) | ESTIMATED |
| Working capital | 45 days | Milestone billing, retention, slow payers — VERIFIED as a sector problem |
| Debt | 40% at 12% | Commercial green lending 9–14% — VERIFIED |

**Year 1 result**

| Line | Tk |
|---|---|
| Revenue | 5,83,19,304 |
| Gross profit (18.8%) | 1,09,52,443 |
| Operating expenses | 78,00,000 |
| EBITDA (5.4%) | 31,52,443 |
| Depreciation | 7,50,000 |
| Interest | 4,96,308 |
| Profit before tax | 19,06,135 |
| Tax | 4,76,534 |
| **Net profit (2.5%)** | **14,29,601** |

**Capital and returns:** total investment Tk 1.03 crore (capex Tk 45 lakh + working capital Tk 58.4 lakh), of which debt Tk 41.4 lakh and equity Tk 62 lakh. Payback **just over 3 years**; three-year cumulative net profit Tk 80 lakh (ROI 77%).

**Break-even:** Tk 32.5 lakh revenue/month, or **73.9 kW/month** — 67% of the planned volume. The buffer is much thinner than retail.

**The uncomfortable arithmetic.** At 20% gross margin, every Tk 1 crore of revenue produces Tk 20 lakh of gross profit. Tk 78 lakh of annual opex consumes 39% of that. Depreciation and interest take another 12%. Tax takes a quarter of what is left. **A medium EPC at 20% margin and 13% opex is a 2.5%-net-margin business.** To do better you must either:

- raise gross margin above 22–25% (specialise, bundle O&M, avoid pure price tenders), or
- push opex below 10% of revenue (lean crews, subcontracted installation), or
- grow revenue without adding fixed cost.

**Sensitivity (Year 1 net profit, Tk):**

| Volume ↓ / Price → | −5% | −3% | Base | +3% | +5% |
|---|---|---|---|---|---|
| **−20%** | 0 | 0 | 0 | 8.4 lakh | 15.4 lakh |
| **−10%** | 0 | 0 | 6.1 lakh | 17.9 lakh | 25.8 lakh |
| **Base** | 0 | 1.2 lakh | **14.3 lakh** | 27.4 lakh | 36.2 lakh |
| **+10%** | 0 | 8.1 lakh | 22.5 lakh | 36.9 lakh | 46.6 lakh |
| **+20%** | 4.5 lakh | 15.0 lakh | 30.7 lakh | 46.5 lakh | 57.0 lakh |

A 10% volume shortfall cuts profit by 57%; a 3% price cut cuts it by 92%. **Discounting is the fastest way to destroy this business.** The correct response to a slowdown is to protect price and cut variable cost, not to win work at any margin.

## 5. Scenario 3 — Large distributor / importer

**Business:** container-scale import and wholesale of panels, inverters and batteries to dealers and EPCs; one 40HQ every two months plus inverter/battery lines.

| Driver | Assumption | Evidence / tag |
|---|---|---|
| kW-equivalent sold per month | 383 | ≈ one 40HQ per two months — PARTIALLY VERIFIED |
| Average wholesale price per kW | Tk 29,000 | Landed ~Tk 19.8/W + margin; local wholesale ~Tk 32–36/W — ESTIMATED |
| Cost per kW | Tk 23,200 (20% gross margin) | Landed cost model — ESTIMATED |
| Ramp | 6 months | ESTIMATED |
| Growth | 1.5%/month Y1; 20%/yr after | ESTIMATED |
| Monthly opex | Tk 11,00,000 | ESTIMATED |
| Capex | Tk 80 lakh (warehouse fit-out, vehicles, systems) | ESTIMATED |
| Working capital | 60 days | Stock + dealer credit — ESTIMATED |
| Debt | 50% at 11% | Commercial rate 9–14% — VERIFIED |
| Duty/FX variance | 1.5% of COGS | Post-window duty risk — ESTIMATED |

**Year 1 result**

| Line | Tk |
|---|---|
| Revenue | 11,78,21,856 |
| Gross profit (19.0%) | 2,24,14,220 |
| Operating expenses | 1,32,00,000 |
| EBITDA (7.8%) | 92,14,220 |
| Depreciation | 11,42,857 |
| Interest | 13,02,590 |
| Profit before tax | 67,68,773 |
| Tax | 16,92,193 |
| **Net profit (4.3%)** | **50,76,580** |

**Capital and returns:** total investment Tk 2.37 crore (capex Tk 80 lakh + working capital Tk 1.57 crore), half debt. Payback **2.7 years**; three-year cumulative net profit Tk 2.39 crore (ROI 101%). Year 3 net profit Tk 1.10 crore.

**Break-even:** Tk 55 lakh revenue/month, or **190 kW-equivalent/month** — half the planned volume. The buffer looks comfortable, but it is measured in a business where a single container mispriced or delayed can cost Tk 20–30 lakh.

**Why the margin is thin despite a big markup:** the 20% blended gross margin has to cover 11% opex, 1.3% interest, 1% depreciation and 1.5% duty/FX drag. That leaves ~4% net. The model is deliberately conservative on gross margin; a distributor who buys at the 1% duty rate and sells at local wholesale could earn 25–30% gross and double the net profit. That is the upside case, not the base.

**The capital trap:** Tk 1.59 crore of working capital is tied up in stock and receivables. If dealers pay in 60 days and you pay suppliers on LC at sight, you are financing the channel. At 11% that cost is already in the model; at 14% (unsecured) it rises by ~Tk 4 lakh a year, and at 100% LC margin your cash requirement doubles.

## 6. Financing: the constraint the model cannot solve

The returns above assume you can raise the capital. In Bangladesh:

| Source | Terms | Reality |
|---|---|---|
| Bangladesh Bank refinance (May 2026) | ≤5% borrower rate, ≤Tk 5 crore, 80:20 | Tk 1,000 crore fund; slow, collateral-heavy; rooftop solar got only Tk 0.99 crore in a recent quarter — VERIFIED |
| IDCOL rooftop | 5.0–5.5%, 80:20, ~1 year grace | Programme-based; requires enlistment and bank guarantee — VERIFIED |
| Commercial green loan | 9–14% | Widely available but demands 100% asset collateral — VERIFIED |
| Equity / family | — | The realistic source for a first-time entrant |

**Implication for the model:** the small retail case needs only Tk 28 lakh and can be founder-funded. The medium case needs Tk 1 crore, of which Tk 62 lakh equity — hard for a startup without a balance sheet. The large case needs Tk 1.2 crore equity plus Tk 1.2 crore debt and a bank relationship. **Capital access, not market demand, determines which scenario you can actually attempt.**

## 7. Unit economics you can quote

| Unit | Economics | Tag |
|---|---|---|
| 5 kW residential hybrid, installed | Price Tk 3.5–4.5 lakh; COGS ~Tk 2.5–3.2 lakh; gross profit Tk 0.8–1.3 lakh | ESTIMATED from market bands |
| 100 kW C&I rooftop | Price Tk 44 lakh; COGS ~Tk 35 lakh; gross profit ~Tk 9 lakh; 4–6 weeks installation | ESTIMATED |
| 1 MW C&I rooftop | Price Tk 3.5–4.5 crore; gross profit Tk 50–70 lakh at 15–18% | PARTIALLY VERIFIED (RANCON cost split) |
| 40HQ of 590 W panels | Landed Tk 76 lakh at 13.575% duty; Tk 66 lakh at 1%; resale at Tk 32/W ≈ Tk 1.23 crore | ESTIMATED from landed-cost model |
| Monthly O&M contract, 100 kW | Tk 8,000–15,000/month (cleaning, monitoring, 2 visits) | ESTIMATED; see doc 07 |

## 8. What would break these numbers

| Shock | Effect on medium installer | Effect on large distributor |
|---|---|---|
| 1% duty window expires (Mar 2027) | COGS +1–2% (buys locally) | COGS +Tk 2.6/W, ~Tk 21 lakh per container |
| BDT depreciates 5% | Minor (local costs) | COGS +5%, margin wiped out unless repriced |
| Volume falls 20% | Net profit → zero | Net profit roughly halves |
| Price war (5% discount) | Net profit → zero | Net profit down ~60% |
| Payment delay 90→120 days | Working capital +Tk 12 lakh | Working capital +Tk 50 lakh |
| Load-shedding ends | Residential/backup demand falls | Slower stock turn |

The model's message is not "these businesses are profitable". It is **"these businesses are profitable only inside a narrow band of price, volume and capital cost — and the band is narrower for EPC and distribution than for retail."**

## 9. How to use the model

1. Open `models/solar_financial_model.xlsx`.
2. Replace the yellow driver cells with your own pipeline, quotes and cost structure.
3. Check the **Break-even units** row — if your planned volume is less than 2× break-even, the business has no margin for error.
4. Run the **Sensitivity** grid at your realistic downside, not the upside.
5. Stress the duty regime in `06-pricing-sourcing/models/landed_cost_model.xlsx` before assuming an import margin.

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| MKT-16 | SolQis panel price guide | https://solqis.com/solar-panel-price-bangladesh | 11 Aug 2026 |
| SEG-03 | SolQis battery price guide | https://solqis.com/solar-battery-price-bangladesh | Nov 2026 |
| SEG-04 | Samiul Hasan cost breakdown | https://samiulhasan.com/Rooftop%20Solar%20Bangladesh.html | 6 Sep 2026 |
| SEG-01 | CPD, Industrial Rooftop Solar in RMG | https://cpd.org.bd/resources/2026/08/Industrial-Rooftop-Solar-in-RMG-Sector.pdf | 20 Aug 2026 |
| POL-11 | Bangladesh Bank green refinance review | https://www.bb.org.bd/ | Sep 2026 |
| POL-12 | The Climate Watch, green lending | https://theclimatewatch.com/green-finance-surges-but-renewable-energy-gets-just-7-8-of-bangladeshs-green-lending | 27 Jul 2026 |
| OPP-03 | Textile Today, SME financing constraints | https://www.textiletoday.com.bd/rooftop-solar-potential-rises-but-smes-struggle-to-secure-investment | 8 Dec 2026 |
| IMP-04 | SRO 338/339, 1% duty facility | https://www.nbr.gov.bd/ | 16 Sep 2026 |
| IMP-20 | Bangladesh Bank FX | https://www.bb.org.bd/ | 10 Dec 2026 |
| MKT-09 | SANEM via The Daily Star | https://www.thedailystar.net/business/economy/news/over-95-solar-products-still-imported-4357081 | 9 Dec 2026 |
