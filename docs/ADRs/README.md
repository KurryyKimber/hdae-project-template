# Architecture Decision Records

This directory contains the project's Architecture Decision Records (ADRs). Each ADR records one consequential architectural decision, its context, the alternatives considered, the decision and its consequences.

## Ownership

The implementation agent drafts and maintains ADRs. The human approves consequential decisions and any change to an ADR's decision or status. The agent must not independently approve a proposed decision, invent rationale, or silently change an approved decision.

## Location and naming

Individual ADRs live in `docs/ADRs/` and use the following filename convention:

`ADR-0001-<kebab-case-title>.md`

Identifiers are zero-padded and increase monotonically.

## Status values

- `Proposed` — drafted and awaiting a human decision.
- `Accepted` — approved by the human.
- `Rejected` — considered and not adopted.
- `Superseded` — replaced by a later ADR.
- `Deprecated` — no longer recommended but not directly replaced.

Implementation state may be recorded in the ADR body or in this index. "Implemented" is not an approval status.

## Index

| ID | Title | Status | Date | Supersedes | Superseded by | Link |
|---|---|---|---|---|---|---|
| — | No ADRs recorded yet. | — | — | — | — | — |

## Content requirements

See `docs/HDAE-FRAMEWORK.md` §7 for the required ADR content and the approval process.

## Change process

A proposed decision remains `Proposed` until the human approves it. When a decision changes, the agent explains the implications, presents the proposed change and obtains approval before updating the decision's substance or status.
