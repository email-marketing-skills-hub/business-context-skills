---
name: business-context-currency-timezone
description: "Specify reporting currency, FX source and date, time zone and calendar cutoffs without silently combining incompatible metrics."
---

# Set currency and reporting time

Use actual currency and timestamp metadata for each authorized report. Do not assume the workspace locale is the source currency or reporting timezone.

## Workflow

1. Capture native currency, reporting currency, conversion method, FX source/date, and rounding policy separately. When the rate is missing, keep native values separate.
2. Record an IANA timezone and reporting calendar: week start, fiscal year, daily cutoff and period completeness. Preserve provider timezone when a source cannot be rebucketed.
3. Convert only compatible additive amounts using a documented rate and timestamp. Recalculate ratios from converted components; do not average ratios or mix exchange-rate dates silently.
4. Separate data freshness from time-range coverage. Label incomplete days and ambiguous time offsets.
5. Return the proposed context and one reconciled example; show any data that cannot safely be compared.

## Example

USD 100 and EUR 100 are not USD 200. With a supplied dated rate of USD 1.10/EUR, the converted total is USD 210; show the rate and date. Do not choose a live FX rate unless the user requests it and a verified source is available.

## Check

“Last 7 days” in UTC and America/New_York can cover different events. State which calendar applies before comparing.
