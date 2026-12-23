---
name: business-context-audience-segments
description: "Draft business audience definitions and segment inclusion rules for analysis without profiling individuals or exposing personal information."
---

# Describe audience and segments

Work with aggregate, fictional or appropriately sanitized examples. Do not create a segment, import subscribers or infer sensitive characteristics from behavior.

## Workflow

1. Describe the business-relevant audience (e.g., new trial users, returning customers), its purpose and approved eligibility criteria.
2. State event requirements, time window, exclusions, consent relevance, and whether the definition is person-, account-, or session-level.
3. Identify source-of-truth fields, unknown values and overlap between segments. Decide whether segments are mutually exclusive or can overlap.
4. Use cohort counts or approved aggregates to validate the definition. Distinguish an inferred audience label from a confirmed transactional event.
5. Return a reviewable context record and examples that avoid personal details; flag any use requiring separate permission or a privacy review.

## Example

“Active subscriber” could mean a currently paid product subscription; it is not equivalent to marketing email permission. Record the exact event and treat the latter as an independent consent field.

## Check

Do not infer health, race, religion, political beliefs or other sensitive traits. Keep audience descriptions at the minimum useful aggregate level.
