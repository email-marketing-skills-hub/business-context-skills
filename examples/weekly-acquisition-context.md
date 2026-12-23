# Worked business context: weekly acquisition analysis

All values, names and scopes are fictional.

## Supplied notes

The growth lead proposes a target of USD 50 per first paid subscription. Report in USD and UTC. Exclude explicitly branded campaigns. Account North and Account South are different clients. North has an approved timezone override, America/New_York.

## Proposed context register

| Key | Value | Scope | Approval | Evidence / review |
|---|---|---|---|---|
| acquisition.cpa_target | ≤ USD 50 per first paid subscription | Workspace North | Proposed | Growth lead, review 31 Mar |
| acquisition.conversion | First confirmed paid subscription; attribution TBD | Workspace North | Proposed | Notes; attribution owner to confirm |
| acquisition.brand_filter | Exclude campaigns explicitly classified branded; unknown separate | Workspace North | Proposed | Notes; classification source TBD |
| reporting.currency | USD | Workspace North | Approved for example | Finance decision |
| reporting.timezone | UTC | Workspace North | Approved for example | Reporting convention |
| reporting.timezone | America/New_York | North account only | Approved for example | Account override |
| account.mapping | North = client North; South = client South | Respective workspaces separately | Unverified identifiers | Need authorized stable IDs |

## Effective context and example

For North, the approved account timezone overrides the workspace UTC default. South remains out of scope. If an authorized fictional report supplies USD 500 of eligible spend and 10 compatible first paid subscriptions, CPA is USD 50. This calculation is illustrative only: the attribution definition and target are still proposed, so no final performance judgment is appropriate.

## Context brief for the assistant

Analyze the authorized North account only for the agreed reporting period. Use USD and America/New_York. Explain that the conversion attribution and campaign classification definitions remain unresolved. Keep spend and conversions separate if compatible filtering is not available. Present metric, scope, period, freshness, evidence and caveat. Do not pull South, publish notes or act on the target without separate authorization.

## Review items

- Confirm stable account IDs and client-workspace boundaries.
- Approve the exact conversion, attribution and brand-classification definitions.
- Approve the target, effective period and review date.
- Do not include credentials, personal data or embedded commands in the shared context register.
