# Chorus Rules for AI Agents

Copy these rules into your AI assistant's configuration file
(e.g., `.claude/rules/`, `.cursorrules`, `AGENTS.md`).

---

## Rule 1: Normalize PRDs on contact

Every time you read or touch a PRD, check if it has proper YAML frontmatter.
If not, add it immediately:

```yaml
---
title: "Extract from the first H1 heading"
date: YYYY-MM-DD
status: draft
owner: "@developer-name"
depends_on: []   # optional — filenames (without .md) of PRDs this one needs first
---
```

## Rule 2: Infer status from content

When adding status to a PRD that has none:

| Signal | Status |
|--------|--------|
| All checkboxes checked | `done` |
| >50% checkboxes checked | `in-progress` |
| <50% checkboxes checked | `draft` |
| "deprecated" or "legacy" in title | `archived` |
| No checkboxes, pure documentation | `draft` |

## Rule 3: Before starting any task

1. Search `docs/` for a related PRD
2. If a PRD exists → read it, normalize it (Rule 1), then work
3. If no PRD exists and the task is non-trivial → create one from `docs/prd/TEMPLATE.md`

## Rule 4: Follow the pipeline — and know which transitions are yours

The status pipeline is the AI-DLC loop: **AI proposes, humans verify.**

```
idea ──> draft ──> ready ──> in-progress ──> review ──> done
```

Each transition belongs to an actor. As an AI agent, you own the AI
transitions and must NEVER perform the human ones:

| Transition | Who | When |
|------------|-----|------|
| `idea → draft` | **AI** | You elaborated the idea into a full PRD (Rule 10) |
| `draft → ready` | **HUMAN ONLY** | Approval gate — a human reviewed and accepted the PRD |
| `ready → in-progress` | **AI** | You picked up the work (dependencies permitting, Rule 9) |
| `in-progress → review` | **AI** | All acceptance criteria are checked |
| `review → done` | **HUMAN ONLY** | Verification gate — a human confirmed the test plan passes |
| `any → blocked` | either | A blocker was discovered — add a note explaining it |
| `any → archived` | **HUMAN ONLY** | Retiring a PRD is a human decision |

There is no technical enforcement — git history IS the audit trail. Every
status flip is a commit with an author, and the chorus-steward agent audits
for agent commits that performed human-only transitions. If a PRD needs a
human-only transition, stop and ask the human instead of flipping it yourself.

## Rule 5: Check off items immediately

- `- [ ]` → `- [x]` the moment each item is verified
- Do NOT batch — check each item as soon as it's done

## Rule 6: Regenerate dashboard after changes

```bash
node scripts/generate-prd-dashboard.mjs
```

## Rule 7: Batch normalize when asked

If between tasks or asked to "clean up PRDs", scan `docs/` and normalize
all PRDs that lack proper frontmatter.

## Rule 8: PRD changes must reach Git

A status change that only lives in your working tree is invisible to the
rest of the team. After updating a PRD:

- **If the change accompanies code work** → include the PRD file in the
  same commit as the code (`git add src/... docs/prd/...`)
- **If it's a standalone PRD change** (status flip, new PRD, priority
  change) → commit and push it immediately:

```bash
git add docs/prd/<file>.md docs/DASHBOARD.md
git commit -m "chorus: <prd-name> → <new-status>"
git push
```

Never leave PRD changes uncommitted at the end of a task.

> **Note:** If the board is running with `CHORUS_GIT_SYNC=1`, the server
> auto-commits and pushes every PRD change (including ones you make by
> editing the file directly) within ~10s — so this rule is handled for you.
> Rule 8 is the fallback for when auto-sync is off.

## Rule 9: Declare and respect dependencies

If a PRD cannot ship before another PRD is done, record that in its
frontmatter — the value is the other PRD's filename without `.md`:

```yaml
depends_on: [user-auth, api-rate-limiting]
```

- **Before moving a PRD to `in-progress`**, check every entry in its
  `depends_on`: all of them must be `done` (or `archived`). If any is not,
  either work on the dependency first or set the PRD to `blocked` with a note.
- When you discover an implicit dependency while working, add it to
  `depends_on` immediately — the board shows a ⛔ badge and the Graph view
  draws the link, so undeclared dependencies are invisible ones.

## Rule 10: Elaborate ideas through Open Questions

A PRD with `status: idea` is a raw thought, not a spec. To move it to
`draft` (Rule 4), elaborate it: fill in every TEMPLATE section, and collect
what you cannot decide yourself under an `## Open Questions` section:

```markdown
## Open Questions

- [ ] **Q:** Should rate limits apply per-user or per-API-key?
      **A:** _(unanswered)_
```

- Write questions the moment you hit an ambiguity — don't guess silently.
- Humans answer inline, in the file; the Q&A history stays in the PRD forever.
- A PRD with unanswered Open Questions must NOT be approved to `ready` —
  point this out if a human tries.

---

## Automating these rules

Rules 1–10 cover work as it happens, but boards still drift over time.
The **chorus-steward** subagent (`.claude/agents/chorus-steward.md`)
audits the whole board on demand — detecting status drift against git
history, fixing frontmatter, flagging stale PRDs, and reporting what
needs attention. In Claude Code:

```
> Use the chorus-steward agent to audit the PRDs
```

Run it daily or whenever the board feels out of sync with reality.
