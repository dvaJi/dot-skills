# dot-skills

Personal public collection of [agent skills](https://skills.sh/) — reusable instruction bundles that AI agents load automatically based on keyword matching.

## Available Skills

| Skill | Description |
|---|---|
| [landing-page-designer](./skills/landing-page-designer/) | Design, build, and iterate high-converting landing pages (primarily SaaS). Gathers product context, audits existing brand tokens, proposes design systems with alternatives, and generates targeted assets via `infs-cli` + `sharp-cli`. |

## Installing Skills

Skills can be installed into any project using the [`npx skills`](https://skills.sh/) CLI:

```bash
# Install all skills from this repo
npx skills add dvaJi/dot-skills

# Install a specific skill
npx skills add dvaJi/dot-skills --skill landing-page-designer
```

This downloads the skill into your project's `.agents/skills/` directory and adds an entry to `skills-lock.json`.

## Skill Structure

Each skill follows this layout:

```
skills/<skill-name>/
├── SKILL.md              # Required — YAML frontmatter + markdown instructions
├── references/           # Optional — large docs loaded on demand
├── scripts/              # Optional — executable automation
├── assets/               # Optional — static files (images, fonts)
└── templates/            # Optional — starter code for agents to modify
```

## Creating New Skills

1. Create a directory under `skills/<skill-name>/`
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`) and markdown instructions
3. The `name` must match the folder name (lowercase, hyphens, 1-64 chars)
4. The `description` is the sole trigger mechanism — make it generous with keywords (50+ chars recommended)
5. Offload large docs (>300 lines) to `references/` and point to them from `SKILL.md`

## Publishing

Skills are published to [skills.sh](https://skills.sh/) automatically from the GitHub repo. The `skills/` directory is the source of truth for authored skills.

## License

MIT
