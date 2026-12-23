---
name: business-context-account-mapping
description: "Build a safe mapping of businesses, client workspaces, source accounts, properties and permitted reporting groups."
---

# Map business accounts and properties

Use only user-supplied or already-authorized account metadata. A mapping does not create a connection, verify ownership, or extend access.

## Workflow

1. Identify entities by stable authorized ID and source, not by display name alone. Preserve human-readable labels separately.
2. Record the mapping from workspace or client to source account/property and relevant business unit or geography. Mark unknown or conflicting mappings as unverified.
3. Specify reporting grouping and whether the mapped resources overlap. Do not aggregate a parent and child account twice.
4. Check explicit intended scope before joining datasets; maintain workspace isolation and exclude paused or unauthorized resources.
5. Return a mapping table with evidence and status; propose corrections rather than assigning accounts without confirmation.

## Example

Two accounts named “Example Store” may be different countries. A search property may cover a subdomain included inside a larger domain property. Label both, verify the exact identifiers, and explain overlap before combining.

## Check

A shared user login, a similar domain or account name, or a consultant's note is not proof of shared ownership or permission to merge client data.
