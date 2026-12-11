# rayan-claude-skills

A plugin marketplace holding a brand-building skill set for Claude —
marketing, copy, social, video production, image design and presentations.

## Install in Claude

Open **Plugins** in the Claude sidebar (claude.ai/plugins), click "+", choose
**Add from a repository**, and enter:

```
Rayan12396/rayan-claude-skills
```

Then install the **rayan-skills** plugin. Every skill below arrives at once.

Note: a marketplace is identified by its **repository** name, so this repo
can't be called `claude-skills` — that collides with other marketplaces
hosted in repos of the same name.

## What's inside

### Brand and strategy
| Skill | What it does |
| --- | --- |
| `brand-guidelines` | Colour systems, type scales, logo rules, tone-of-voice matrix; audits assets against them |
| `content-strategy` | Topic clusters mapped to funnel stages and search demand |
| `marketing-psychology` | 70+ behavioural models applied to a page, offer or campaign |
| `launch-strategy` | Readiness scoring and a phased launch plan by channel |
| `domain-name-brainstormer` | Domain ideas with availability checks across TLDs |

### Copy and content
| Skill | What it does |
| --- | --- |
| `copywriting` | Headlines, taglines, CTAs, landing and pricing copy, scored not guessed |
| `ad-creative` | Ad copy for Meta, LinkedIn, TikTok, RSA — validated against platform limits |
| `social-content` | Posts and threads shaped per platform |
| `content-research-writer` | Researched long-form with citations, hooks and outline iteration |
| `twitter-algorithm-optimizer` | Rewrites posts against X's open-source ranking signals |
| `competitive-ads-extractor` | Pulls competitors' ads from ad libraries to see what's working |

### Video production
| Skill | What it does |
| --- | --- |
| `video-director` | Start here — turns a brief or idea into a planned video |
| `video-beat-board` | Times every beat so a script actually fits its runtime |
| `video-animatic` | Builds animation and motion graphics in code, renders frame-exact MP4 |
| `video-conform` | Final mix, loudness normalisation, captions, checked export |
| `video-content-strategist` | Scripts, YouTube SEO, Reels/TikTok/Shorts pipelines |
| `cinematic-shot-prompting` | Camera-motion prompts for Runway, Kling, Luma, Sora |

### Images and design
| Skill | What it does |
| --- | --- |
| `canvas-design` | Original posters and visual art as PNG or PDF |
| `image-enhancer` | Sharpens and upscales images for decks, docs and social |
| `theme-factory` | 10 preset themes, or a generated one, applied across artifacts |
| `design-system` | Brand settings with WCAG AA palette validation |

### Presentations and pages
| Skill | What it does |
| --- | --- |
| `md-slides` | Markdown to a single-file HTML deck with presenter notes and print-to-PDF |
| `landing` | Premium single-file landing pages with GSAP and parallax |

### Placeholder
| Skill | What it does |
| --- | --- |
| `canvas` | Stub awaiting real content — safe to delete |

## Licensing

These skills come from two open-source projects, MIT and Apache-2.0
respectively. See `ATTRIBUTION/` for the notices and the full list of which
skill came from where.

## Add another skill

1. Make a folder under `plugins/rayan-skills/skills/`, lowercase-with-hyphens.
2. Put a `SKILL.md` in it with frontmatter:

```markdown
---
name: my-new-skill
description: One sentence saying when Claude should use this.
---

Instructions go here.
```

3. Commit and push. With auto-sync on, installed copies pick it up.

Skills are namespaced under the plugin, so a skill here is addressed as
`rayan-skills:md-slides`. Names only need to be unique within this plugin.

## Two names that must stay in sync

The `name` in `plugins/rayan-skills/.claude-plugin/plugin.json` and the `name`
of that plugin's entry in `.claude-plugin/marketplace.json` must be identical,
or installs fail with `Plugin "<name>" not found in marketplace`.

Plugin names must not start with `claude-`, `anthropic-`, `anthropics-` or
`cc-plugin-` — those are reserved. The repository name is unrestricted by that
rule, but still has to be unique across the marketplaces you add.

## Publishing updates

Push to `main`. Bump `version` in `plugin.json` when you want existing
installs to move to the new copy.
