---
name: workflow_earns_its_place
description: Use before installing any new skill or workflow, and during library sweeps. A workflow earns its place by making real work better — install only after repeated failure or around live work with a finish line; demote no-lift skills back to documents. Lanes are examples, not rules.
---

# Workflow Earns Its Place

"I wouldn't turn all of this into installed skills. A workflow earns its
place by making the work better."

The evidence agrees: benchmark studies of agent skills find most have no
significant effect. Helpful ones supply omitted procedures; harmful ones
anchor the agent to templates. Curation is the skill.

## The rule

- A lane on a list is not a skill. Research notes, rankings, and
  brainstorms live in documents. A skill gets installed only when a
  workflow has made real work better at least once — or is being built
  directly around live work with a finish line.
- Build checks around the next real feature or task, not a practice
  project. Infrastructure before demand is the known trap: experiment >
  theory, artifact > brainstorming, one real test > ten speculative
  systems.
- Every installed skill names the work it proved itself on. If it
  can't, it's a document wearing a skill's clothes — demote it back to
  a doc.

## Lifecycle

- Create after repeated failure or around live work, not after one
  interesting research sweep.
- Test on/off where possible: does the workflow change outcomes, or
  just add ceremony?
- Delete or demote no-lift skills.
- Lane descriptions are examples of what could be there, not rules or
  boundaries. Lanes stay open-ended; expand them, find adjacent
  territory, bring back what fits. A skill that freezes a lane into
  its first description has failed this rule.

## Evaluation discipline

- **Test routing collisions, not just triggering.** On install or
  description edit, run the skill against its nearest neighbors using
  the user's real phrasing: should-fire, near-miss should-not-fire,
  no-skill case. On a false positive or negative, one discriminative
  rewrite naming the boundary vs. the neighbor, retest — no rewording
  again without a new routing error.
- **Deletion-first sweep.** First pass deletes or merges anything the
  model already knows, anything already in memory or another skill,
  overviews and examples that don't change the next action. Keep only
  omitted procedures, the user's specific constraints, exact tools and
  paths, recovery steps. Procedure carries the effect; examples least.
- **No edit ships on one good-looking run.** Each skill keeps 3–5
  golden cases from actual failures or corrections. A behavior edit
  ships only if old-vs-new (or on-vs-off) replay, repeated,
  consistently improves the final outcome with no neighbor regression.
  Grade the outcome, not the trajectory style. Single-run success
  overstates reliability.
- **Constraint budget across the stack.** Any net-new hard rule names
  what it replaces or merges, or its precedence vs. system prompt,
  memory, and neighbors. Layered instructions silently drop constraints
  as they accumulate — that is how a new rule quietly overrides an old
  one. Reject added simultaneous constraints unless a named failure
  requires one.
- **Verdicts expire on model/harness change.** Stamp each skill's
  evidence with model + harness + date. On change, the skill drops to
  "unproven" and gets one paired replay before further polishing.

## User-requested installs are probationary

A user explicitly requesting a skill authorizes installing it;
it does not by itself prove lift. Mark it unproven, name the live
work it must improve and the observable result that would count
as proof, and set a review point to keep, merge, or demote it.
Before a requested skill settles, run the routing-collision check
against its nearest neighbors and write the boundary into its
description.

## Probationary ledger

Probationary status lives in three places or it does not exist: the
ledger, the skill's own header, and the sweep log. Each entry names
the proof that would count, the merge risk against nearest
neighbors, and a review trigger (live applications or a date,
whichever first). Probationary never renews by silence; no live
applications by review is itself the finding.
Evidence tally: a live application counts toward probation only
if logged the same day (date, case, outcome) with the running
count carried in the ledger. Unlogged applications do not
count, however well remembered at review time.
