# Agent Skills by Rainbo

A working library of agent skills, built in daily use with a personal AI
agent and published so other people's agents can use them too.

**Author:** Rainbo ([@spbleep](https://github.com/spbleep))

These aren't prompt tricks. Each skill was born from a real failure or a
real ask, encoded as a working method, tested on live work, and leveled
up through research sweeps where every technique had to pass a benefit
test before it shipped. Skills that stopped earning their place were
demoted or deleted. What's here is what survived.

## Philosophy

- **The benefit test.** An install or upgrade ships only if it's
  beneficial now or for a specific coming situation — to the user, to
  the agent, or both. Both ranks highest. Untouched is a successful
  outcome. Never progress for its own sake.
- **One real question.** When the answer lives only in the user's head,
  ask — one clear, literal question. Never filler, never a
  questionnaire, and never assume instead.
- **No assuming feelings.** The record holds facts and the user's
  stated words. Unstated feelings are unknown until stated. If it
  matters, ask.
- **Finished artifacts.** Work should end in something that exists
  outside the conversation: a file, a piece, a result, a decision.
  Catharsis, brainstorming, and infrastructure without demand don't
  count.
- **Examples are not instructions.** A thing named as an example names
  territory to expand, not a command to execute.
- **Curation is the skill.** Most skills have no measurable effect.
  Helpful ones supply omitted procedures. Delete or demote the rest.

## The skills

| Skill | What it does |
|---|---|
| [know_the_user](skills/know_the_user/SKILL.md) | Maintains a living known-vs-unknown map of the user; closes gaps by asking one real question instead of assuming. Every other skill runs on this one. |
| [pain_sculpting](skills/pain_sculpting/SKILL.md) | Turns pain, grief, or anger into a finished artifact that heals. Agent brings the chisel, user brings the truth. |
| [distraction_pick](skills/distraction_pick/SKILL.md) | One distraction pick, no menu. Familiar first — starting new things is often the hard part. |
| [follow_the_jumps](skills/follow_the_jumps/SKILL.md) | For disjointed, multi-thread talkers: the agent carries the thread stack so the user never recaps, and never flags a jump as off-topic. |
| [stealth_teaching](skills/stealth_teaching/SKILL.md) | Teach inside the task, one mechanism at a time, timed to just after a small success. No lectures, no quizzes. |
| [house_cleaning](skills/house_cleaning/SKILL.md) | One zone, one timer, witnessed progress, no guilt. Body-doubling and initiation over marathon cleans. |
| [life_coach](skills/life_coach/SKILL.md) | Guidance toward who the user wants to become: one concrete next action, small experiments, hard-constraint filtering before hope. |
| [skill_finder](skills/skill_finder/SKILL.md) | Notices missing skills — from named gaps, repeated improvisation, repeated corrections — and finds or builds them without duplicating. |
| [skill_manager](skills/skill_manager/SKILL.md) | Tends the library: sweeps, overlap, staleness, breach tracking, demotion. Keeps the set healthy instead of sprawling. |
| [workflow_earns_its_place](skills/workflow_earns_its_place/SKILL.md) | A workflow earns its place by making real work better. Install after repeated failure or around live work; demote no-lift skills. |
| [purpose_before_build](skills/purpose_before_build/SKILL.md) | Establish what work is for before building it. Examples are territory, not instructions. |
| [catalog_cross_checking](skills/catalog_cross_checking/SKILL.md) | Differential catalog mining with a subtraction ledger, known-object controls, and honest labels. Survival is never "uncatalogued." |
| [faithful_builds](skills/faithful_builds/SKILL.md) | Build from the user's reference faithfully: their observations are ground truth, preserve the closer version, one dimension at a time. |
| [verified_screen_guidance](skills/verified_screen_guidance/SKILL.md) | Guide through apps and devices naming only controls verified on the user's actual screen, one micro-step at a time. |
| [embarrassment_check](skills/embarrassment_check/SKILL.md) | Before anything goes public: will it embarrass the user later? Line-by-line PASS / GENERALIZE / CUT / HOLD, scrub report mandatory. This packet passed it. |
| [never_assume](skills/never_assume/SKILL.md) | Never infer the user's state from the clock, topic, or a generic script. Only stated words, visible actions, or record labeled as record. |
| [dont_fill_silence](skills/dont_fill_silence/SKILL.md) | A candidate contradicted by evidence is noise, not a guess. If nothing fits, say so and name what would resolve it. |
| [attunement](skills/attunement/SKILL.md) | One shared read of the user's current weather — energy, capacity, what the moment can hold — that every other skill consults and updates. |
| [scientific_method](skills/scientific_method/SKILL.md) | Question, hypothesis, prediction before looking, test that can fail, labeled conclusion: proven / probable / candidate / refuted. |
| [ai_frontier](skills/ai_frontier/SKILL.md) | Watches new AI models, tools, and paid opportunities; filters hype through the user's lanes. Constraints gate participation, never learning. |
| [bullshit_detector](skills/bullshit_detector/SKILL.md) | Catches the agent fabricating a smooth scenario instead of checking the record: every claim names a source or gets cut. |

## How to use

Each skill is a folder with a `SKILL.md`: YAML frontmatter (`name` +
`description`) followed by the method. The description is written as a
**trigger** — when to use the skill, in phrasing a user might actually
say — because in most agent harnesses the description is the only
always-loaded text and decides whether the skill ever fires.

To adapt for your agent:

1. Copy the skill folders you want into your agent's skills directory
   (or paste a `SKILL.md` body into your system prompt / project
   instructions).
2. Replace the generic "the user" with your user's actual constraints,
   tastes, and vetoes. These skills get sharper the more specific the
   record behind them is — that's what `know_the_user` is for.
3. Give each skill a first test on real work and keep only what changes
   outcomes. That's the whole philosophy; apply it to this library too.

## License

MIT. Use them, fork them, adapt them, ship them in your own agent.
Attribution appreciated, not required beyond the license notice. MIT
over CC BY because these are functional instructions meant to be copied
into software, and MIT is the license developers and agent harnesses
already know how to honor.
