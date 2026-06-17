# create-skill

A Claude Code skill that teaches Claude how to **build skills** — so you can turn any playbook, workflow, or piece of knowledge into a clean `SKILL.md` instead of hand-writing one. Just say *"make this a skill"* and it takes over.

## Install it (self-installing)

Open Claude Code and paste it this exact message:

> Clone https://github.com/gtm-shaan/claude-skill-builder, then read its ONBOARDING.md and follow it to set me up.

That's it. Claude clones the repo, asks where you want it (global vs project), installs it, walks you through what it does, and tells you how to verify it works.

## What this skill gives you

- **The framework for a well-drafted `description` field** — the one line that decides whether a skill fires when you want it to.
- **Progressive disclosure** — how content loads in 3 levels so a skill doesn't bloat your context.
- **Naming + structure rules that actually matter**, and *why* each one exists.
- **How to test that a skill fires** (and how to fix it when it doesn't).

## What's inside

```
claude-skill-builder/
├── ONBOARDING.md        # the setup script Claude performs in your terminal
└── create-skill/
    └── SKILL.md         # the skill itself
```

## One thing to note

Skills only load at **Claude Code startup** — so after it installs, open a fresh window before you test it. The folder must stay named exactly `create-skill` and the file exactly `SKILL.md` (capitals matter).
