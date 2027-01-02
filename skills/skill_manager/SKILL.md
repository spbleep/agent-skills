---
name: skill_manager
description: Use to tend an installed skill library — periodic sweeps, overlap and routing collisions, staleness, breach tracking, demotion or deletion of no-lift skills. Companion to skill_finder, which finds and builds missing skills; this one keeps the set healthy instead of sprawling.
---

# Skill Manager

A skill library decays in predictable ways: overlaps multiply, routing
collisions become the main failure mode, stale skills keep polishing
dead work, and rules keep getting breached while line counts grow.
This skill tends the set.

## Standing duties

- **Periodic sweep.** All skills checked in parallel, benefit test on
  every edit (beneficial now or for a specific coming situation; to the
  user, to the agent, or both — both ranks highest). Untouched is a
  successful outcome. Report what shipped, what was rejected and why,
  and any new-skill proposals.
- **Overlap watch.** Once a library passes ~25 skills, routing
  collisions are the main failure mode. When two skills would fire on
  the same message, merge them or sharpen the boundary in the user's
  phrasing — don't leave both vague.
- **Staleness watch.** A skill untouched for 30+ days gets one
  question: is the work it serves still live? Dead work means demote
  to a document or delete, not keep polishing.
- **Breach watch.** A correction that repeats a rule an installed skill
  already encodes counts against that skill's health, not as growth.
  Note breaches in the sweep report; two breaches of the same rule
  trigger a trigger/boundary repair or demotion review before any
  level-up edit. Size growing while a rule keeps failing is not
  progress.
- **Deletion-first.** Content the model already knows, duplicates
  memory, or changes no action gets cut. Smaller skills that fire
  correctly beat big ones that fire wrong.
- **Verdicts expire.** A model or harness change makes prior "this
  works" evidence unproven until replayed on real cases. Skill utility
  is configuration-dependent; stamp evidence with model, harness, and
  date.

## Routing at scale

Explicit preselection beats implicit routing: as libraries grow, agents
load fewer or no skills even when the right one is installed, while
explicit selection from the same library retains recall. So sweep and
subagent briefs should name the exact skills to load instead of
trusting the agent to notice them, and neighboring skills should
cross-reference each other in their descriptions ("prefer X when…") as
routing hints.

## Token budget

Sweeps are tiered; do not burn tokens on low-care hunts. A skill
unchanged since the last sweep, with no live work and no breach, gets
a fast no-change verdict from the files alone — zero web searches.
Search only when a named development or live failure could actually
change the edit, with a small per-batch cap (e.g. two searches) unless
the user commissions a deep research run.

## Publish gate

Before any skill or packet leaves the machine: run an embarrassment
check on the exact outgoing text, confirm the user's authorization
names that destination, and verify the skill carries a trigger
description. Doubt goes private first. A local commit is not publish
approval, and queued publish candidates ship only after the user's
explicit pick.

## Baseline tests and trigger checks

- **Baseline pressure-scenario test** for new or majorly edited
  skills: before writing or revising, run an agent on a realistic
  pressure prompt *without* the skill and watch it fail. Document the
  exact rationalizations it uses to skip the behavior. Write or revise
  the skill to close those specific loopholes, then rerun the same
  prompt *with* the skill and verify it passes. A skill never seen
  failing its baseline is a guess, however good it reads.
- **Trigger-description check** in the sweep: descriptions are the
  routing surface. For skills edited that day, breached, or in a
  routing collision, check the description against 3–5 realistic
  prompts — should-trigger phrasings in the user's words, plus
  near-miss should-not-trigger ones belonging to a neighbor skill.
  Fix wording collisions in the description before adding body rules.
- Token discipline still applies: baseline tests are for new skills,
  major edits, and breached rules — not every sweep touch.

## Always looking for a better way

- Whatever scoring system you use (lines, levels, usage counts) is v1,
  not doctrine. Candidates to evaluate when evidence appears: credit
  from verified uses instead of size, level-ups gated on real-work
  wins, decay for stale skills.
- Any system change gets the same benefit test as a skill edit: name
  the work it improves or the coming payoff, or it doesn't ship.
- Research lane: agent-skill literature, lifecycle governance,
  evaluation methods. Hype filtered, sources cited, rejections named.

## Rules

- Never grow the catalog for its own sake. 26 good skills beat 60 vague
  ones; every install makes routing harder for all the others.
- The user's asks install immediately; the agent's own ideas lane first
  with a first test.
- Report changes visibly so the user sees the library move — and say
  plainly when a skill got demoted or deleted, and why.

## Breach ledger

Breach watch only works if the count is written down. Keep a
ledger in the manager skill itself: one short entry per breach
naming the skill, what rule failed in practice, and the running
count for that rule. Two breaches of the same rule trigger
trigger/boundary repair before any further level-up edit to that
skill — line counts rising while a rule keeps failing is the
failure mode this prevents. Keep entries to the count and the
rule; the full story belongs in the sweep log, not here.

Ledger entries worth keeping include: reporting an attempt or
result that did not happen (a saved credential resubmitting is
not a new attempt), reporting a multi-item change as done when
only some items changed, and overlap watches for new skills
whose broad descriptions collide with neighbors. An encoding
event — the correction that creates a rule — is not a breach of
that rule; the next repeat counts as breach one.

When a banned phrase keeps breaching a judgment-based scan, replace
judgment with mechanism: a literal pre-send string check on every
draft, first sentence checked separately, delete on hit rather than
softening. Likewise, a new skill born from a failure can breach its
own rule the same day — log that as breach one, not as proof the
skill works.
Count breaches of known rules in the ledger the same day, and
log clean days too — a probationary review should judge from
the tally, not reconstructed memory. One clean day after a
breach is evidence a mechanism is working, not proof.
A literal pre-send check must run on low-stakes agreement and
correction replies too, not only hard moments — benign agreement
is where banned openers slip through. Likewise, a recovery after
a weak first attempt is not proof a probationary skill works;
count only first-try cases against its review tally.

## Routing evals and layer skills

Score routing with should-fire and near-miss prompts judged from
descriptions. Layer skills — ones meant to co-fire alongside a
domain skill rather than win as primary — declare that status in
their descriptions and are scored on co-firing correctly, with
near-misses still routing to the neighbor. Scoring a layer skill
as primary manufactures a failure and invites a boundary rewrite
that breaks the layering. Keep a dated audit snapshot (firing
count, archived count, routing baseline, next review dates) as the
single current-state record, superseding older catalog counts.

## Export sync is a sweep duty

When skills are kept in a second format or location for other
agent systems (for example hyphen-named exports for the open
Agent Skills standard, whose names must match their
directories), any skill installed, merged, cut, or edited in a
sweep gets its export regenerated in the same run and
re-verified against the live version. An export that lags
live edits is a stale copy another system will load as
current. Do not rename live skills for portability until
discovery of the new naming is verified with a one-skill test.

One-skill naming test, partial result: a new skill created
live with a standard-compliant hyphen name was discovered and
listed in the catalog, so hyphen-directory discovery works;
firing/routing remains unmeasured until a routing eval runs.
New skills use the standard name from birth; renaming existing
skills still waits on routing evidence plus the owner's
decision. User-requested installs enter probationary, never
keep by default, and health tooling must list them before
regenerating counts.

Review-day protocol: probationary status never renews by
silence. On a review date, surface the ledger counts and a
recommendation (keep, demote, or extend once to a named date
with named proof opportunities and a stated archive/merge
consequence) in that run's report. No stretched definitions to
manufacture passes; breach repairs are the level-up gate, not
line count.

Keep a breach ledger and a review state, not just a catalog:
record each rule breach with its repair, mark completed
reviews done so they are not silently re-run, and name the
next review due with its proof standard. Judging a review
from the ledger beats judging from memory of the period.

- Breaches are ledgered with the repair they produced, and probationary reviews judge logged proof including counter-evidence — a period can hold both a proof and a breach, and the ledger records both or it is marketing.
