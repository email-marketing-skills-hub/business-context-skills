---
name: business-context-metric-definitions
description: "Draft unambiguous KPI definitions, numerators, denominators, event semantics, attribution and units for consistent analytics reports."
---

# Define business metrics

Use the stated business model and authorized data dictionary. Distinguish a platform metric from a business-defined metric. Never assume similarly named fields are comparable.

## Workflow

1. Record metric name, purpose, numerator, denominator (if applicable), unit, event definition, attribution window/model and aggregation level.
2. Specify inclusions/exclusions, data source of record and treatment of refunds, duplicates, nulls, zero denominators and late data.
3. Identify compatibility constraints for comparisons across accounts or platforms. A missing field must be marked unavailable, not silently approximated.
4. Add formula and one small worked calculation with fictional data. Record the owner and version date.
5. Return a proposed definition that can be reviewed by the metric owner. Apply it only where the necessary fields and rights exist.

## Example

Paid-subscription CPA = eligible acquisition spend / distinct eligible first paid subscriptions whose attribution follows the approved rule. Spend USD 500 and 10 subscriptions = USD 50. A zero denominator produces undefined CPA, not zero.

## Check

Clicks, leads, trial starts and paid subscriptions are different events. Do not reinterpret one as another to make a report match a target.
