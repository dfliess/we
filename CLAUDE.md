# we plugin

Claude Code plugin for team engineering workflow. Four skills: `/we:grill` (domain modeling), `/we:setup` (project initialization), `/we:onboard` (new-engineer onboarding), and `/we:new` (project from a base). Two commands: `/we:handoff` (session handoff doc) and `/we:update` (new version of the base).

## Structure

```
skills/
├── grill/          # Domain modeling sessions
│   ├── SKILL.md
│   ├── CONTEXT-FORMAT.md
│   └── ADR-FORMAT.md
├── setup/          # Project initialization
│   └── SKILL.md
├── onboard/        # New-engineer onboarding
│   └── SKILL.md
└── new/            # Project from a base (asks, then waits for a yes → skill)
    └── SKILL.md
commands/
├── handoff.md      # Session handoff doc (one-shot, not interactive → command, not skill)
└── update.md       # New version of the base in a project (one-shot; stops on conflicts)
```

## Rules

- Skills must be interactive (back-and-forth with user). If it can be a CLAUDE.md instruction, it shouldn't be a skill.
- Don't duplicate built-in Claude Code features (/code-review, /debug, /simplify).
- Keep skills under 100 lines. If a skill needs more, it's doing too much.
- `/we:new` and `/we:update` point to the base's README for the steps. Don't copy them here: they would drift.
- This repo is public. Don't name private projects, customers, people or local paths; `dfliess/we-base` is the only private repo it may name.
- Template content in skills should be minimal and adaptable, not rigid.
