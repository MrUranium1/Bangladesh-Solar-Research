# Supplier and Product Verification Checklist

> Access date 2026-12-13. This is the procedure to run **before** a purchase order, LC or advance payment. It converts the desk findings in `02-`, `03-` and `04-` into a repeatable gate.
> Nothing here is a substitute for a site visit and a written contract.

## 1. The five-minute desk check

Run these before you call anyone.

| Check | Where | Pass looks like | Red flag |
|---|---|---|---|
| Is the model on SREDA's net-metering list? | `nsrra.sreda.gov.bd` module / inverter registers | Exact model number found, brand spelled the same | Brand listed, model not; "equivalent model" explanation |
| Does the company exist as a legal entity? | RJSC search, trade licence, TIN/BIN | Registration matches the name on the quote and the bank account | Quote from one entity, invoice from another |
| Is the domain older than the company's claim? | WHOIS, archive.org | Site history consistent with the story | Domain registered 3 months ago; no archive |
| Does the manufacturer name the distributor? | Manufacturer's own "where to buy" / partner page | Named, with address | Distributor claims "authorised" but manufacturer page does not list it |
| Is the price plausible? | Landed-cost model + local price bands | Within Tk 27–50/W retail, Tk 32–36/W wholesale | 30% below market, "limited offer", cash only |

## 2. Documents to demand from a distributor

Ask for all of these in one email. A serious distributor sends most of them within a day; a trader sends excuses.

1. **Trade licence** and **BIN/VAT certificate** (numbers visible; you can verify the BIN).
2. **Import registration certificate (IRC)** if they claim to import.
3. **Manufacturer authorisation letter** for the current year, naming the territory and the product line.
4. **IEC 61215 / 61730 certificate** naming the **exact model and factory** — not a generic brand certificate.
5. **SREDA approval number** for the model.
6. **Datasheet** with Voc, Isc, temperature coefficients, dimensions, weight, NMOT/NOCT.
7. **Flash-test report** or EL images for the actual batch, for orders above one pallet.
8. **Warranty document** naming the **Bangladesh entity** that will honour it, the RMA address, who pays freight, and the turnaround commitment.
9. **Bank account details** on company letterhead, confirmed by a phone call to a number you found independently.
10. **Reference customers** you can call (two commercial, one residential).

## 3. Verifying a panel

| Attribute | How to check | Accept | Reject |
|---|---|---|---|
| Wattage | Flash-test report; on-site I-V curve and irradiance reading | Within ±3% of nameplate at STC-corrected conditions | 5%+ below nameplate; no flash report |
| Model identity | Label serial vs packing list vs certificate | Same model and serial range | Label reprinted, serial range not on packing list |
| Certificate | IEC certificate PDF; verify issuer and model | Model and factory named; certificate in date | "Certificate pending"; brand-only certificate |
| Bifaciality | Datasheet, rear-side measurement | 70–80% for TOPCon | Claim of 95%+ at this price |
| Mechanical | Frame, glass, junction box, connector brand | Anodised frame, IP68 box, genuine MC4/Stäubli | Silicone-sealed box, unbranded connectors |
| EL image | Request for large orders | Uniform cells, no cracks | Cracks, dark cells, mismatched cells |

**Counterfeit pattern seen in Bangladesh (TBS 2022 investigation):** relabelled wattage, undersized DC cable, mislabelled MPPT controllers. The pattern repeats because the buyer cannot test. **Test on arrival.**

## 4. Verifying an inverter

- Model on the SREDA single-phase or three-phase list.
- IEC 62109-1/-2, IEC 61727 or IEEE 1547:2018, IEC 62116 test reports — not just "compliant".
- AC kW rating **at 45 °C**, not only at 25 °C.
- MPPT window and max current per MPPT printed on the datasheet; compare with your string design.
- Battery communication protocol (CAN/RS485) and a compatibility list naming your battery model.
- Firmware version and an update path; local logging so a cloud outage does not blind you.
- A named Bangladesh service partner with a phone number, and a spare-unit commitment.

## 5. Verifying a battery

- Chemistry is LFP, cell maker named (EVE, CATL, BYD, REPT…), not "lithium-ion".
- IEC 62619 and IEC 63056 evidence; IEC 61427-1 if off-grid.
- **Usable** kWh after DoD, and the cycle count at that DoD and temperature.
- Energy-throughput warranty (MWh) in addition to years.
- BMS functions, CAN/RS485 protocol, closed-loop tested with the inverter you will sell.
- Capacity test on arrival: charge/discharge at 0.5C, record kWh in and out. A pack delivering <95% of nameplate is a DOA claim, not a "calibration" issue.
- Serial numbers recorded and registered with the importer.

## 6. Payment and LC discipline

| Order size | Method | Why |
|---|---|---|
| Sample / first pallet | LC at sight, or 30% T/T against a proforma with a named beneficiary | Limits advance-payment loss |
| Container | Irrevocable LC at sight, documents against acceptance | Bank checks documents; you keep leverage |
| Repeat container | LC or CAD after a clean history | Never T/T 100% in advance to a new supplier |
| Local purchase | Cash on delivery, or 15–30 days after a clean first order | Keeps working capital |

**Beneficiary check:** the bank account name must match the manufacturer's legal name on the contract and the IEC certificate. Fraud in this market often uses a *correct-looking* proforma with a *different* beneficiary account. Call the manufacturer's published number to confirm.

## 7. Red-flag list

Stop and escalate if any of these appear:

- Price 25–30% below the market band for a "Tier-1" brand.
- Refusal to name the exact model, or "same as Jinko/LONGi".
- Certificate that names the brand but not the model or factory.
- No SREDA listing, with an offer to "manage" the approval.
- Insistence on cash or personal account.
- No physical stock and no warehouse address you can visit.
- Warranty in a foreign name with no Bangladesh address.
- Pressure to decide today, or a price "valid only until tomorrow".
- A proforma whose bank details differ from the company name.
- A seller who cannot explain who will service the product in year 3.

## 8. Record sheet (copy per supplier)

| Field | Entry |
|---|---|
| Date / researcher | |
| Company / brand / model | |
| Legal entity + BIN | |
| Manufacturer authorisation (Y/N, dated) | |
| IEC certificate (model named? Y/N) | |
| SREDA approval number | |
| Price @10 / @50 / @200 | |
| Stock on hand / lead time | |
| Warranty terms + who honours | |
| Payment terms demanded | |
| Reference customer called (Y/N) | |
| Decision | APPROVED / HOLD / REJECT |
| Reason | |

## 9. Where this fits

- Run this checklist in **week 1–2** of the field plan (`10-field-research/field-research-plan.md`).
- Feed approved suppliers into `02-national-companies/company-database.csv` with the evidence attached.
- Feed approved prices into the Inputs sheet of `06-pricing-sourcing/models/landed_cost_model.xlsx` and the drivers of `09-financial-feasibility/models/solar_financial_model.xlsx`.
- A supplier that fails this checklist is not a cheaper option; it is an unquantified liability.
