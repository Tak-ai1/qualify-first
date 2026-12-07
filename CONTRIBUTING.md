# Contributing to qualify-first

Thanks for helping. This project is a skill, so most contributions are **writing**, not code.

## Good first contributions

- A new example qualification for another kind of project (mobile app, data pipeline, CLI,
  infrastructure migration). Keep it fictional and say so at the top.
- A translation of the Ledgerly example.
- A clearer rule, a missing checklist item, a better template.
- A bug report: a case where Claude ignored a rule, with what you asked and what it did.

## Rules for changes to `SKILL.md`

- Keep it short. Every line costs context in every session that loads the skill.
- One rule, one place. Don't repeat a rule in two sections.
- Concrete over vague: "5 to 8 questions" beats "a few questions".
- Keep the IDs and tags stable (`Q1.3`, `D-NN`, `R-NNN`, `ADR-NNN`, `[FACT]`): people search for them.
- If you change behaviour, update `CHANGELOG.md` and the templates.

## Pull requests

1. Fork, branch, change.
2. Try the skill on a real or fictional project with your change, and paste a short excerpt
   of the result in the PR.
3. Open the PR with the template filled in.
