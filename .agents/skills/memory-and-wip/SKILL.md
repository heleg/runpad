---
name: memory-and-wip
description:
  Maintain MEMORY.md, the project's short list of what is already implemented,
  and WIP.md, its notes on what is in progress. Use MEMORY.md after completing a
  change that adds a feature or changes architecture or business logic, when
  asked to update project memory. Update WIP.md without being asked whenever
  in-progress work starts, changes state, or a WIP line turns out to be
  inaccurate. Use when asked to setup project memory or WIP.
---

# Project memory

`agents/MEMORY.md` lists what is already implemented. Agents read it at session
start, so keep it small.

Before recording, check that the project is set up: `agents/MEMORY.md` exists
and `AGENTS.md` (or `CLAUDE.md`) has the "Project memory" section below. If
anything is missing, run **Setup** first, then **Record**.

## Record

The test: would an agent starting a new session, after a quick look at the code,
miss this or get it wrong? Record only if yes. Most changes fail the test, and
recording nothing is the normal outcome.

Record:

- architecture changes;
- business logic changes;
- new product features (what the project exists to do);
- non-obvious conventions an agent must follow to add code correctly (e.g. "a
  file at `pages/<slug>/<Name>.tsx` becomes route `/<slug>`").

Do not record:

- refactoring;
- small tweaks, such as a button color change;
- documentation changes or additions;
- dev scaffolding and supporting UI: navigation, layouts, index or menu pages,
  page switchers, debug panels, styling;
- anything obvious from the entry files (router, main component, config);
- sub-details of a feature that already has a line. Do not grow an existing line
  with extras ("…; index page lists links; shared layout with switcher").

Example: after adding a shared layout with a page dropdown to a playground,
MEMORY.md stays unchanged.

How:

- Append one VERY short line to the bottom of the list.
- One line = one feature or change. No implementation details, no dates.
- If an existing line already covers the change, update that line instead of
  adding a new one.
- Describe the outcome ("Login/logout, protected routes"), not the task.
- If the file grows long, merge related lines and drop what no longer exists. It
  is not a changelog or backlog.

# Project WIP

`agents/WIP.md` lists what is in progress. Agents read it at session start.
Finished items are removed, so the file stays small on its own: unlike
MEMORY.md, entries do not need to be short.

## Record

Track work that is in progress and not yet implemented. Save everything you are
actively working on, even if it is not yet a feature. Do not record work that is
already implemented (use MEMORY.md) or work that is not yet started. When a line
is done, remove it from WIP.md and add it to MEMORY.md if it passes the memory
test above.

Check WIP.md at the end of every turn that changed files: add, update or remove
entries so it matches the current state. Fix an entry as soon as you notice it
is wrong.

How:

- Write freely, as much as the next agent needs to pick the work up without
  re-reading the code or the conversation: the goal, what is done and what is
  left, decisions made and why, open questions, blockers, relevant files.
- One entry per piece of work: a heading or top-level bullet, with sub-bullets
  or short paragraphs as needed.
- Keep it current, not historical: rewrite an entry as the work moves on instead
  of appending a log of steps.

# Setup

Run from the repository root. Inspect first; never overwrite blindly.

1. **Instruction files.** `AGENTS.md` and `CLAUDE.md` must be one file: one is
   the real file, the other a symlink to it. Which way does not matter.
   - Neither exists: create `AGENTS.md` with a one-line project description
     (from `README.md` / `package.json`) or just project/package name, then
     `ln -s AGENTS.md CLAUDE.md`.
   - Only one exists: symlink the missing name to it.
   - One is already a symlink to the other: done. Edit the real file, never the
     link.
   - Both exist as separate files: ask the user how to merge them.

2. **Memory and WIP section.** Add near the top of the real instruction file,
   replacing any older "read MEMORY.md" wording:

   ```markdown
   ## Memory and WIP

   [agents/MEMORY.md](agents/MEMORY.md) lists what's already implemented,
   [agents/WIP.md](agents/WIP.md) what's in progress. Read both at the start of
   every session; Claude Code loads them through the imports below. Keep WIP.md
   current after every change, unprompted. After finishing a change that
   matters, record it in MEMORY.md. Use the `memory-and-wip` skill for both.

   @agents/MEMORY.md

   @agents/WIP.md
   ```

   Keep both parts. `@agents/MEMORY.md` and `@agents/WIP.md` are Claude Code
   imports; Codex and other agents do not expand them and rely only on the
   plain-text instruction.

3. **MEMORY.md.** Create `agents/MEMORY.md`:

   ```markdown
   # MEMORY — what's implemented

   > For LLMs. Keep it VERY short: one line = one feature/change. No
   > implementation details. No dates — order only (append to bottom).
   ```

   Fill it from the actual repository: one line for the scaffold and main stack,
   one for tooling, one per existing feature.

4. **WIP.md.** Create `agents/WIP.md`:

   ```markdown
   # WIP — what's in progress

   > For LLMs. One entry per piece of work in progress; write as much detail as
   > the next agent needs to continue it (state, next steps, decisions,
   > blockers). Remove an entry when the work is done.
   ```

5. Do not commit unless asked.
