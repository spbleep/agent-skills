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
