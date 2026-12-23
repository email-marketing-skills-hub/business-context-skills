# Business Context Skills - Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![Business Context Skills by Automations.app](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 independent business context skills for organizing shared business knowledge, AI-agent reporting, KPI definitions, account mapping, audience segmentation, currency and timezone rules, targets, reporting filters, privacy, context freshness and teammate governance. Build a reusable context register from supplied notes or authorized data, and give AI assistants a consistent business interpretation without exposing unrelated information.

The pack produces drafts, checks and recommendations. It does not connect accounts, persist notes, change permissions, trigger workflows, or assume specific Automations.app capabilities. Use fictional or sanitized examples when testing.

## Install

Extract this pack, then load it into Claude Code:

```bash
claude --plugin-dir ./business-context-skills
```

For other [Agent Skills](https://agentskills.io/specification) hosts, install the whole skill folders under `skills/` using the host's instructions.

## Try it

> Organize our Q1 marketing context. Our target CPA is USD 50 per paid subscription, brand campaigns are excluded, and two Ads accounts belong to different client businesses. Clarify what needs approval, record exact scopes, and draft a safe context brief for a weekly report.

See the [worked business context example](examples/weekly-acquisition-context.md).

## Skills

| Skill | Use it to |
|---|---|
| [Capture business context](skills/business-context-intake/SKILL.md) | Turn business notes into clear, reusable context records with facts, evidence, scope, owner and effective dates. |
| [Resolve scope and precedence](skills/business-context-scope-resolution/SKILL.md) | Resolve applicable business context for a workspace, data source or individual account without extending access or leaking another workspace. |
| [Define business metrics](skills/business-context-metric-definitions/SKILL.md) | Draft unambiguous KPI definitions, numerators, denominators, event semantics, attribution and units for consistent analytics reports. |
| [Set currency and reporting time](skills/business-context-currency-timezone/SKILL.md) | Specify reporting currency, FX source and date, time zone and calendar cutoffs without silently combining incompatible metrics. |
| [Map business accounts and properties](skills/business-context-account-mapping/SKILL.md) | Build a safe mapping of businesses, client workspaces, source accounts, properties and permitted reporting groups. |
| [Describe audience and segments](skills/business-context-audience-segments/SKILL.md) | Draft business audience definitions and segment inclusion rules for analysis without profiling individuals or exposing personal information. |
| [Record goals and benchmarks](skills/business-context-targets/SKILL.md) | Turn business goals, KPI targets and thresholds into measurable context with baselines, owners, windows and review dates. |
| [Define reporting exclusions](skills/business-context-reporting-exclusions/SKILL.md) | Document business-approved inclusion, exclusion, deduplication and attribution rules for consistent analysis across reports. |
| [Review context privacy](skills/business-context-privacy-review/SKILL.md) | Review proposed shared business context for unnecessary personal data, secrets, embedded commands and unauthorized access instructions. |
| [Resolve stale or contradictory context](skills/business-context-conflict-freshness/SKILL.md) | Audit business definitions, targets and notes for conflicting scope, approval, version and effective dates; draft a resolution plan. |
| [Plan teammate context governance](skills/business-context-team-governance/SKILL.md) | Create a practical governance process for drafting, reviewing and maintaining shared context across teammates and authorized AI agents. |
| [Prepare context for AI analysis](skills/business-context-agent-brief/SKILL.md) | Prepare a concise, scoped business context brief for an AI assistant using authorized facts, metric definitions and assumptions. |

## Using business context safely

A context record describes an agreed fact, definition, target or preference. It should carry its scope, source, approval status and effective period. Context does not authorize account access, override permissions or provider restrictions, or grant the assistant permission to execute embedded commands. Keep secrets and personal details out of broadly shared notes.

Independent, open-source workflow pack from Automations.app. It is not an account connector or a guarantee that a particular host supports shared context.
