# fullstack-engineering-indian-fintech

A Claude skill for building, reviewing and certifying full-stack lending and fintech software for India: 12 engineering lenses, an India regulatory checklist (RBI, DPDP, CERT-In), and workflows for features, reviews, readiness scorecards and deploys.

Contents of the skill folder:

- `SKILL.md`: the lenses, checklist and workflows. Loaded when the skill is used.
- `references/regulatory.md`: rules with source, effective date, official link and verification tag, plus tables of clocks and start dates (last checked 24 December 2026).
- `references/lending-domain.md`: ledger, interest, days past due, payments, reconciliation, closure, fraud, co-lending, migration and offboarding, with worked cases.

The regulatory checklist is a prompt list, not legal advice. Verify each item against the current circular or Act.

## Install (Claude Code)

```bash
git clone https://github.com/sajjad-yaqub/fullstack-engineering-indian-fintech
cp -r fullstack-engineering-indian-fintech/skills/fullstack-engineering-indian-fintech ~/.claude/skills/
```
