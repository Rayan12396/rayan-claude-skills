# Attribution

Skills in `plugins/rayan-skills/skills/` are a curated selection taken from two
open-source projects. Both licences permit redistribution; their notices are
kept here as required.

## alirezarezvani/claude-skills — MIT

Copyright (c) 2025 Alireza Rezvani
Full licence text: `LICENSE-alirezarezvani-MIT.txt`
Source: https://github.com/alirezarezvani/claude-skills

Skills taken from this project:

- ad-creative
- brand-guidelines
- cinematic-shot-prompting — originally by Peng Guo
  (https://github.com/287523023qq-hue), MIT, distributed within that project
- content-strategy
- copywriting
- design-system
- landing
- launch-strategy
- marketing-psychology
- md-slides
- social-content
- video-animatic
- video-beat-board
- video-conform
- video-content-strategist
- video-director

## awesome-claude-skills — Apache-2.0

Licensed under the Apache License, Version 2.0.
Full text: https://www.apache.org/licenses/LICENSE-2.0
Source: https://github.com/

Note: that project states individual skills may carry their own licences;
check a skill's own folder before redistributing it further.

Skills taken from this project:

- canvas-design
- competitive-ads-extractor
- content-research-writer
- domain-name-brainstormer
- image-enhancer
- theme-factory
- twitter-algorithm-optimizer

## Not from either project

- `canvas` — a placeholder written for this repo, pending real content.

## Changes made

The skill folders were copied with their bundled scripts and reference files.
Each now sits directly under `plugins/rayan-skills/skills/<name>/` rather than
inside its original plugin. No `SKILL.md` content was edited.

Two reductions were made so the marketplace would sync:

- `canvas-design`: the bundled font set was cut from 54 TTF files to 8
  (one representative face per category), with the OFL notices for the
  retained families kept. The skill fetches other fonts when it needs them.
- `cinematic-shot-prompting`: its own `.claude-plugin/plugin.json` was
  removed. In its source project the skill was also packaged as a standalone
  plugin; kept here, that manifest would nest a plugin inside this one.
