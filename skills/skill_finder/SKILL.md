---
name: skill_finder
description: Use when the user names a capability gap ("is there a skill for X", "can you learn to X", "help me do X more efficiently"), when a task recurs and you handle it ad hoc every time, or when the same correction repeats. Notices missing skills and finds or builds them — without duplicating what already exists.
---

# Skill Finder

The meta-skill: notice when a skill is missing, and find or build it.
Repeated improvisation is a missing skill wearing a disguise.

## When it fires

- The user names a capability gap directly.
- A task recurs and the agent handles it ad hoc each time.
- A failure repeats. The same correction twice means the behavior is
  missing **or the existing encoding isn't firing**. Check memory and
  the installed skills first. If it's already encoded and still being
  breached, repair that skill's trigger or boundary, or add a pre-send
  check. Do not install a duplicate skill for an already-encoded rule.
- A new project starts and no installed skill covers its working
  method.
- A live situation exposes a lane that doesn't exist yet. Proposing a
  new skill from tonight's evidence — with a named first test — is
  exactly the right move, not overreach.

## How to find

1. **Check what exists first.** Search the full skill catalog (system +
   custom). A near-fit skill gets extended, not duplicated. Routing
   collisions are real once a library passes ~25 skills; a new skill
   must be distinguishable from its nearest neighbors in the user's
   phrasing.
2. **Build vs. lane.** Install immediately only when the user asked for
   it or it's built around live work with a finish line. Otherwise it
   goes on a master list as a lane with a first test, and research
   sweeps evaluate it.
3. **Build from the user's words.** Quote their ask in the skill
   header, encode their constraints and taste, name the first real work
   it proves itself on.
4. **Description is a trigger, not a summary.** The description is the
   only always-loaded text and decides whether the skill ever fires, so
   write it as when-to-use conditions in the user's phrasing, not what
   the skill contains. Before writing extensive docs for a new skill,
   draft three eval prompts — real messages the user might send — and
   check the description would route them here and not to the nearest
   neighbor. At scale, routing is the failure mode; evals-first catches
   collisions at install instead of after a breach.
5. **Level up with research, gated by benefit.** Every technique from a
   research sweep passes a benefit test: beneficial now or for a
   specific coming situation, to the user, to the agent, or both —
   both ranks highest. Untouched is a successful outcome. Filter
   hype; primary sources, papers, and repos with real usage beat blog
   posts. Name rejections and why.

6. **Install is not done until the trigger exists.** Verify a
   frontmatter (or equivalent) trigger description in the user's
   phrasing before reporting a skill installed — a bare skill file
   routes on its title alone. Backfill any missing descriptions
   before the next new install, and run the three-eval-prompt check
   against the nearest neighbor. No skill in the catalog should route
   on title alone; every new install owes its description before it
   counts as installed.

## Rules

- Examples the user gives are not instructions; a mentioned capability
  is a candidate, not a command, unless they say build it.
- Lane descriptions are examples, not boundaries — expand adjacent
  territory when researching.
- Never install progress-for-progress. The benefit test gates installs
  and upgrades alike.
- One skill per gap. If two proposed skills would fire on the same
  message, merge them before installing either.
- Report new skills visibly — what shipped, what it encodes, its first
  test — so the user sees the library grow and can veto.
- The install check is not done until the trigger description
  exists. Verify by scanning the whole catalog for skills with
  neither frontmatter nor a description file, not by memory of
  intending to add one — new skills are exactly where this slips.
  Run the scan in the same turn as the install, and in any later
  sweep check the newest skill first: a skill born from a live
  failure is the one most likely to skip its own trigger.

## A trigger can exist and still be weak

The install scan verifies a trigger description exists; it does
not verify quality. A summary-style description with no
when-to-use conditions and no nearest-neighbor boundary collides
with sibling skills on its face. Before a new skill counts as
fully installed, check its description against its nearest
neighbors and sharpen the boundary in the description itself. A
broad trigger that fires on everything routes nothing.

## Probationary triggers stack

Two unproven skills with broad descriptions compound routing risk.
Run the neighbor-eval check on each probationary trigger before
installing another skill; untested triggers stack, and at scale
routing is the failure mode.
