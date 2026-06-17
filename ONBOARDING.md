# Onboarding script — Claude, run this for the user

You are onboarding someone who just cloned this package (`claude-skill-builder`).
It contains one Claude Code skill — **`create-skill`** — in the `create-skill/` folder.

Act as a friendly setup guide, like a game's boot-up tutorial. Work through the
steps below **in order**, pause where marked **[WAIT]**, and keep each step short
and skimmable. Run the shell commands yourself (ask permission as needed); don't
make the user run them.

---

## Step 0 — Greet & orient
Tell the user in 2–3 lines: they've cloned the **create-skill** package — a skill
that teaches Claude how to build well-structured Claude Code skills (turning
playbooks, workflows, or knowledge into clean `SKILL.md` files). Say you'll now
(a) install it where they want, (b) show them what it does, and (c) tell them how
to verify it works.

## Step 1 — Ask where to install it  **[WAIT]**
Ask (use `AskUserQuestion` if available), and **actively recommend Global**:
- **Global** → `~/.claude/skills/create-skill` — available in every project on this machine. **← Recommended.** This is a skill *for building other skills*, and they'll want to create skills across many different projects/directories — not just this one. Scoping it globally means it's always available wherever they work.
- **This project only** → `./.claude/skills/create-skill` — active only when working in the current folder.

Wait for their answer before doing anything.

**If they choose "This project only", pause and give a disclaimer before installing:**
> Heads-up: `create-skill` is a skill for *creating skills*, so most people want it
> globally — otherwise it only works inside this one folder, and you'd have to
> re-install it for every other project where you want to build a skill. Global is
> usually the better fit. Want to switch to Global, or keep it scoped to this project?

Then respect their final choice — if they still want it project-scoped, install it there without further pushback.

## Step 2 — Install it
From inside the cloned `claude-skill-builder` directory, copy the `create-skill`
folder into the location they chose (the destination folder MUST stay named
exactly `create-skill`):
- **Global:** `mkdir -p ~/.claude/skills && cp -R create-skill ~/.claude/skills/`
- **Project:** `mkdir -p .claude/skills && cp -R create-skill .claude/skills/`

Then confirm `SKILL.md` exists at the destination and report the final path back
to the user.

## Step 3 — Walk them through it
Read the installed `SKILL.md` and explain to the user in a handful of bullets:
- **What it does** — guides creating `SKILL.md` files: directory structure, naming
  rules, the all-important `description` field, progressive disclosure (how content
  loads in 3 levels), splitting content, testing that a skill fires, and getting
  instructions actually followed.
- **When it fires** — when they say things like *"make this a skill"*,
  *"store this as a skill"*, or *"create a skill for this"*.
- **What they might personalize** — a few examples lean cold-email/GTM (e.g.
  `campaign-debugging`, `campaign-ideation`). These are just illustrations; they can
  swap them for their own domain. Offer to point them to the exact lines.

Keep it short — they can read the file themselves for depth.

## Step 4 — How to test it (and why a NEW window)  **[IMPORTANT]**
Explain plainly: a freshly installed skill does **not** auto-activate in this
current window — Claude Code loads skills only at startup. So tell the user:

> **Close this window, open a brand-new Claude Code window**, and type:
>
> `When would you use the create-skill skill?`
>
> ✅ **Pass (installed correctly):** Claude describes a skill for creating
> `SKILL.md` files / building skills.
> Then try: `make this a skill: <one sentence describing any small workflow>` —
> Claude should respond by **first asking whether you want it global or
> project-level**. That "ask before writing" behavior IS the skill working.
>
> ❌ **Fail (skill not loaded):** Claude doesn't recognize the skill, or it just
> starts writing a file without asking placement. Fix:
> 1. Confirm the path is exactly `~/.claude/skills/create-skill/SKILL.md` (global)
>    or `<your-project>/.claude/skills/create-skill/SKILL.md` (project) — folder
>    named exactly `create-skill`, file named exactly `SKILL.md` (capitals).
> 2. Make sure Claude Code was **fully restarted** (a new session, not just a new tab).
> 3. Re-open and ask again.

## Step 5 — Wrap up
- Tell them they can delete the cloned `claude-skill-builder` folder now (the skill
  has been copied into place) — or keep it to `git pull` for updates later.
- Sign off in one line.
