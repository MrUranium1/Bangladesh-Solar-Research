# Calculation Notes

> Access date 2026-12-13. These notes reproduce, by hand, the numbers produced by the two workbooks. If a cell changes, the arithmetic here explains what should move and why.
> Workbooks: [`06-pricing-sourcing/models/landed_cost_model.xlsx`](../06-pricing-sourcing/models/landed_cost_model.xlsx) · [`09-financial-feasibility/models/solar_financial_model.xlsx`](../09-financial-feasibility/models/solar_financial_model.xlsx)

## 1. Landed cost of one 40HQ of panels (13.575% duty)

### 1.1 Inputs

| Input | Value | Source |
|---|---|---|
| FX | Tk 124.74 / USD | Bangladesh Bank, Dec 2026 |
| Module | 590 W, 30 kg | Model input. A 620 W TOPCon module weighs 27–32.4 kg; the Jinko 620 W reference module is 32.4 kg, which would add ~Tk 0.22/W (see §1.3) |
| FOB price | USD 0.115 / W | InfoLink China spot, 9 Dec 2026 |
| Panels per 40HQ | 650 | Packing estimate |
| Ocean freight | USD 4,000 / 40HQ | Forwarder band USD 3,350–6,200 |
| Insurance | 0.30% of CIF × 1.1 | Model assumption |
| Landing charge | 1% of CIF | Customs practice |
| Duty | 13.575% of assessable value | SRO 159, 8 Jun 2026 |
| Port, clearing, C&F | 2% of CIF + 1% of AV + fixed | Model assumption |
| LC cost | 0.5% of FOB | Bank charge |
| Inland Chattogram–Dhaka | USD 1,100 | Model assumption |

### 1.2 Step-by-step

```
FOB per panel       = 590 W × USD 0.115/W            = USD 67.85
FOB total           = 67.85 × 650                    = USD 44,102.50
Freight             =                                   USD 4,000.00
Insurance           = 0.003 × 1.1 × (44,102.50+4,000) = USD   158.74
CIF                 = 44,102.50 + 4,000 + 158.74     = USD 48,261.24
Valuation floor     = 650 × 30 kg × USD 3.0/kg       = USD 58,500.00
Assessable value    = MAX(FOB, floor) + freight
                      + insurance + 1% × CIF
                    = 58,500 + 4,000 + 158.74 + 482.61 = USD 63,141.35
Duty @ 13.575%      = 63,141.35 × 0.13575            = USD  8,571.44
Port/clearing/C&F   = 2% × 48,261.24 + 1% × 63,141.35 + 1,200
                    = 965.22 + 631.41 + 1,200        = USD  2,796.64
LC cost             = 0.5% × 44,102.50               = USD    220.51
Inland              =                                   USD  1,100.00
TOTAL LANDED        =                                   USD 60,949.83
                    = Tk 7,602,881
                    = Tk 11,697 per panel
                    = Tk 19.82 / W
```

**Checks:** total ÷ 650 panels = Tk 11,697; ÷ (650 × 590 W) = Tk 19.82/W. Effective tax+port+LC = (8,571.44 + 2,796.64 + 220.51) ÷ 44,102.50 = **26.28% of FOB**.

### 1.3 The valuation-floor trap

At USD 67.85 invoice and 30 kg, the floor (USD 90/panel) is **32.7% above invoice**. Because the model adds freight, insurance and landing *on top of* the floor, the duty base is USD 63,141 rather than USD 48,744 — duty rises from USD 6,617 to USD 8,571, i.e. **+USD 1,954 of duty, ≈USD 2,098 including the 1% C&F charge (Tk 2.6 lakh) per container**. Customs practice on whether freight is added to a floor-based value should be confirmed with a broker; the model is deliberately conservative.

**Weight matters.** The model uses 30 kg. The 620 W Jinko reference module on its published datasheet weighs **32.4 kg**; at that weight the floor rises from USD 90 to USD 97.2/panel, adding about USD 682 of duty and charges — roughly **Tk 0.22/W** on landed cost (Tk 20.04/W instead of Tk 19.82/W). Confirm the weight of the exact SKU with the supplier; it is a customs input, not a marketing number.

### 1.4 Duty-regime sensitivity (same container)

| Regime | Duty rate | Total landed | Tk/W | Difference vs 1% |
|---|---:|---:|---:|---:|
| SRO 338/339 facility | 1.0% | Tk 6,610,000 | **17.24** | — |
| SRO 159 commercial | 13.575% | Tk 7,602,881 | **19.82** | +Tk 2.58/W (+Tk 9.9 lakh) |
| Pre-Sep-2026 practice | 17.0% | Tk 7,875,000 | **20.53** | +Tk 3.29/W (+Tk 12.6 lakh) |

At Tk 32/W wholesale the gross margin per container is Tk 56.6 lakh at 1% duty and Tk 46.7 lakh at 13.575% — the duty window is worth about **Tk 10 lakh per container**.

### 1.5 Why the per-panel cost explodes at small volumes

Freight and fixed clearing do not scale down. At 8 panels the model charges USD 1,080 freight (air/LCL-equivalent) and USD 150 inland, so logistics alone is USD 154/panel against a USD 67.85 invoice:

```
8 panels  → Tk 64.19/W
35 panels → Tk 25.05/W
150 panels→ Tk 21.67/W
650 panels→ Tk 19.82/W
```

The break-even against a Tk 46.50/W local retail price is around **10–15 panels**; below that, buying locally is cheaper even at retail. This is the single most important sourcing conclusion in the study.

## 2. Financial model arithmetic

### 2.1 Revenue and cost build (month m)

```
units(m)    = target_units × MIN(1, m / ramp_months) × (1 + monthly_growth)^(m−1)
price(m)    = base_price × (1 + annual_price_growth)^((m−1)/12)
revenue(m)  = units(m) × price(m)
COGS(m)     = units(m) × base_cost × (1 + duty_fx_variance) × (1 + cost_inflation)^((m−1)/12)
gross(m)    = revenue(m) − COGS(m)
EBITDA(m)   = gross(m) − opex(m)
PBT(m)      = EBITDA(m) − depreciation(m) − interest(m)
tax(m)      = MAX(0, PBT(m) × 25%)
net(m)      = PBT(m) − tax(m)
```

The exponent `(m−1)/12` converts an annual rate into a monthly compounding factor. An earlier build used `(1+g)^(m−1)`, which compounded an annual price rise twelve times a year and overstated Year-1 revenue by about 18%; it was corrected.

### 2.2 Capital and payback

```
working capital = (Year-1 COGS ÷ 365) × WC days
total investment = capex + working capital
debt             = debt share × total investment
equity           = total investment − debt
interest         = debt × rate            (charged on original principal, no amortisation)
payback          = interpolated from cumulative operating cash flow, net of capex and WC
```

Payback is read from the cumulative cash-flow line, not from `investment ÷ annual cash flow`, because Year 1 is ramped and Year 2–3 grow. The model returns `>3` where cumulative cash is still negative at the end of Year 3.

### 2.3 Worked example — medium installer, Year 1

```
target volume       110 kW/month; ramp 4 months; growth 2%/month
average price       Tk 44,000/kW
average cost        Tk 35,200/kW  (20% gross margin)
opex                Tk 650,000/month
capex               Tk 4,500,000
WC days             45
debt                40% at 12%
```

Result: revenue Tk 5.83 crore; gross profit Tk 1.10 crore (18.8%); EBITDA Tk 31.5 lakh (5.4%); interest Tk 4.96 lakh; PBT Tk 19.1 lakh; tax Tk 4.77 lakh; **net Tk 14.3 lakh (2.5%)**. Break-even is Tk 32.5 lakh revenue/month ÷ Tk 44,000 = **73.9 kW/month**, 67% of plan.

### 2.4 Sensitivity grid

Each cell recomputes Year 1 net profit with volume flexed by the row and price by the column:

```
net = MAX(0, revenue×(1+Δvol)×(1+Δprice)
             − COGS×(1+Δvol)
             − opex − depreciation − interest) × (1 − 25%)
```

The base cell reproduces Tk 14.3 lakh. A −20% volume / −5% price cell floors at zero (tax cannot be negative), which is why the grid shows a block of zeros rather than losses — **the grid understates downside**. Read the zero cells as "loss", and use the full model for the loss magnitude.

## 3. String sizing (from the technical guide)

620 W module: Voc 49.08 V, Vmp 40.74 V, Isc 16.08 A, Voc coefficient −0.25%/°C. Inverter: 1,000 V max, MPPT 150–850 V.

```
Cold Voc at 5 °C  = 49.08 × [1 + (−0.0025)(5−25)] = 51.53 V/module
9 modules         = 463.8 V  < 850 V  ✓
Hot Vmp at 65 °C  = 40.74 × [1 + (−0.0035)(65−25)] = 35.04 V/module
9 modules         = 315.4 V  > 150 V  ✓
String current    = 15.22 A  < 26 A/MPPT ✓
DC:AC             = 18 × 620 W ÷ 10,000 W = 1.12 ✓
```

The same arithmetic at 20 modules and 1,100 V gives 1,030.7 V cold — inside the limit but with only 6% margin. **Never size a string to the limit;** one cold morning or a module with a higher-than-nameplate Voc is enough to trip the inverter.

## 4. Battery sizing

```
E_nominal = daily kWh × autonomy days ÷ (DoD × η_round-trip × η_inverter)
```

For 10 kWh/day, 1 day, 90% DoD, 90% round-trip, 95% inverter: 10 ÷ (0.9 × 0.90 × 0.95) = **13.0 kWh**. Add 10–20% end-of-life margin → **14–16 kWh**. Power check: 5 kW peak ÷ 13 kWh = 0.38C, inside a 0.5C continuous LFP rating.

## 5. O&M pricing

```
10 kW:  6 visits × (1,500 + 800 + 700 + 250) = 19,500
        + monitoring/admin 6,000 = 25,500
        + 20% margin = 30,600/year = 2,550/month = Tk 3,060/kW/year
```

Rounded to **Tk 3,000–4,500/kW/year** for small systems and **Tk 450–700/kW/year** for a 500 kW plant — a 6–7× economy of scale, which is why O&M only becomes a business above roughly 100 kW of managed capacity.

## 6. Rounding and presentation rules

- Currency: Tk, rounded to the nearest taka in tables; percentages to one decimal.
- The words "crore" (10 million) and "lakh" (100,000) are used as in Bangladeshi business practice.
- Model cells carry full precision; documents round. A displayed number may differ from a recomputation in the last digit.
- Every ESTIMATED figure traces to a cited input or a stated assumption. Where an input is a band, the midpoint is used and the band is shown in the source document.
