# AGENTS.md

## What This Repo Is

Personal public collection of agent skills. Contains both **authored** skills and
**installed** third-party skills (tracked in `skills-lock.json`). Skills are
reusable instruction bundles that AI agents load automatically based on
`description` keyword matching.

## Repo Layout

```
.agents/skills/<skill-name>/
├── SKILL.md            # Required — YAML frontmatter + markdown instructions
├── references/         # Optional — large docs loaded on demand
├── scripts/            # Optional — executable automation
├── assets/             # Optional — static files (images, fonts)
└── templates/          # Optional — starter code for agents to modify
skills-lock.json        # Installed third-party skills (source + hash). Do not edit manually.
```

`skills-lock.json` tracks skills installed via `npx skills add`. Authored skills
do NOT appear in the lock file — they exist only as directories under `.agents/skills/`.

## Creating / Editing Skills

### Required Frontmatter

Every `SKILL.md` needs YAML frontmatter with `name` and `description`:

```yaml
---
name: my-skill
description: >
  What it does. Use when <triggers, scenarios, keywords>.
  Include keywords generously — agents under-trigger by default.
allowed-tools: Bash(some-cli *) Bash(jq *)
---
```

### Constraints

| Field | Rule |
|---|---|
| `name` | 1-64 chars, lowercase letters/numbers/hyphens only, **must match folder name** |
| `description` | 10-1024 chars. Must say **WHAT** it does and **WHEN** to use it. Include realistic trigger keywords. Be "pushy" — agents err toward not triggering. |
| Body | Under 500 lines. Offload large docs to `references/` with explicit pointers. |
| Assets | Under 5MB each. |
| Optional fields | `license`, `compatibility`, `metadata`, `allowed-tools` |

### Writing Guide

- **Imperative form** for instructions ("Run X", not "You should run X").
- **Explain the why** — agents respond better to reasoning than rigid MUST/NEVER caps.
- **Include concrete examples** with realistic input/output, not abstract descriptions.
- For multi-domain skills, organize variants in `references/` and have SKILL.md point
  to the right file based on context.
- For large reference files (>300 lines), add a table of contents at the top.

### Description Quality Checklist

The description is the **sole trigger mechanism** for skill discovery. Bad descriptions = skill never activates.

- Does it explain what the skill does in the first sentence?
- Does it list specific scenarios/contexts where it should activate?
- Does it include keywords a user would actually say? (not just formal terms)
- Is it at least ~50 chars? Short descriptions fail to trigger.
- Would it avoid triggering on adjacent-but-wrong requests?

## Testing & Discoverability

Install from this repo:

```bash
npx skills add dvaJi/dot-skills
npx skills add dvaJi/dot-skills --skill <skill-name>
```

Test trigger quality by mentally checking the description against **realistic user
prompts** — not "generate image" but "I need a photo of a cat in space using flux
schnell, save it as cat.png". Simple one-liners often don't trigger skills at all
because agents handle them directly.

Opt out of install telemetry: `DISABLE_TELEMETRY=1`

## Do Not

- Commit secrets, API keys, or credentials into any skill file.
- Write descriptions shorter than ~50 chars — they won't trigger reliably.
- Exceed 500 lines in SKILL.md body — use `references/` for overflow.
- Edit `skills-lock.json` by hand — it's managed by `npx skills add/remove`.
- Leak personal/private context — this repo is public.
