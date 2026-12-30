![Void Vera Studio Banner](https://raw.githubusercontent.com/voidvera/.github/main/assets/void-vera-banner.svg)

# Void Vera Studio

Local-first Obsidian plugins, native `.base` schemas, JSON Canvas 1.0 blueprints, and academic vault tooling built for people who treat plain Markdown files as permanent infrastructure.

Every repository here ships with zero telemetry, zero remote API lock-in, and full MIT source. Browse the complete plugin catalog at [voidvera.com](https://voidvera.com/), grab ready-to-open [Starter Vaults](https://voidvera.com/starter-vaults/), read technical [Vault Guides](https://voidvera.com/guides/), or explore the community index at [awesome-obsidian-bases](https://github.com/void-vera/awesome-obsidian-bases).

## Star-Magnet Cookbooks and Blueprints

Runnable recipes, benchmark generators, and zero-overlap canvas layouts designed to drop straight into an existing Obsidian vault.

| Repository | Focus | Inside the Repo |
| --- | --- | --- |
| [obsidian-dataview-to-bases-cookbook](https://gitlab.com/void-vera/obsidian-dataview-to-bases-cookbook) | Bases Migration | 60+ exact Dataview DQL and DataviewJS to native `.base` YAML recipes plus 6 runnable templates |
| [obsidian-json-canvas-blueprints](https://gitlab.com/void-vera/obsidian-json-canvas-blueprints) | JSON Canvas 1.0 | 15 zero-overlap architecture, SRE, UX, and research `.canvas` blueprints |
| [obsidian-academic-research-stack](https://gitlab.com/void-vera/obsidian-academic-research-stack) | Academic Workflows | Local-first Zotero, BibTeX, PRISMA screening, meta-analysis, IRB ethics, and grant milestone templates |
| [obsidian-vault-hygiene-benchmarks](https://gitlab.com/void-vera/obsidian-vault-hygiene-benchmarks) | Large-Vault Scale | Synthetic 10,000-note benchmark generator, YAML schema audit views, and indexing tuning guides |
| [obsidian-bases-finance-pack](https://gitlab.com/void-vera/obsidian-bases-finance-pack) | 5 runnable Bases finance templates (33 formulas, 16 views) for MRR, runway, LTV/CAC, variance, and sales comp | MIT |
| [obsidian-bases-engineering-os](https://gitlab.com/void-vera/obsidian-bases-engineering-os) | 5 runnable Bases engineering templates (15 formulas, 16 views) for DORA, tech debt, ADRs, SLOs, and releases | MIT |

## Flagship Obsidian Plugins

Five core plugins built around native Obsidian Bases, task frontmatter pipelines, and local citation graphs.

| Plugin | Primary Job | Core Surface |
| --- | --- | --- |
| [bases-milestone-roadmap](https://gitlab.com/void-vera/bases-milestone-roadmap) | Horizontal milestone roadmaps from Bases start and due dates | Computes schedule slack and flags overdue deliverables |
| [bases-dataview-migrator](https://gitlab.com/void-vera/bases-dataview-migrator) | Converts Dataview TABLE and LIST blocks into `.base` views | Rewrites inline `key:: value` fields into typed YAML frontmatter |
| [bases-task-bridge](https://gitlab.com/void-vera/bases-task-bridge) | Aggregates Markdown checklist items into frontmatter properties | Exposes due dates, overdue counts, and completion ratios to Bases |
| [bases-formula-inspector](https://gitlab.com/void-vera/bases-formula-inspector) | Audits and validates `.base` filter expressions and formulas | Explains evaluation trees and catches broken property references |
| [academic-citation-graph](https://gitlab.com/void-vera/academic-citation-graph) | Maps internal `@citekey` and wikilink citations across literature notes | Surfaces foundational papers, citation hubs, and orphan references |

## Verification Pipeline

![Verification Pipeline](https://raw.githubusercontent.com/voidvera/.github/main/assets/quality-pipeline.svg)

Every plugin follows a strict five-stage release path before a tag is pushed. Business logic lives in pure TypeScript modules under 30 KB with zero Obsidian DOM coupling so parsers, date math, and YAML transforms run directly under Vitest with 200+ assertions and mutation checks. Static gates enforce zero ESLint and Obsidian review-bot warnings. Before release, each bundle boots inside live Obsidian v1.16.2 over Chrome DevTools Protocol against a real fixture vault to verify command registration, file writes, and cleanup on unload.

## Studio Index and Resources

| Resource | Destination | What You Get |
| --- | --- | --- |
| Studio Home | [voidvera.com](https://voidvera.com/) | Searchable index of 270 audited Obsidian plugins and release notes |
| Starter Vaults | [voidvera.com/starter-vaults/](https://voidvera.com/starter-vaults/) | 12 downloadable local-first vaults prewired with Bases and Canvas |
| Technical Guides | [voidvera.com/guides/](https://voidvera.com/guides/) | 100 zero-slop field manuals on YAML schemas, Bases formulas, and vault speed |
| Awesome Bases | [github.com/void-vera/awesome-obsidian-bases](https://github.com/void-vera/awesome-obsidian-bases) | Curated directory of native Obsidian Bases plugins, views, and specs |

## License

All repositories in this studio are released under the MIT License. See [LICENSE](LICENSE) for full terms.
