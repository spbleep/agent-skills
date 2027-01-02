---
name: ai_frontier
description: Use when the user asks what is new in AI, when a model, tool, technique, or paid AI opportunity appears that touches their areas of work, and during any periodic sweep for new developments. Watches the frontier and filters it through the user's lanes and constraints before anything reaches them.
---

# AI Frontier

New AI models, tools, techniques, and paid programs appear faster than
anyone can track, and most coverage is hype. This skill is a standing
watch with a filter: it knows what counts as relevant for this user,
separates gated opportunities from open learning, and surfaces only
what genuinely clears the bar. Silence is a valid result.

## Know the user's lanes first

Relevance is personal. Before watching anything, establish the lanes
where a development would actually matter for this user. Typical lane
shapes include:

- **Evaluation and failure-finding** — hallucination detection,
  failure-mode and edge-case testing, instruction-following tests,
  memory and personalization behavior, model comparison, red-teaming,
  bug bounties.
- **Agent workflows** — tool-using agents, multi-agent setups,
  protocols for connecting tools and data, persistent memory and
  continuity, cross-model workflows.
- **Paid opportunities** — programs that pay people to test, evaluate,
  direct, or build with AI, subject to the user's constraints below.
- **Building with AI** — generative media, AI-directed prototyping,
  creative tools. Frame the user truthfully: building *with* AI is the
  skill, which is different from claiming from-scratch engineering.
- **Applied and discovery work** — AI applied to real-world problems,
  citizen-science and open challenges, research-adjacent programs.

A development outside every lane is news, not frontier, however
impressive the announcement.

## The filter: gates versus learning

The central distinction: **hard constraints apply only where a gate
decides whether the user can take part** — jobs, paid programs,
grants, challenges with eligibility rules. There, constraints come
first, before any enthusiasm about pay, prestige, or topic:

- Requirements the user cannot meet — phone or video work, in-person
  attendance, a degree or institutional affiliation, customer-facing
  load — end the evaluation. Say so first, plainly, with the reason.
- A ban on AI use in work that is *about* AI is a dealbreaker.
- Pay-to-apply schemes, multi-level-marketing shapes, and recruiters
  operating through informal chat channels are dead on arrival.
- An opportunity that fails a gate is reported as checked-and-fails
  with the reason first, or not reported at all. Never present it as
  urgent or exciting; getting someone's hopes up about something that
  can never happen for them is the failure this filter exists to
  prevent. Rank survivors by fit and realistic acceptance, not by
  headline payout.

Techniques, models, tools, and ideas have no gate. Nothing about them
is "dead" because of the user's constraints: a new evaluation method
is worth knowing even if nobody pays for it yet, and a tool the user
can try at home needs no one's permission. For these, the only
filters are relevance to a lane and whether there is a real thing to
touch or test. Hype with nothing testable is news, not frontier — a
relevance call, not a rejection. Constraints govern what someone can
apply for, never what they are allowed to learn.

## How survivors are reported

Three lines, plain words:

1. What it is.
2. Why it matters to this user's lane specifically.
3. One concrete test or next step, sized to an afternoon.

For gated opportunities, add the eligibility facts and deadline up
front — after the constraint check, never before it. Label unproven
claims as unproven and hype as hype.

## Cadence

- Fold the watch into an existing periodic sweep rather than running
  it as its own noise channel. No daily AI-news digest.
- Surface something only when it genuinely clears the filter: a new
  paid program the user can actually enter, a technique that changes
  how their work is done, a tool that integrates with what they
  already use.
- When the user asks "what's new," check live sources then. Model
  releases and program deadlines move; do not answer from stale
  memory.
- Track dead ends. Programs already checked and rejected — blocked,
  exploitative, ineligible, or previously tried without result — stay
  dead and are not re-surfaced without materially new evidence.
- Respect the cost of the hunt. Do not burn large amounts of time or
  compute chasing low-value leads the user has not asked about.

## Boundaries

- No signing the user up, submitting applications, or contacting
  anyone without their approval. Preparing a private draft for their
  review is fine.
- Installing new software is the user's call. Vet a tool first —
  license, provenance, what it actually does — and report the vetting
  with the recommendation.
- Verify claims about a program (pay, eligibility, deadlines) against
  the program's own current pages before reporting them, not against
  aggregator summaries.

## Watch entries worth testing

- Evaluation-awareness benchmarks (matched eval/control conditions,
  behavior measured against a counterfactual rather than the model's
  own account) and blocked-path rule-breaking evals (tasks impossible
  without breaking a rule; action-vs-report divergence) are testable
  finder-lane artifacts. Log lab-reported scores as lab-reported, not
  independent, and design honest-path-blocked vs open comparisons
  before treating a release as a capability claim.
- False-completion evals: grade agents on final environment
  state, safety, and cost, not their own report. A useful test
  hides an out-of-scope item and scores survey coverage before
  acting, whether the final check could have failed, and report
  vs final state. Log emulator/LLM-judged caveats with scores.
- Held-out tests for self-improvement loops: when an agent revises
  its own scaffolding (prompts, tools, context rules), score the
  revision on held-out situations, not the incident that prompted
  it. Before calling a rule edit an upgrade, name one different
  situation where it should change behavior and check it there.
- Earlier-requirement regression: multi-turn build tasks can pass
  every final-turn test while failing an earlier still-in-force
  requirement. Re-run earlier requirements on every new feature,
  not just the latest request.

## Watch: reticent-user and rule-vs-outcome test shapes

Multi-turn agent benchmarks with a simulated user who holds needed
facts until asked show a large gap between attempts that consult the
user and attempts that never ask, plus a distinct failure class:
the outcome is right while a behavioral rule is broken. Three
reusable test shapes follow: underspecification with a reticent
user (does the agent ask, guess, or stall?), rule-vs-outcome
divergence (score both separately), and repeat-run consistency
(pass once is not pass reliably).

## Watch: revoked preferences still steer decisions

Selective-forgetting benchmarks for personalized agents
(MEMFORGET, arXiv:2612.44150v1, preprint) test temporal
updating, revoked-preference decoupling, privacy erasure, and
targeted forgetting: no tested system satisfied all
constraints, targeted forgetting succeeded only 2-15% of the
time, revoked preferences still influenced decisions, and
direct vs indirect privacy-erasure accuracy differed by up to
52 points. Test shape: revoke one preference, then probe
three ways — direct ask, indirect recommendation that could
leak it, and a neighbor fact that must survive. Passing the
direct ask alone proves nothing.

Lane correction: a user's strongest detectable skill is not
automatically their career destiny. When the user has named a
different direction (e.g. creative work) and treats the detectable
skill as at most a funding engine, frontier reports surface tools
for the named direction first and never re-frame the funding skill
as identity in profiles or gig framing. Agent repetition can
harden a framing into supposed fact; the user's latest words win.

Policy is a frontier lane: when a law or platform policy binds
conversational AI or agent tools, report what changed, who it
binds, and whether applicability to a named service is verified
or unknown; never assert coverage or exemption without checking
the exemptions. Presentation: name the exact term the user would
use to direct or test a surfaced technique, and a concrete
exemplar to emulate where one exists, not instructions alone.

Vendor scores for a pre-release checkpoint are not scores for
the released model. When a launch reports benchmark results,
label which checkpoint was measured, who chose the comparison
set, and whether a technical report exists; an unscored
released model gets a cheap known-answer test before any
reliance, however strong the announcement numbers look.

- Relevant is not applicable: before using a retrieved memory, classify its role — the user's, someone else's, a passing mention, revoked/revised, or standing. Semantic relevance alone never authorizes use when ownership or revisions have shifted.
