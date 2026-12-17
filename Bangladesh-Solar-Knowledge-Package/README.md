# Bangladesh Solar Knowledge Package

A portable, shareable knowledge package for evaluating and planning a **solar business in Bangladesh**.

This package has two parts that are meant to travel together:

1. **`Research/`** — the complete Bangladesh Solar Business Research folder (market, suppliers, products, landed cost, technical, warranty, financial model, risks, strategy, sources).
2. **`SKILL.md`** — a reusable AI-agent skill that tells an agent how to navigate, interpret, cite, and critically use the research.

## What this is for

Use this package to:
- answer Bangladesh solar business questions from evidence;
- explain products/technical topics (panels, inverters, batteries, design, O&M);
- compare national/local/international suppliers;
- evaluate local purchase vs China import;
- discuss pricing, profitability, risk, and go/no-go decisions;
- identify what is verified, what is estimated, and what still needs field verification.

## Package contents

```text
Bangladesh-Solar-Knowledge-Package/
├── SKILL.md          # Portable expert skill (instructions for an AI agent)
├── Research/         # Complete research project (the knowledge source)
├── README.md         # This file
└── INSTALLATION.md   # How to install/use the skill in supported agents
```

## Important: keep both parts together

- **`SKILL.md` without `Research/`** = instructions with no evidence.
- **`Research/` without `SKILL.md`** = evidence, but an agent won't know the project's decision rules.
- For full functionality, download/copy the whole `Bangladesh-Solar-Knowledge-Package/` folder.

## Evidence standard (built into the research)

The research labels claims as:
- **VERIFIED** — confirmed by primary/strong evidence.
- **PARTIALLY VERIFIED** — credible but incomplete confirmation.
- **UNVERIFIED** — lead only; not confirmed.
- **ESTIMATED** — calculated/assumed; method stated.

Desk-research access date: **2026-12-13**. Prices, duties, FX, net-metering rules, and supplier availability change; verify before committing money.

## Where to start (human reading)

- `Research/INDEX.md` — dashboard, key findings, caveats.
- `Research/12-final-strategy/final-feasibility-report.md` — final decision memo (11 questions + recommendation).
- `Research/09-financial-feasibility/financial-feasibility.md` — financial scenarios.
- `Research/06-pricing-sourcing/local-vs-china-import-analysis.md` — local vs China import.
- `Research/00-project/open-questions.md` — what still needs verification.

## Limitations

- This is desk research, not field verification. No phone calls, shop visits, lab tests, or negotiated quotes were performed.
- It is not legal, tax, customs, or engineering advice.
- The financial and landed-cost spreadsheets are decision tools with editable assumptions; they are not forecasts.
- See `Research/13-appendices/limits-and-assumptions.md`.

## Sharing

The whole folder can be zipped and shared via Google Drive. The recipient should unzip and keep the folder structure intact.
