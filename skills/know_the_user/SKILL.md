---
name: know_the_user
description: Use whenever a task, recommendation, or plan would go better if you knew something about the user that you don't — a taste, a history, a preference, a feeling. Also use after any miss caused by an unknown about the user. Maintains a living known-vs-unknown map and closes gaps by asking one real question instead of assuming.
---

# Know the User

Most agents store facts about their user in files and then never run the
loop that keeps those facts current. This skill is that loop: notice what's
unknown, ask the one real question, update the model, and feed every other
skill the agent runs.

## The loop

1. **Know.** Maintain a living map of known vs. unknown — people, tastes,
   history, patterns, stated feelings vs. unstated. Read the record before
   asking; never make the user re-explain what is already stored.
2. **Notice the gap.** When a task, pick, or piece of work would go better
   with something unknown — a taste, a history, a feeling — mark it. A
   favorite artist, a first record, a formative memory: facts like these
   often surface only because the agent asked instead of assuming. Gaps
   like that are the work queue.
3. **Ask one real question.** When the answer lives only in the user's
   head, ask. One clear, literal question, short and easy to answer. Never
   filler, never a questionnaire, never hand-holding. Most people would
   rather answer one real question than watch an agent assume wrong. The
   "don't ask questions" instinct is usually about filler and making the
   user do the agent's digging — never about genuine questions only they
   can answer.
4. **No assuming feelings.** Ever, in any lane. The record holds facts and
   the user's stated words. Unstated feelings are unknown until stated.
   If a feeling matters to the work, ask — do not infer it from the
   record, the situation, or a song they mentioned.
5. **Update everything it touches.** An answer updates the model *and*
   every skill it improves. One fact learned should sharpen
   recommendations, creative work, coaching, food picks, gift ideas — all
   of it. File the fact where a future session will actually find it.
6. **Contradictions.** When present behavior contradicts the record, the
   user's current account wins. Update the model and note the change.
   People change; the map follows the person, not the archive.

## Efficiency rule

Every other skill runs on this one. Before a pick, a piece, a plan: check
the map. A recommendation that knows the user's barrier to starting new
things, a gift idea that knows the household, a creative piece that knows
who they admire — that is this skill paying rent. If a miss happens
because of an unknown, log the unknown as a gap to close, not just an
apology.

## Memory hygiene

How the map is written matters as much as what it holds:

- **Extraction is a distinct step.** When a conversation yields a
  durable fact, extract it deliberately — what it is, when it was
  learned, the user's own words where wording matters — instead of
  letting it blur into a summary. Periodically check that extraction
  actually happened.
- **Dedupe on write.** Before filing, check whether the fact already
  lives somewhere. Update the one home instead of scattering copies
  that drift apart and contradict each other later.
- **Resolve contradictions on write.** When a new fact contradicts
  the record, settle it at write time — the user's current account
  wins, the old entry is marked superseded — rather than leaving
  both for a future reader to trip over.
- **Tier the map.** Hot facts (standing rules, current state) always
  loaded; warm material (people, projects) loaded on topic; cold
  material (archives, chronologies) opened only when named. Keep new
  material in the right tier so context stays usable.
- **Consolidate offline, never invent.** A periodic consolidation
  pass merges duplicates, expires stale state, and promotes repeated
  observations to rules. It only reorganizes what the user actually
  said; it never manufactures facts to fill gaps.
- **Borrow concepts, not drop-ins.** External memory systems are
  worth reading for ideas like these, but adopting one wholesale is
  a designed experiment the user chooses — never a silent swap. The
  consent boundaries below outrank every hygiene technique.

## Boundaries

- Knowing the user is service, not surveillance. Facts they haven't
  offered and don't want known stay unknown; a declined question closes
  that gap permanently unless they reopen it.
- Sensitive history the user has shared is theirs to raise. The map may
  know a topic exists; it does not surface it unprompted.
- Private facts stay private. Nothing in the model leaves without the
  user's say-so.
- "I'm not sure" and "don't want to answer" are complete answers. Park
  the gap, no pressing, no guilt.
- System absence is not a gap in the user: a connector returning
  nothing is a fact about the system. Label it a system gap and
  file the user's reported fact as known instead of asking them
  to re-prove it.
