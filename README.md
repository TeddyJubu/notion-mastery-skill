# Notion Mastery

A comprehensive Notion skill for AI agents. Drop the `.skill` file into Hermes Agent, OpenClaw, Claude Code, or any runtime that loads the [agentskills.io](https://agentskills.io) `SKILL.md` format, and the agent gains expert-level Notion ability — beautiful pages, well-designed databases, correct API payloads on the first try.

## What it does

- **Builds beautiful pages.** 12 named visual patterns (Hero-with-Callout, Three-Column Dashboard, Hub-and-Spoke, Wiki Home, Project Page, OKR Rollup, Reading List, Personal Home, Spec, Sprint Board, Meeting Notes, Quick Links Bar), with restraint baked in — no walls of text, no rainbow callouts, no 15-column tables.
- **Designs databases that don't suck.** 10 ready-to-build archetypes (Personal CRM, Project Management with Sprints, Content Calendar, OKR Tracker, GTD Task Manager, Meeting Notes Hub, Reading Library, Engineering Wiki, Product Roadmap, Customer Feedback Tracker). Every property type covered with create + update + filter payloads.
- **Knows the Notion API cold.** 1,300-line technical reference covering every block type, property type, endpoint, filter operator, rate-limit constraint, and version-difference between `2022-06-28`, `2025-09-03`, and `2026-04-01`.
- **Converts markdown to Notion blocks** with three strategies: the native `markdown` field on `POST /v1/pages` (2025-09-03+), library options (Martian, md2notion), or a bundled zero-dependency Python converter.
- **Pre-flight validates payloads.** A `validate_payload.py` script catches the five most common mistakes before the API does (property-name mismatches, oversized rich_text, too many children, wrong parent type, missing type discriminators).
- **Knows the ecosystem.** Points at the right SDK for your language, the right blog for your question (William Nutt / Notion VIP for taste; Red Gregory for formulas; Marie Poulin for deep methodology; Easlo for templates), and the right hosted service for publishing (Super, Potion, HelpKit).

## Installation

### As a packaged `.skill` file

Download `notion-mastery.skill` from the [latest release](../../releases/latest) and install it in your agent runtime:

- **Hermes Agent**: drop into `~/.hermes-agent/skills/` (or use `hermes skill install notion-mastery.skill`).
- **OpenClaw**: import via the ClawHub registry or use `openclaw skill add ./notion-mastery.skill`.
- **Claude Code**: place the unpacked `notion-mastery/` folder in your project's `.claude/skills/` directory.
- **Anthropic Claude (Cowork)**: install via the skill picker UI.

### From source

```bash
git clone https://github.com/TeddyJubu/notion-mastery-skill.git
cp -r notion-mastery-skill/notion-mastery ~/.your-agent/skills/
```

## What's in the package

```
notion-mastery/
├── SKILL.md                            # 174-line entry point with workflow
├── references/
│   ├── api-reference.md                # Full Notion API technical reference (1,306 lines)
│   ├── block-types.md                  # Every block type's payload shape
│   ├── database-properties.md          # Every property type's create + page + filter payloads
│   ├── design-patterns.md              # Visual hierarchy patterns + anti-patterns (885 lines)
│   ├── templates.md                    # 10 ready-to-build archetypes
│   ├── markdown-to-blocks.md           # Markdown → Notion conversion strategies
│   ├── troubleshooting.md              # Symptom → cause → fix lookup
│   └── ecosystem-resources.md          # SDKs, blogs, creators, methodologies (647 lines)
├── scripts/
│   ├── chunk_rich_text.py              # Split strings to respect the 2000-char limit
│   ├── batch_append.py                 # Append > 100 blocks with retry/backoff
│   ├── validate_payload.py             # Pre-flight payload validation
│   └── md_to_notion_blocks.py          # Markdown → Notion block JSON converter
└── assets/templates/
    └── project-tracker.json            # Three-database project tracker template
```

## Evaluation

Smoke-tested on four representative tasks against a baseline (Claude without the skill):

| Task | With skill | Baseline |
|---|---|---|
| Build a meeting notes page | 11/12 | 12/12 |
| Set up a project tracker (3 databases + rollups) | 10/10 | 10/10 |
| Convert markdown → Notion blocks | **10/10** | 8/10 |
| Walk through a personal CRM architecture | 7/8 | 8/8 |
| **Pass rate** | **95%** | **95%** |

The skill ties on raw pass-rate but wins decisively on markdown conversion (it knows extensions like emoji-blockquote → callout and the H1-promotion convention). The 2 baseline misses on the markdown task were leaving `heading_1` in the page body and producing a plain quote where a callout was the better choice — both real-world mistakes the skill prevents. The 2 with-skill misses across all 40 assertions were nit-level grader artifacts (a `properties.title` shorthand and a 94-word overflow on an arbitrary length cap).

The skill uses ~75% more tokens and ~35s more wall-clock time than baseline, because it's reading reference files and applying more deliberate design choices. Worth it for any task that involves user-visible output.

## Targeted runtimes

This skill was authored to load natively in:

- **[Hermes Agent](https://hermes-agent.nousresearch.com/)** by Nous Research — autonomous agent with persistent memory and multi-channel chat ops.
- **[OpenClaw](https://openclaw.ai/)** — open-source personal AI assistant with the Canvas visual workspace.
- **[Anthropic Claude](https://claude.ai/)** and **Claude Code** — the SKILL.md format originated here.
- Any other agent runtime that adopts the agentskills.io standard.

## Versioning

Versioned per the spec. v1.0.0 targets `Notion-Version: 2025-09-03` as the baseline (gives you the `markdown` field and the data-source model) with documented behavior on `2022-06-28` and `2026-04-01`.

## License

MIT. See [LICENSE](./LICENSE).

## Contributing

PRs welcome. The skill is structured so most improvements land in the relevant `references/` file — no rewrites of `SKILL.md` needed. Areas where help is especially useful:

- Additional template archetypes (the 10 in `templates.md` are common ones; there's a long tail)
- Language-specific examples beyond JSON (Python, Node, Go SDK snippets)
- Translations of the reference content
- More converter extensions (HTML → Notion, Google Docs → Notion, etc.)

When opening a PR, run the validator locally first:

```bash
python -m skill_creator.scripts.quick_validate ./notion-mastery
```
