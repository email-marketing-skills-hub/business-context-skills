---
name: business-context-reporting-exclusions
description: "Document business-approved inclusion, exclusion, deduplication and attribution rules for consistent analysis across reports."
---

# Define reporting exclusions

Report exclusions alter interpretation, not access rights. Use explicitly approved rules and the source's actual filterable fields. Never infer a sensitive attribute or exclude inconvenient data to improve a result.

## Workflow

1. Enumerate the population and intended reporting question. Identify the field or event used by each inclusion or exclusion.
2. Record the exact rule, whether it is applied before or after aggregation, precedence and any approved exceptions.
3. Check availability and semantics of the field in each source. If a rule cannot be applied reliably, mark the report partially filtered or provide separate unfiltered data.
4. Validate using a small example with included, excluded and unknown records. Document what happens to null classifications and overlapping exclusions.
5. Return the proposed rule set and effect on report interpretation. Do not mutate campaigns, source data or audience membership.

## Example

Exclude campaigns explicitly classified as branded from acquisition spend. Unknown classification remains separately reported; a campaign name containing the brand is not proof unless an approved naming rule says so.

## Check

If spend excludes brand traffic, the corresponding conversion numerator/denominator must use compatible filters or the CPA is not comparable.
