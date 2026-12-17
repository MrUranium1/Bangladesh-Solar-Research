# The local / small-business layer of Bangladesh's solar market

**Scope:** district retailers, Facebook sellers, small installers and upazila-level shops.
**Access date for all sources: 2026-12-13.** Companion data: [`local-sellers-database.csv`](local-sellers-database.csv) (30 entries).

> **Method caveat up front.** Facebook was not fetchable from this environment (a direct fetch of a business page returned an empty response). Most "Facebook-based" entries here were therefore read through **aggregator mirrors** that republish page posts with dates and phone numbers — `engineering10.com`, `businesses10.com`, `findglocal.com`, `glonstruct.com`, `yasteq.com`, `contractors1000.com`, `megabizdir.com`, `autoyas.com`, `zupermar.com`. These mirrors are useful and internally consistent, but they are **not** the page itself. Every entry sourced this way is tagged PARTIALLY VERIFIED and must be phoned. Where a business had its own website (`jbenterprisebd.com`, `smartsolarandpower.com`, `sunripenergy.com`, `noorsolaren.com`, `rangpurengineering.com`, `ipsbazar-bd.com`, `solar.com.bd`, `khulnacityengineering.com`), that site was fetched directly.

---

## 1. How the local layer actually works

The unit of trade is **not "solar". It is "IPS with a solar input."**

Almost every shop in this database sells the same bundle: a hybrid inverter/IPS (0.9–6 kVA), one battery (tubular lead-acid, or increasingly LiFePO4), and 1–6 panels. The customer's problem is load-shedding and bill anxiety, not decarbonisation. Language follows: shops advertise "লোডশেডিং" and "বিদ্যুৎ বিল ৮০% কম" (load-shedding; cut your bill 80%), and the Dhaka Tribune's April 2026 survey of Stadium Market found retailers "reported rising demand for solar panels, batteries, inverters **and battery-operated appliances**" — the appliance tail (fans, LEDs, routers) is part of the sale ([Dhaka Tribune, 16 Apr 2026](https://www.dhakatribune.com/bangladesh/power-energy/407877/solar-battery-powered-products-see-sales-surge)).

Three functional tiers are visible:

| Tier | What they do | Examples in the database | Typical footprint |
|---|---|---|---|
| **A. Dhaka wholesale/import** | Import containers, hold stock, sell to shops nationwide by courier | World Power Engineering, Noor Solar, IPS MART, Akhi Salesbazar, SILBB | Shop 20–50 sq m inside a market building, or a flat + warehouse |
| **B. District retail** | Buy from tier A or a brand distributor, sell packages, install | Roshan Enterprise (Khulna), Cox's Bazar Battery House, Hafiz Power (Cumilla), Jakir Solar (Bogura) | One street-front shop, 2–6 staff |
| **C. Micro-installer** | 1–3 people, no real stock, sells from a Facebook page | Raisa Digital (Daudkandi), Ahbab Green (Nandail), J.K Enterprise (Pekua) | A phone, a motorbike, a supplier relationship |

The important structural fact: **tier B does not need a local distributor.** Courier networks (Sundarban, SA Paribahan, SR Parcel, AJR, Steadfast, Redx, Paperfly — named explicitly by [J.B Enterprise](https://jbenterprisebd.com/about-us/) and others) mean a Khulna or Rangpur shop can restock from Nawabpur in 24–48 hours. Wholesale geography has collapsed; retail geography has not.

---

## 2. Geographic clusters

**Dhaka — three distinct sub-markets, not one.**
1. **Gulistan / Stadium Market + Sundarban Square** — the retail-facing cluster. 900+ shops in Stadium Market overall ([Elite Valley market guide](https://www.elitevaly.com/markets/stadium-market)), with solar a recent overlay on general electronics.
2. **Nababpur Road / Kaptan Bazar complex** — the wholesale core. Shops are numbered by building and floor (Bhaban-1, 2nd floor: #47 SILBB, #127 ASM, #173 A J Solar, #247 Solarwo, #257 Insaf/Masum, #270 Solar BD warehouse). This is where district shops buy. [Jatiyo Arthoniti, 29 Aug 2026](https://jatiyoarthoniti.com/2026/08/30/solar-pnzer-sulk-kmleoo-bajare-barti-dam) confirms the same four markets — Nababpur, Kaptan Bazar, Sundarban Square, Gulistan Stadium — as the retail price reference points.
3. **Mirpur (Kazipara / Mirpur 10 / Mazar Road)** — a smaller "IPS gali" of importer-retailers with online followings (IPS MART, Solar System BD, Sunrip, An-Noor).

**Chattogram — port-adjacent and spread out.** New Market B Block (Giant Electronics), Chawkbazar/Kapasgola (Modern Electric House), Agrabad (SolarStock, Forever Technology), plus upazila satellites in Sitakunda and Satkania. Chattogram shops lean harder into wholesale ("পাইকারি ও খুচরা") than Dhaka retail shops do.

**Khulna — the single tightest geographic strip in the country.** Upper Jessore Road alone holds Em Ismail & Co (Lincoln Tower), Roshan Enterprise (81/1), Labeb Solar & Battery House (35), plus HAMKO's own Khulna office at 171 Jessore Road and a Panna Group service centre at 174/1. A 500-metre walk covers most of the district's supply.

**Secondary towns** each support 1–3 contactable "IPS & Solar" shops, usually at the bus-stand/new-market: Rajshahi (Stadium Super Market), Sylhet (Jail Road, Goalabazar), Bogura (Sariakandi), Cumilla (Tomsombridge Road, Homna, Daudkandi), Rangpur (online-first), Barishal (C&B Road), Mymensingh (Nandail), Cox's Bazar (Main Road, Link Road, Pekua).

---

## 3. Shop economics, as far as they are visible

**Retail prices (asking prices, not transaction prices):**

| Item | Observed price | Source |
|---|---|---|
| 65W complete solar package | BDT 12,000–14,000 | Dhaka Tribune, Apr 2026 |
| 100W package / with ceiling fan | 14,000–16,000 / 17,000–19,000 | Dhaka Tribune, Apr 2026 |
| 150W / 200W package | 20,000–22,000 / 36,000–39,000 | Dhaka Tribune, Apr 2026 |
| 550–625W panel | BDT 13,500–19,500 (Aug 2026), up from ~11,500–17,000 in Apr–May | Jatiyo Arthoniti, Aug 2026 |
| 5 kW inverter | BDT 48,000–77,000 | Jatiyo Arthoniti, Aug 2026 |
| 5.12 kWh lithium battery | BDT 98,000–130,000 | Jatiyo Arthoniti, Aug 2026 |
| 2 kW panel + battery (no fitting) | BDT 74,000 | Rê Power Home, via Jatiyo Arthoniti |
| 900VA / 1250VA solar IPS | BDT 16,000 / 20,000 | Smart Solar & Power site |
| 6.5kW inverter + 5kWh lithium | BDT 205,000 | Smart Solar & Power site |
| 6kW hybrid full package | BDT 290,000 | Smart Solar & Power site |
| Wholesale panel rate (tier A) | BDT 36–44/W; retail 45–55/W | Noor Solar site |
| Small-panel retail (Rajshahi) | BDT 28–30/W | Bikroy listing |
| Teaser pricing | BDT 19.50/W and 23/W claims | ASM, Giant Electronics |

Two things follow. First, **panels are the smallest part of the ticket** — the inverter and battery dominate. Noor Solar's own 36–44/W wholesale guidance against a ~13,600 retail price for a 590W panel (≈23/W) is inconsistent enough that neither figure should be used without a quote. Second, **prices rose into 2026 despite tariff cuts**: the Jatiyo Arthoniti piece documents a battery moving from BDT 18–19k to 23–24k (+28%) in a few months, with traders attributing it to demand rather than duty. That is the clearest evidence that this layer prices on scarcity, not cost-plus.

**Margins.** No shop publishes margins. The only figure encountered is an editorial estimate of **33–56% gross margin** and BDT 44,900–124,000/kW installed pricing for a small installation business ([Ayr ojgar business profile, reviewed 21 Sep 2026](https://ayrojgar.com/bn/businesses/solar-installation-service)) — explicitly flagged on that page as "সম্পাদকীয় অনুমান" (editorial estimate), not observed data. **Treat as ESTIMATED only.** The same source estimates BDT 200,000–1,500,000 monthly working capital and 7–90 day cash cycles, which matches the pattern of shops holding one demo unit and ordering per sale.

**The real economics are installation and after-sales, not box-shifting.** Raisa Digital posts several installs a week, naming every component and the customer's village; Em Ismail & Co posted seven completed sales in six weeks. Neither publishes a product price list. The shops that *do* publish prices (Smart Solar, Rangpur Engineering, Solar BD) are the ones competing online, and they discount heavily against list.

---

## 4. What they stock, and how they source

**BrandStack observed across 30 entries:** panels — Jinko, Longi, Canadian Solar, JA Solar, Lesso, Aiko, Astroenergy, Long Ran, Sunshine, Solarlandgold, DJDC, Genetic, Good Luck; inverters — Growatt, Solis, GoodWe, Deye, Sako, Luminous, Microtek, UTL, Su-Kam, Livguard, Livfast, Smarten, Pixel, SunByte; batteries — Hamko, Rahimafrooz, Navana, Lucas, Rimso, Volvo, Saif Power, Evon, Spark, Hithium, LVTopsun, Zetatech, GenixGreen, Alpha ESS; plus Su-Kam/Luminous portable lithium units.

**Sourcing paths, in order of frequency:**
1. **Dhaka wholesale market** (Nababpur/Kaptan Bazar, Sundarban Square) — the default for tier B.
2. **Brand distributor/dealer network** — HAMKO states 17 own branches and "more than 1200" retailer/dealer entities, with ~40% claimed share of the IPS/solar-battery segment ([HAMKO corporate profile PDF](https://www.hamko.com.bd/assets/pdf/Hamko_corporate_profile.pdf)). Panna Group runs named district service centres (Khulna 174/1 Jessore Rd; Cox's Bazar Railway Station Rd). Rahimafrooz, Walton and Navana run comparable dealer structures.
3. **Direct import** — only a minority, and mostly in Dhaka/Chattogram: World Power Engineering ("সরাসরি চায়না থেকে"), Noor Solar (container-scale, MOQ 31 pcs/pallet), SolarStock (Deye). District shops essentially never import.

Notably, `jbenterprisebd.com`, `smartsolarandpower.com` and `solar.com.bd` all publish **trade licence numbers or founding years**, and Noor Solar publishes `20252617218016419`. This is becoming a normal trust marker on the better-run tier-A sites.

---

## 5. Trust and verification signals (what actually predicts a real business)

Strong signals, in descending order of usefulness:

1. **A shop number inside a named market building** ("Bhaban-1, 2nd floor, Shop 127") — verifiable by walking there, and rarely faked.
2. **A dated install post naming the customer's village/office** — the single best proof of trading; used by Jihad Battery House, Raisa Digital, Ahbab Green, Em Ismail.
3. **Multiple published numbers that repeat consistently across posts** (World Power Engineering, Em Ismail, Hafiz Power).
4. **Third-party review volume** — IPS MART's 87 reviews is an outlier; most shops have 0–4 reviews, so review data is nearly useless as a discriminator here. IPS MART's 3.8/5 is also a warning that volume ≠ satisfaction.
5. **Brand-dealer claims corroborated off-platform** (Cox's Bazar Battery House → Rahimafrooz).
6. **Trade licence number / founding year on an owned domain**.

Weak or negative signals:

- "Authorized dealer" / "importer" stated only on the shop's own page (self-asserted, per project methodology).
- **Login-gated prices** (IPS Bazzar Rangpur) or "inbox for price" (Nirvana Power Tech) — normal for wholesale, but it blocks price discovery and comparison.
- Teaser per-watt prices (BDT 19.50/W, 23/W) that sit far below every other quote — classic loss-leader or small-lot framing.
- Warranty claims that change between posts (Nirvana: "1 year guarantee / 4 year warranty" in one post, "4-year service guarantee" in another).
- Generic stock photography on a site's "our projects" page (Smart Solar uses Unsplash images alongside real project photos).
- Page name ≠ trading name (the "Masum Solar Vision BD" page posts as "ইনসাফ সোলার পাওয়ার মেশিনারি" at shop 257).

---

## 6. How a new entrant could sell to or through this layer

**Route 1 — Supply the Dhaka wholesalers (fastest volume, thinnest margin).** Nababpur/Kaptan Bazar shops already import and already have courier accounts. Competing there means competing on landed cost and credit, against incumbents with 208-like page followings and six-number sales desks. Realistic only with a differentiated SKU (e.g. a LiFePO4 form factor or a warranty they cannot get elsewhere).

**Route 2 — Appoint district dealers (best fit for the evidence).** The district shop's moat is installation, after-sales and local trust — not price. What they lack is (a) reliable lithium supply, (b) warranty backing they can pass to a customer, (c) marketing content. A dealer programme with margin protection, a local RMA address, and ready-made Bangla creative is what Em Ismail, Roshan, Hafiz and Jakir-type shops actually need. HAMKO's 1,200-dealer network shows the model works; the gap is that most district shops still sell lead-acid by default.

**Route 3 — Sell kits to micro-installers.** Tier C (Raisa, Ahbab, J.K) is the fastest-growing and least served: they sell labour and trust, buy components job-by-job, and are price-sensitive but loyal to whoever answers WhatsApp fast. A "1.2kW / 2kW / 3kW kit in a box" with a wiring diagram and a warranty card is a plausible product; note that J.K Enterprise already differentiates on **free site visit + load calculation**, so kit suppliers should supply the sizing tool too.

**Route 4 — Be the upstream for the used/secondary market.** Used and B-grade panels are visibly traded (Bikroy sellers with 8+ year histories; per-watt pricing of BDT 28–30/W), and at least one district shop (Jakir Solar) explicitly buys old batteries. Nobody found is doing certified testing/refurbishing at scale, even though Noor Solar sells battery **testing machines** — a signal that grading capability is scarce.

**Practical entry notes.** Expect to be asked for: a warranty card in Bangla, a local phone number that answers after 8pm, delivery by courier with cash-on-delivery, and credit. Expect the shop to test you with a single unit before committing. Expect the price conversation to be about **battery cycle life and inverter failure rate**, because that is what generates their after-sales cost.

---

## 7. What could NOT be verified

- **Facebook itself.** No page was successfully fetched. Follower counts, page verification badges, comment sentiment and live post recency are all unconfirmed. Every "activity" claim here rests on mirror-post dates, which could lag or omit posts.
- **Whether any phone number is live.** Not one number in the database was called. Numbers are transcribed as published.
- **Actual transaction volumes and revenue.** Install-post counts are a proxy, not a measure. A shop posting daily may be posting stock photos.
- **Real margins.** The 33–56% gross-margin figure is a third-party editorial estimate, not observed.
- **Whether "authorised dealer" / "importer" claims are true.** Only Cox's Bazar Battery House → Rahimafrooz had even partial corroboration. No manufacturer where-to-buy page was checked for these 30 names.
- **Exact shop addresses** for several entries — IPS Bazzar Rangpur, SolarStock, Hriday Electric, Tasfia Solar. Market-level location only.
- **BIN/VAT registration, trade licences** for all but Solar BD and Noor Solar.
- **Price dates.** Several prices are 2024 (Solar & IPS Bazar Rajshahi) or 2020 (IPS MART) and are labelled as such; they must not be used as current.
- **Whether the district layer is growing or consolidating.** No time series exists; the sample is a snapshot of who is visible online, which biases toward shops with a Facebook habit.
- **Cox's Bazar / hill-district resort demand** — asserted by SolQis and consistent with the shop mix, but no transaction data was found.

---

### Source log (all accessed 2026-12-13)

| Source | Used for |
|---|---|
| [Dhaka Tribune, 16 Apr 2026](https://www.dhakatribune.com/bangladesh/power-energy/407877/solar-battery-powered-products-see-sales-surge) | Stadium Market/Gulistan retailer names, package prices, demand shift |
| [Jatiyo Arthoniti, 29 Aug 2026](https://jatiyoarthoniti.com/2026/08/30/solar-pnzer-sulk-kmleoo-bajare-barti-dam) | Component price movement, market list, tariff pass-through failure |
| [Elite Valley — Stadium Market](https://www.elitevaly.com/markets/stadium-market) | Market size, opening hours, broker warning |
| [HAMKO corporate profile](https://www.hamko.com.bd/assets/pdf/Hamko_corporate_profile.pdf) | Branch/dealer network scale, Khulna office |
| [Panna Group service centres](https://www.pannagroupbd.com/support/service-center/) | Khulna and Cox's Bazar service infrastructure |
| [Ayr ojgar installer profile](https://ayrojgar.com/bn/businesses/solar-installation-service) | Editorial margin/capital estimates (ESTIMATED) |
| [Channel 24, 11 Nov 2026](https://www.channel24bd.com/commercial/article/358279/) | SolarStock opening, Deye channel, 10-showroom plan |
| [Noorsolaren.com](https://noorsolaren.com/) · [Solar.com.bd](https://solar.com.bd/about-us/) · [JB Enterprise](https://jbenterprisebd.com/about-us/) · [Smart Solar & Power](https://smartsolarandpower.com/) · [Rangpur Engineering](https://rangpurengineering.com/) · [IPS Bazzar Rangpur](https://ipsbazar-bd.com/) · [Khulna City Engineering](https://khulnacityengineering.com/solar-energy-storage/) | Own-site contacts, price lists, trade licences |
| Aggregator mirrors (engineering10, businesses10, findglocal, glonstruct, yasteq, contractors1000, megabizdir, autoyas) | Republished Facebook posts with dates and phone numbers — see per-row `contact_source` |
