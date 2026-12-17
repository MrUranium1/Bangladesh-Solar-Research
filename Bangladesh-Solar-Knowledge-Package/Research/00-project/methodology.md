# Methodology & Confidence Scale

## Objective

Produce a defensible, source-linked feasibility assessment for a solar business in Bangladesh, usable by an investor to decide whether to fund a pilot, and by an operator to execute it.

## Research design

1. **Desk research first.** Official statistics (SREDA, BPDB, IDCOL, NBR, Bangladesh Bank, BBS), manufacturer sites, distributor sites, industry bodies (BSREA), trade press (pv magazine, PV Tech, BloombergNEF/Ember summaries), and marketplace data (Bikroy, Alibaba, Made-in-China) for price triangulation.
2. **Triangulation.** Any figure that drives a financial conclusion (module price, duty rate, retail price, FX) is checked against at least two independent sources where possible. Conflicts are reported, not averaged silently.
3. **Do not launder marketing.** "World's #1", "Tier 1" and "authorized distributor" claims are attributed to the claimant, not stated as fact, unless confirmed by the manufacturer or a third party (e.g., Wood Mackenzie/BNEF tiering lists).
4. **Calculation transparency.** Landed costs and financial scenarios live in spreadsheets with formulas, not prose conclusions. Inputs are separated from outputs. Every assumption has a named cell and a note.
5. **Dated evidence.** Every price/claim carries an access date. Where a source is a news article, the publication date is recorded too.
6. **Explicit gaps.** Missing information is listed, never filled with plausible guesses.

## Confidence tags

| Tag | Test |
|---|---|
| **VERIFIED** | Primary official source (manufacturer/datacenter/government) OR ≥2 independent credible sources agree |
| **PARTIALLY VERIFIED** | One credible source only, or a secondary summary of a primary source not directly accessible |
| **UNVERIFIED** | Encountered in a listing/social post/aggregator; not independently confirmed. Lead only. |
| **ESTIMATED** | Analyst-derived number (calculation, benchmark, or assumption). Formula/assumption stated. |

For company contacts, tag reflects whether the number/address appears on the company's own site (VERIFIED-ish) vs. a directory/social page (PARTIALLY VERIFIED) vs. uncorroborated (UNVERIFIED).

## Currency & dates

- Local currency: Bangladeshi Taka (BDT, ৳). Reporting currency for comparisons: USD.
- FX assumption used in models: see `09-financial-feasibility/models/solar_financial_model.xlsx` → `Inputs!FX_BDT_USD`. The rate used is stated next to the result; do not assume it.
- Access date for this research round: **2026-12-13**. Where a live quote could not be re-accessed, the original date is kept.

## Known methodological limits

- No paid databases (BloombergNEF, Wood Mackenzie, InfoLink full reports) were accessed; only their public summaries/press releases.
- Bangladesh company websites are often stale; a live phone number may still be disconnected. Verification requires calls.
- Alibaba/Made-in-China prices are indicative and often exclude freight, tax and certification costs.
- Duty/VAT and regulatory treatment must be confirmed with an actual customs broker for the specific HS code and importer status; rules changed multiple times in 2024–2026.
- No in-country fieldwork was possible in this phase; `10-field-research/` is a ready-to-execute plan, not completed interviews.

## Reproducibility

Research log (`research-log.md`) records queries and sources in order. Source register (`source-register.csv`) is the canonical URL list. Data CSVs are plain UTF-8.
