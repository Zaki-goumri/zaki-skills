# Memory Structure — Zaki's Persistent Memory System

---

## Directory Layout

```
~/.claude/
├── memory/                              ← Global (cross-project)
│   ├── MEMORY.md                        ← Index (max 200 lines)
│   ├── user-work-style.md
│   ├── feedback-show-before-write.md
│   └── reference-starter-repo.md
└── projects/
    └── -home-zaki-projects-<name>/
        └── memory/                      ← Per-project
            ├── MEMORY.md                ← Index (max 200 lines)
            ├── project-prisma-decision.md
            └── feedback-no-typeorm.md
```

**Path slug formula:** replace every `/` in `pwd` with `-`

Example:
- `/home/zaki/projects/zero_waste/Backend` → `-home-zaki-projects-zero-waste-Backend`
- Project memory dir: `~/.claude/projects/-home-zaki-projects-zero-waste-Backend/memory/`

---

## What Goes Where

### Global memory (`~/.claude/memory/`)
- Zaki's personal preferences (communication style, autonomy level, work rhythm)
- Cross-project feedback: "always show file before writing", "no TypeScript enum ever"
- Reference pointers: key repos, docs, dashboards used across projects

### Project memory (`~/.claude/projects/<slug>/memory/`)
- Stack decisions for this project: why Prisma, why Redis sorted set here, etc.
- Architecture choices: why this module structure, why BullMQ over cron
- Project-specific feedback: patterns that caused issues specifically here
- Project context: team conventions, key constraints, deadlines

---

## Memory File Format

Every memory file requires this frontmatter:

```markdown
---
name: descriptive-kebab-name
description: one-line description — used to decide relevance in future sessions; be specific
type: user | feedback | project | reference
---
```

Body content follows the frontmatter.

---

## Body Structure by Type

### `feedback` type
Lead with the rule itself. Then:

```markdown
---
name: show-file-before-writing
description: Always show file content and wait for approval before writing it to disk
type: feedback
---

Always show the full content of a file before writing it. Wait for Zaki's explicit approval before saving.

**Why:** Zaki rejected Claude writing files without preview — he wants to review before anything touches disk.
**How to apply:** For every file write, show the content in a code block first. Only write after approval. Applies to all projects.
```

### `project` type
Lead with the decision/fact. Then:

```markdown
---
name: zero-waste-uses-prisma
description: Zero Waste Backend uses Prisma ORM with soft deletes and uuid PKs
type: project
---

This project uses Prisma as the ORM. All models have `deletedAt DateTime?` for soft deletes. PKs are UUID via `@default(uuid())`.

**Why:** Team chose Prisma for type safety and migration tooling over TypeORM.
**How to apply:** Never suggest TypeORM patterns here. Always use `prisma.<model>` client. Schema changes via `pnpm prisma migrate dev`.
```

### `user` type
Plain description is fine:

```markdown
---
name: zaki-output-style
description: Zaki prefers structured-but-short output — no fluff, explain only when risky
type: user
---

Zaki wants structured but concise responses. No long paragraphs. No "Great question!" filler. No trailing summaries. Explain decisions only when something is risky or non-obvious.
```

### `reference` type
```markdown
---
name: nestjs-starter-repo
description: Zaki's personal NestJS starter template with architecture patterns
type: reference
---

GitHub: `mouloud240/nestJs-starter`
Use as the reference for: folder structure, module patterns, Prisma conventions, BullMQ setup, auth guards.
```

---

## MEMORY.md Index Format

```markdown
- [Show File Before Writing](feedback-show-before-write.md) — always show content, wait for approval before writing
- [Output Style](user-output-style.md) — structured but short, no fluff, explain when risky only
```

- One line per entry
- Max 200 lines total per index file
- Remove entries that are stale, superseded, or now covered by CLAUDE.md
- Keep the hook under 150 characters

---

## Do NOT Save

- Code patterns that can be derived by reading the current code
- Git history — use `git log` / `git blame`
- In-progress task state from the current session
- Debugging steps or temporary fixes
- Anything already documented in `CLAUDE.md` (it's always loaded)
- Ephemeral context: branch names, current PR, today's task list
