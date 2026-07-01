# Human Writing — a Claude skill

A [Claude](https://claude.com/claude-code) skill that helps models write and
edit prose that reads as **human** rather than AI-generated. It turns
Wikipedia's [*Signs of AI
writing*](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) into
actionable rules: cut puffery, name your sources, use plain verbs, drop the
"rule of three", avoid *not-just-X-but-Y* parallelism and filler transitions,
and stop editorializing.

The skill activates automatically when you ask Claude to draft or revise
articles, essays, documentation, emails, blog posts, or any natural-language
text.

## What's in here

```
human-writing/
├── SKILL.md      # the skill: core habits, before/after fixes, revision checklist
└── reference.md  # full catalog of tells + the flagged-vocabulary list
```

## Install

### Claude Code

Copy the `human-writing` folder into your skills directory.

**Personal (all your projects):**

```bash
git clone https://github.com/blackprince001/human-writing-skill.git
mkdir -p ~/.claude/skills
cp -r human-writing-skill/human-writing ~/.claude/skills/
```

**Project-scoped (checked into a repo, shared with your team):**

```bash
mkdir -p .claude/skills
cp -r /path/to/human-writing-skill/human-writing .claude/skills/
```

Restart Claude Code (or start a new session). Confirm it loaded by asking
`/skills` or just requesting a draft — Claude will pull the skill in when the
task involves writing prose. You can also invoke it explicitly: *"use the
human-writing skill to revise this."*

### Claude Desktop / claude.ai

Upload the `human-writing` folder as a skill in **Settings → Capabilities →
Skills** (where available on your plan).

## How it works

`SKILL.md` holds the everyday guidance — nine core habits, each with a
before/after rewrite, plus a revision checklist. When more depth is needed,
Claude reads `reference.md`, which has the complete category-by-category catalog
and the full list of high-frequency "AI words".

The guiding idea: most AI tells are symptoms of empty content. The fix is rarely
a synonym swap — it's writing something that actually says a thing, in a plain
and specific voice. Do that and the tells disappear at the source.

## Attribution & license

Content is adapted from the English Wikipedia article
[*Wikipedia:Signs of AI writing*](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing),
licensed under [CC BY-SA
4.0](https://creativecommons.org/licenses/by-sa/4.0/). This skill is
redistributed under the same license.
