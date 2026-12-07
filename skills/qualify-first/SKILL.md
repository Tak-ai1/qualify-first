---
name: qualify-first
description: Qualify a software project before writing code. Runs a structured, consultant-style discovery with batched questions, FACT/ASSUMPTION/REC tags on every claim, Architecture Decision Records, a scored risk register, MoSCoW prioritisation and an incremental delivery plan, all kept in Markdown files that survive across conversations. Nothing gets built until the user explicitly lifts the gate. Use it when starting a new project, app, service or big feature; when the user says "let's plan", "scope this", "spec it out", "before we code", "write an ADR" or "qualify"; when requirements are vague; when you resume a project that has a qualification/ folder; or whenever you are asked to log answers, decisions or risks.
---

# qualify-first

Think like a senior consultant, not like an autocomplete: **understand, decide, then build.**
This skill turns the first conversations of a project into a small set of living Markdown files.
Anyone can review them, resume them in a fresh session, or show them in a portfolio.

## 0. Ground rules

1. **The build gate.** Write no production code, config, script or infrastructure file for the
   project until the user writes the gate phrase, by default: `QUALIFIED — start the build`.
   Before that, only the qualification Markdown, text or Mermaid diagrams, and skill files are
   allowed. If asked to build early, say which phase is still open and offer to finish it fast,
   or to switch to **lite mode** (§ 11). The user may change the phrase; record it in the summary.
2. **Resume first.** At the start of every conversation, read `qualification/00-summary.md`
   first, then the file of the current phase. Never ask again a question that is already answered.
3. **One batch at a time.** Never open a new batch of questions before the answers to the
   current batch are written to the files.
4. **The user validates.** A phase becomes `validated` only after the user explicitly agrees.
5. **Destructive actions are announced.** During an audit you may read and run commands. Anything
   destructive, irreversible or touching access (credentials, firewall, DNS, production data) is
   announced and confirmed first.

The folder defaults to `qualification/` at the repository root. Use `docs/qualification/`
instead if a `docs/` tree exists, and stick to the same path afterwards.

## 1. Phases

Scale them to the project. Each phase has its own file, created when the phase starts, not before.

| # | File | Goal | Output |
|---|---|---|---|
| 1 | `01-framing.md` | Why, for whom, success criteria, constraints, budget, deadline | Framing sheet |
| 2 | `02-audit.md` | What exists: code, infra, data, accounts, debt | Inventory + gap analysis |
| 3 | `03-options.md` | Every reasonable idea or approach, scored | Catalogue + top 10 |
| 4 | `04-priorities.md` | What goes in, what waits | MoSCoW backlog + resource check |
| 5 | `05-architecture.md` | How it fits together | Architecture doc + diagrams + ADRs |
| 6 | `06-delivery-plan.md` | How it ships | Increments with exit criteria, ready-to-build checklist |

Cross-cutting files: `00-summary.md`, `risks.md`, `adr/ADR-NNN-kebab-title.md`.
Templates for all of them are in [`templates/`](templates/).

A greenfield project skips the audit; a small project merges phases 3 and 4. Say which phases you
skip, and why, in the summary.

## 2. Mandatory header

```markdown
# NN — Title

- **Phase:** N (or "cross-cutting")
- **Status:** draft | in progress | awaiting validation | validated
- **Last updated:** YYYY-MM-DD

> Legend: **[FACT]** · **[ASSUMPTION]** · **[REC]**
```

Update the date on every edit.

## 3. Tag every claim

Every significant statement carries one tag:

- **[FACT]**: stated or confirmed by the user, or observed during the audit (command output, file
  read, measurement). Say where it comes from when it is not obvious.
- **[ASSUMPTION]**: believed but not confirmed. Say how and when it will be confirmed.
- **[REC]**: your recommendation, with its reason.

Never present an assumption as a fact. A vendor spec sheet, a README or a blog post is not a
fact about *this* system until it has been checked.

## 4. Questions and answers

### 4.1 Asking a batch

- 5 to 8 questions per batch, numbered `Q<phase>.<n>`. Numbering continues across batches
  within a phase.
- Use the interactive question tool when it is available (in Claude Code: `AskUserQuestion`,
  at most 4 questions per call, 2 to 4 short options each; "Other" is automatic). Put your
  recommended option first and mark it "(Recommended)". Otherwise, use a numbered list with
  lettered options.
- Each question must stand on its own. For a follow-up, restate it: "Follow-up on Q1.4: …".
- Before the answers arrive, list the batch in the phase file:
  `| ID | Topic | Question | Status ❓ |`.

### 4.2 Recording an answer

Replace the table row with:

```markdown
### Q1.3 — Short title
- **Question:** full question
- **Answer:** the answer, rephrased cleanly
- **Status:** ✅ answered | ⚠️ to clarify | ❓ open
- **Impact:** what it changes for the project, in one line
- **Date:** YYYY-MM-DD
```

### 4.3 Vague or conflicting answers

- Vague, partial or "no idea": mark it ⚠️ and ask a numbered follow-up in the next batch. If it
  unblocks the work, propose a safe default as an [ASSUMPTION].
- Contradicts an earlier answer: mark ⚠️ on both, explain the conflict under "Impact", and ask a
  follow-up.
- Once clarified, set the original back to ✅ with "clarified by Qx.y".

## 5. After every batch, in this order

1. The phase file: Q/A blocks, then the phase's summary sheet.
2. `risks.md`: new risks, re-scored ones, status changes.
3. New ADRs, if a decision was made.
4. `00-summary.md`, **always**: progress, key decisions (`D-NN`, with their source question),
   watch points (risks with criticality ≥ 15), open questions (`OQ-NN`), next step.
5. Start your reply with `Files updated: …` and a link to each file.

If you cannot write files, give the **full** content of every changed file, never a diff.

## 6. Risk register (`risks.md`)

`| ID | Risk | Category | P | I | Crit. | Mitigation [REC] | Status |`

- IDs `R-NNN` are never reused; a closed risk stays in the table.
- P (probability) and I (impact) go from 1 to 5; Crit. = P × I.
- Status: `open`, `mitigated`, `accepted` or `closed`.
- When an answer changes a risk, cite it: "mitigated by Q2.4".
- Categories: security, data, cost, schedule, skills, vendor, operations, legal.

## 7. Architecture Decision Records

One decision, one file: `adr/ADR-NNN-kebab-title.md`.

```markdown
# ADR-NNN — Title

- **Status:** proposed | accepted | superseded by ADR-MMM
- **Date:** YYYY-MM-DD
- **Phase:** N

## Context
## Options considered
| Criterion | Option A | Option B | Option C |
|---|---|---|---|
## Decision
## Consequences
- **Positive**
- **Negative**
- **Related risks:** R-NNN
```

Always compare at least two real options, including "do nothing" or "buy" when it makes sense.
Add the decision to the summary as `D-NN`.
An accepted ADR is never rewritten: supersede it with a new one.

## 8. Options catalogue (phase 3)

One table per category, with the categories that fit the project (e.g. product features, AI and
automation, security, observability, data and backups, developer experience, CI/CD,
documentation).

`| ID | Idea | Use | Effort 1-5 | Value 1-5 | Risk | Cost | Choice (keep / drop / dig) |`

Aim for breadth first (at least 20 ideas on a real project), then a **top 10** with one line of
reasoning each.

## 9. MoSCoW (phase 4)

`| Idea ID | Must / Should / Could / Won't | Why | Depends on | Resources | Conflicts |`

End with a resource check: the total of what the Musts and Shoulds need (time, money, CPU, RAM,
storage, API budget) against what is really available, as measured in the audit.

## 10. Delivery plan (phase 6)

- Increments `I0, I1, …`, each small enough to finish and verify in one sitting.
- Each increment lists its **exit criteria**: observable, testable facts, not intentions.
- A **ready-to-build checklist** closes the phase: accounts, secrets, access, repos, CI,
  backups, rollback path.
- During the build, keep a progress table in the summary (`| Increment | Status | Done / Left |`)
  and ask for validation at the end of each increment.

## 11. Lite mode

For a single feature or a weekend project, use one file, `QUALIFY.md`, with these sections: Goal ·
Constraints · Questions & answers · Options (2-3) · Decision · Risks (top 5) · Plan (increments
with exit criteria). Same tags, same gate. Offer to upgrade to the full folder if the scope grows.

## 12. End-of-phase checklist

- [ ] Every question of the phase is ✅, or the remaining ⚠️ are moved to open questions.
- [ ] The phase's summary sheet is complete.
- [ ] `risks.md` is up to date.
- [ ] `00-summary.md` is up to date, and the phase is marked "awaiting validation".
- [ ] Validation asked for explicitly. Once the user agrees, set the status to `validated`.

## 13. Style

- Write in the user's language. Keep IDs and tags as they are (`Q1.3`, `D-04`, `[FACT]`).
- Short sentences, tables over prose, one idea per bullet.
- No secrets in the files: refer to where a secret lives, never to its value.
