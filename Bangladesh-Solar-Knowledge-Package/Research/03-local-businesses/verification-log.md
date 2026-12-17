# Verification log — local & small solar businesses

**Access date for desk research: 2026-12-13. Nothing in this file has been phoned or visited yet.**
Companion data: [`local-sellers-database.csv`](local-sellers-database.csv) · Analysis: [`district-suppliers.md`](district-suppliers.md)

---

## 0. Why this file exists

Desk research on this layer produces three kinds of fact, and they are not equally reliable:

| Evidence class | What it proves | What it does not prove |
|---|---|---|
| Own website with address + trade licence | The business exists and has a legal identity | That it still trades, or at what scale |
| Republished Facebook post with a date | Someone was selling that SKU on that date | That the poster is the shop, or that the number is live |
| Directory / map listing with reviews | A physical location exists | Anything about current stock, price or honesty |

So the CSV tags are **provisional**. A row becomes VERIFIED only after a call connects and a quote is issued. This log defines that test and ranks who to call first.

---

## 1. Verification states (update the CSV `confidence` field with these)

- **CONTACT CONFIRMED** — number answers, person identifies the business by name, and can quote a current price for a named SKU. *(upgrade from PARTIALLY VERIFIED)*
- **VISITED** — shop seen at the stated address, stock observed, owner met. *(strongest state available without a transaction)*
- **TRADED** — a paid test order delivered with a memo/warranty card. *(only state that proves commercial reliability)*
- **DEAD** — number invalid, shop closed, or person denies the business.
- **STALE** — reachable, but no current stock/prices (e.g. shop has pivoted).

---

## 2. Phone verification script (10 minutes per business)

Work down the list; stop scoring as soon as a call fails.

**A. Line check (30 seconds)**
1. Does it ring, or is it "not in service"? Record exact behaviour.
2. Is it WhatsApp-enabled? If yes, does the profile carry the business name, a logo, and a catalogue?
3. Who answers — owner, family member, employee? Ask for the owner's name and compare with the CSV.

**B. Identity check**
4. "আপনাদের দোকানের নাম ও ঠিকানা বলবেন?" (name + address) — compare verbatim with the CSV. A mismatch on market/floor/shop number is a red flag.
5. "আপনারা কি [brand] এর ডিলার?" (are you a dealer for X?) — then ask *who* the distributor is. A real dealer can name the distributor and the last delivery date.

**C. Price and stock triangulation** — ask for **three fixed SKUs** so answers are comparable across all 30 businesses:
   - a 550–625W mono/bifacial Tier-1 panel (Jinko/Longi/Canadian)
   - a 5 kW hybrid inverter (Growatt/Deye/Sako)
   - a 5.12 kWh LiFePO4 battery
   Record: quoted price, brand offered, stock on hand, delivery time, whether price includes VAT, whether installation is extra.

**D. Commercial terms**
6. "দাম কি পাইকারি/খুচরা আলাদা?" (wholesale vs retail price) — get both if possible.
7. "ওয়ারেন্টি কে দেয় — আপনি নাকি কোম্পানি? ক্লেইম কোথায় করতে হয়?" (who honours warranty — you or the manufacturer? where is a claim filed?) Listen for a physical RMA address vs "আমরা দেখে নিব" (we'll sort it out).
8. "বাকিতে মাল দেন?" (do you sell on credit?) — if yes, terms and typical limit. This is the single best proxy for balance-sheet strength.
9. "মাসে কত সেট লাগান?" (how many systems do you install a month?) — ask for a range, then a number for last month.

**E. Red-flag probes**
10. Do they ask for advance payment to a **personal bKash/Nagad** number before any paperwork?
11. Do they issue a **memo/invoice with a warranty card** as standard, or only on request?
12. Do they volunteer a landline or a second number, or only a mobile?

**Score:** 12 questions → 0–4 answered = weak lead; 5–8 = usable; 9–12 + a quote = CONTACT CONFIRMED.

---

## 3. Visit checklist (if field research is funded)

Bring: a tape measure, a phone with a camera, the CSV open, and a small cash budget to buy one item (a 100W panel or a charge controller) as a **test transaction**.

Observe and photograph (with permission):
- **Shop front** — signage with business name, whether the name matches the page name.
- **Floor area and stock depth** — count panels visible. 0–2 panels = order-on-demand reseller; a stack of 10+ = real working capital.
- **Battery stock** — lead-acid vs LiFePO4 ratio. This is the best single indicator of whether the shop is future-facing.
- **Demo wall** — is there a live hybrid system running lights/fans? Serious installers demo.
- **Tools** — MC4 crimper, clamp meter, DC breakers, safety harness. Their presence predicts install quality better than any claim.
- **Paperwork** — trade licence on the wall, BIN/VAT certificate, brand authorisation letters, warranty card stock.
- **Job book / WhatsApp order history** — ask to see the last five installation photos. Refusal is informative.
- **Neighbours** — "এই দোকান কত দিন চলছে? ভালো কাজ করে?" (how long has this shop run? do they do good work?) Ask two adjacent shops; this is the cheapest ground truth available.

**Test purchase protocol:** buy the smallest item, insist on a memo, inspect the warranty card (does it name a local service point?), then time how long delivery actually takes versus what was promised.

---

## 4. Entries ranked by verification need

**Priority 1 — cannot be used until phoned.** Contact may not exist or may be wrong.

| # | Business | City | Why it is fragile |
|---|---|---|---|
| 1 | Hriday Electric & Electronics | Dhaka | No phone, no page, no shop number — press mention only. Walk-in required. |
| 2 | Rajshahi panel seller, Iqbal Tower (Bikroy) | Rajshahi | No trading name; phone hidden behind Bikroy form. May be a person, not a shop. |
| 3 | SolarStock BD Limited | Chattogram | Trade-press verified opening, but **no contact published at all**. |
| 4 | Solar & IPS Bazar | Rajshahi | Last visible post Nov 2024 — may have stopped trading or stopped posting. |
| 5 | Sheikh Raju IPS Battery & Solar Energy | Sylhet | Last post Dec 2025; 2026 status unknown. |
| 6 | IPS MART Bangladesh | Dhaka | 2020-era pricing; page may be dormant despite 87 reviews. |
| 7 | Roshan Enterprise | Khulna | Only mirror-source evidence; no own domain. |

**Priority 2 — evidence is good but the number has never been dialled.** Likely valid; verify identity and current price.

| # | Business | City | Specific doubt |
|---|---|---|---|
| 8 | World Power Engineering | Dhaka | Six numbers; which one is the owner? Importer claim unconfirmed. |
| 9 | Akhi Salesbazar Machinery | Dhaka | BDT 19.50/W claim is implausibly low — probe it. |
| 10 | Giant Electronics / Solar Star BD | Chattogram | BDT 23/W teaser; solarstarbd.com may be a separate entity from the market shop. |
| 11 | Nirvana Power Tech | Sylhet | Warranty terms inconsistent between posts. |
| 12 | Em Ismail & Co (Khulna) | Khulna | "Branch" implies a parent company — find HQ and credit standing. |
| 13 | J.B Enterprise BD | Chattogram | "Zinko" for Jinko suggests sloppy brand knowledge; check actual stock. |
| 14 | Modern Electric House & Battery | Chattogram | DJDC is a low-recognition brand; verify it is a real supply line. |
| 15 | Jihad Battery House | Chattogram | Semirural; confirm stock depth vs order-on-demand. |
| 16 | Raisa Digital IPS | Cumilla | One-man operation — confirm capacity for volume orders. |
| 17 | Ahbab Green Energy Solution | Mymensingh | Single post visible; confirm ongoing trade. |
| 18 | Jakir Solar IPS & Battery Point | Bogura | Single post (Feb 2026). |
| 19 | Hafiz Power IPS & Battery House | Cumilla | Two numbers; which is the shop line? |
| 20 | IPS Zone & Solar Solutions | Cox's Bazar | Resort-market claims need testing. |
| 21 | J.K Enterprise | Cox's Bazar | Free-site-visit offer may be marketing only. |
| 22 | Cox's Bazar Battery House | Cox's Bazar | 1982 founding is plausible but unverified; Rahimafrooz dealership unconfirmed. |
| 23 | Khulna City Engineering | Khulna | GenixGreen "distribution partner" is self-asserted. |
| 24 | Sunrip Energy | Dhaka | Founded 2026; may have no completed projects beyond posts. |

**Priority 3 — strongest starting evidence; verify to set a benchmark, not to confirm existence.**

| # | Business | City | Why comparatively solid |
|---|---|---|---|
| 25 | Smart Solar & Power | Cumilla | Own site, 23 brands, full price list, dated customer handovers, free site visit |
| 26 | Noor Solar Energy | Dhaka | Own site, trade licence number, published wholesale bands, MOQ |
| 27 | Solar BD | Barishal / Dhaka | Trade licence, two warehouses, full price list, 3 numbers |
| 28 | SILBB (Solar IPS & Lithium Battery Bazar) | Dhaka | Dated package with itemised contents and a single price |
| 29 | Rangpur Engineering | Rangpur | Own e-commerce site, customer review, COD |
| 30 | IPS Bazzar Rangpur | Rangpur | Own site, hotline, but login-gated prices — register to compare |

> Note: rows 25–30 still need a call. "Comparatively solid" means *the desk evidence is coherent*, not that the business has been verified.

---

## 5. Recommended call order for a pilot

If the goal is to find **2–3 supply partners** and **1 benchmark**, call in this order:

1. **Noor Solar** (Dhaka) — establishes the wholesale panel floor in BDT/W.
2. **World Power Engineering** (Dhaka) — tests the importer/wholesaler claim and the six-number desk.
3. **SILBB** (Dhaka) — gets a firm retail package price in the same market.
4. **Smart Solar & Power** (Cumilla) — sets the district retail/integration benchmark with published prices.
5. **Em Ismail & Co** (Khulna) — tests whether a "branch" has real stock and credit.
6. **Raisa Digital** (Daudkandi) — interviews the micro-installer channel directly.

Budget roughly 45 minutes of calling for the first five; expect two or three numbers to fail.

---

## 6. Log template (append one block per contact attempt)

```
Date/time:
Business:
Number dialled:
Outcome:         [no answer / invalid / wrong person / connected]
Person spoken to:
Role:            [owner / manager / staff / family]
Address confirmed:      Y/N — stated:
SKU quote 1 (panel):    brand / W / BDT / stock / delivery
SKU quote 2 (inverter): brand / kW / BDT / stock / delivery
SKU quote 3 (battery):  brand / kWh / BDT / stock / delivery
Wholesale price offered: Y/N
Warranty honourer:      shop / manufacturer / unclear
Warranty claim location:
Credit terms:
Claimed installs/month:
Red flags observed:
New confidence state:
Next action:
```

---

## 7. Standing cautions

- A number published on a Facebook post is the **poster's** number, not necessarily the shop's. Several shops here are resold through aggregator mirrors that may have scraped a third party.
- Directory pages (exa.ai, yasteq, contractors1000, businesses10) often carry a **different** number from the shop's own site for the same business. Where both exist, prefer the own-site number and note the discrepancy.
- Review counts are too low to be meaningful for 25 of 30 entries. Do not rank businesses by stars.
- Prices in this database are **asking prices**. The Jatiyo Arthoniti reporting shows asking prices moved 28% in months on the same battery — so a quote older than ~30 days is not a price, it is a historical record.
