# claude-skills

A plugin marketplace holding custom Claude skills, installable straight from
this repository.

## Install in Claude

Open **Plugins** in the Claude sidebar (claude.ai/plugins), click "+", choose
to add a marketplace from a repository, and enter:

```
Rayan12396/claude-skills
```

Then install the **rayan-skills** plugin from it. Every skill in the plugin
arrives at once.

## Layout

```
.
├── .claude-plugin/
│   └── marketplace.json          <- the catalogue
└── plugins/
    └── rayan-skills/
        ├── .claude-plugin/
        │   └── plugin.json       <- the plugin manifest
        └── skills/
            └── canvas/
                └── SKILL.md      <- one folder per skill
```

## Add another skill

1. Make a new folder under `plugins/rayan-skills/skills/`, named in
   lowercase-with-hyphens.
2. Put a `SKILL.md` in it.
3. Give it frontmatter with `name` (matching the folder) and `description`:

```markdown
---
name: my-new-skill
description: One sentence saying when Claude should use this.
---

Instructions go here.
```

4. Commit and push. Installed copies pick it up on the next update.

Skills are namespaced under the plugin, so a skill here is `rayan-skills:canvas`.
Names only need to be unique within this plugin, not across the whole account.

## Two names that must stay in sync

The `name` in `plugins/rayan-skills/.claude-plugin/plugin.json` and the `name`
of that plugin's entry in `.claude-plugin/marketplace.json` must be identical.
If they drift apart, installs fail with
`Plugin "<name>" not found in marketplace`.

Plugin names must not start with `claude-`, `anthropic-`, `anthropics-` or
`cc-plugin-` — those are reserved. (The *repository* name is unrestricted,
which is why this repo can be called `claude-skills` while the plugin inside
it is called `rayan-skills`.)

## Publishing updates

Push to `main`. Bump `version` in `plugin.json` when you want existing
installs to move to the new copy.

## Validating locally (optional)

With Claude Code installed:

```bash
claude plugin validate ./plugins/rayan-skills
claude plugin validate .
```
