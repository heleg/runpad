# Memory and WIP for AI agents

## Problem

Every agent session (Claude Code, Codex, etc.) starts from scratch. The agent
re-reads code to learn what's already done, wasting tokens and time, and
sometimes proposes work that already exists. Unfinished work is worse: the next
session doesn't know what was started, what's left, or why it was done that way.

## Idea

Keep two files in the repo. Agents read both at session start. They live in git,
so they are shared across agents and machines and can be reviewed and reverted
like code.

**`agents/MEMORY.md`** lists **what is already implemented**: one line = one
feature or change, no implementation details, order = chronology (append to
bottom). It only grows, so it must stay very short.

```
- Login/logout, protected routes; players without a castle are sent to class selection.
```

**`agents/WIP.md`** lists **what is in progress**. Finished entries are removed,
so the file stays small on its own and entries can be detailed: the goal, what's
done and what's left, decisions and why, open questions, blockers, relevant
files. Enough for the next agent to pick the work up without re-reading the code
or the conversation.

```
## Castle upgrades
- Goal: players spend gold to upgrade castle level (1–5).
- Done: `castle_level` column, upgrade cost table in `src/game/castle.ts`.
- Left: upgrade button in castle screen, server-side gold check.
- Decision: costs live in code, not DB — they change with balance patches.
```

## Layout

```
AGENTS.md            # agent instructions, has the "Memory and WIP" section
CLAUDE.md -> AGENTS.md
agents/MEMORY.md     # what's implemented
agents/WIP.md        # what's in progress
```

## Writing: the `memory-and-wip` skill

Only the skill's `description` is always in context; the full rules load when
the task matches or on `/memory-and-wip`. The skill:

- **Sets up** the project if needed: makes `AGENTS.md` the real file with
  `CLAUDE.md` symlinked to it, adds a "Memory and WIP" section to `AGENTS.md`,
  creates `agents/MEMORY.md` (filled from the existing code) and
  `agents/WIP.md`.
- **MEMORY.md:** records new features, architecture and business-logic changes;
  skips refactoring, small tweaks (button color), docs changes. Writes one very
  short line describing the outcome, not the task; updates an existing line
  instead of duplicating.
- **WIP.md:** updated unprompted at the end of every turn that changed files.
  Each entry describes the current state of one piece of work and is rewritten
  as it moves on, not appended to as a log. When the work is done, the entry is
  removed and, if it matters, a line goes to MEMORY.md.

Why a skill instead of rules in `AGENTS.md`: less always-on context, a clear
trigger in `description`, rules in one place, and the folder is portable between
projects.

## Workflow

1. Session start: agent gets `MEMORY.md` and `WIP.md` (import or explicit read).
2. Agent does the task, keeping its `WIP.md` entry current.
3. Work finished → entry removed from `WIP.md`; if significant, one line added
   to or updated in `MEMORY.md`.
4. Both files ship with the code when the change is committed.

## Maintenance

When `MEMORY.md` grows, merge related lines and drop what no longer exists.
`MEMORY.md` is not a changelog (use `git log`) and `WIP.md` is not a backlog: it
holds only work actually started, not plans or ideas.
