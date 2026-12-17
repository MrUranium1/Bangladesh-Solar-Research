# Installation & Use

This package is designed to be portable. **Do not hardcode paths.** The skill locates knowledge by looking for the `Research/` folder next to `SKILL.md`.

## What to copy

Copy the entire folder:

```text
Bangladesh-Solar-Knowledge-Package/
├── SKILL.md
├── Research/
├── README.md
└── INSTALLATION.md
```

Both `SKILL.md` and `Research/` must be present.

## Option A — OpenCode / Codex-style agent skills (recommended)

Many agent systems load skills from a folder containing `SKILL.md`.

1. Copy the whole `Bangladesh-Solar-Knowledge-Package/` folder into your skills directory and rename the folder to the skill name, e.g.:

   - Personal (OpenCode): `~/.config/opencode/skills/bangladesh-solar-business-expert/`
   - Or: `~/.agents/skills/bangladesh-solar-business-expert/`
   - Project-local: `.opencode/skills/bangladesh-solar-business-expert/` (inside the project you want it available in)

2. The final structure should look like:

   ```text
   bangladesh-solar-business-expert/
   ├── SKILL.md
   ├── Research/
   ├── README.md
   └── INSTALLATION.md
   ```

3. Restart/reload the agent if required. Ask a question like:
   - "Using the Bangladesh solar business expert skill, should we source panels locally or import from China?"

The agent should load `SKILL.md` and read files from `Research/`.

## Option B — Cursor / other SKILL.md-compatible agents

1. Place the package folder where your agent discovers skills (commonly a `skills/` directory).
2. Ensure the folder name is clear (e.g. `bangladesh-solar-business-expert`) and contains `SKILL.md`.
3. Keep `Research/` beside `SKILL.md`.
4. If your agent requires a specific skills path, use that path — the package contents stay the same.

## Option C — No skill system (manual / any chat agent)

You can still use the package without installing a skill:

1. Upload or point the agent to the `Bangladesh-Solar-Knowledge-Package/` folder.
2. Tell it: "Read `SKILL.md`, then answer using only evidence from `Research/`. Cite research files and original sources. Distinguish VERIFIED / PARTIALLY VERIFIED / UNVERIFIED / ESTIMATED."
3. Start with `Research/INDEX.md`.

## How to ask good questions

Be specific about the decision:
- "We have Tk 30 lakh. Based on the research, which entry model fits and what are the risks?"
- "Compare Deye vs Huawei for a 10 kW rooftop in Chattogram; use the research and note warranty/support gaps."
- "What is the landed cost risk for importing one 40HQ of panels now? Which assumptions matter?"
- "What evidence is missing before we sign a distributor agreement?"

## Updating the research

- The skill reads the `Research/` folder as-is. Updating/replacing files in `Research/` updates the knowledge.
- Do not overwrite original research casually; keep access dates and evidence tags.
- When a number changes (duty, FX, price, supplier status), update the relevant file and note the date/source.

## Troubleshooting

- **Agent can't find files:** confirm `Research/` is in the same folder as `SKILL.md`.
- **Agent gives generic answers:** instruct it to "use the Bangladesh solar business expert skill" and cite `Research/` files.
- **Old price/policy answers:** the desk baseline is 2026-12-13; ask the agent to flag freshness and list what to re-verify.
- **Missing answer:** check `Research/00-project/open-questions.md` and `Research/10-field-research/field-research-plan.md`.
