## What this file is

This is the project's single record of conflicts, gaps and open decisions, from Stage 0 to Stage 9. The PRD and `docs/ARCHITECTURE.md` could not foresee everything. As the project is built, new contradictions, missing information and undecided questions appear, and they are recorded here instead of being scattered across chats and reports.

- **Conflict:** two sources disagree (PRD, `docs/ARCHITECTURE.md`, AGENTS.md, other docs, or the real state of the repo or environment).
- **Gap:** something the work needs is not specified anywhere.
- **Open decision:** a choice with more than one reasonable answer that only the human can make.

A risk belongs in `docs/ENGINEERING-REGISTERS/RISK-REGISTER.md`. It appears here only when it needs a decision, with a pointer to the register entry.

General documentation ownership is defined in `AGENTS.md` and `docs/HDAE-FRAMEWORK.md`. This file is maintained by the implementation agent; the human makes the decisions and approves status changes.

## Rules for the implementation agent

1. Read this file in full before every task, after the documents above it in the AGENTS.md reading order.
2. **Decided and Superseded items are binding.** Follow them as constraints. Do not reopen them, work around them or quietly act against them. If you think a Decided item is wrong or has become unworkable, report it as a proposed new item that cites its ID. Do not act on your view.
3. **Open items are not yours to settle.** Do not choose an answer, implement an assumed answer, or build on an Open item. If a task depends on an Open item, stop and report which item and why.
4. If a task's instructions conflict with a Decided item, stop and report the conflict. Do not pick a side.
5. Where the PRD and `docs/ARCHITECTURE.md` disagree, the PRD wins on requirements and the architecture documentation wins on design and implementation detail. If those rules do not settle it, report it. Do not resolve it yourself.
6. **Report before recording.** When you find a new conflict, gap or open decision, do not add it to this file until the human approves it. Put it in your task report under "Proposed CONFLICTS.md entries". Each proposed entry states: what you found and where (file and line), why it matters to the current task, the options with trade-offs, your recommendation, and which stage you think should resolve it. After the human approves an entry, you may record it.
7. **Only the human decides.** Never independently change a Decision or Status. You may record an explicitly communicated human decision and update the corresponding status after that decision. You may maintain this file as part of your normal documentation duties. Preserve the human's wording or accurately summarise it; do not invent rationale. If a decision is ambiguous, ask and do not infer approval.
8. A new item that affects the current task blocks that part of the task until the human decides. Say so in the report, and continue only with work that does not depend on it.

## Rules for the planning partner (Claude)

1. Work only on items tagged with the CURRENT stage. Do not raise, ask about, or recommend answers for items tagged with any other stage.
2. At the start of a stage, list that stage's Open items. For each, give the options, the trade-offs and a recommendation, then ask for the human's decision.
3. Do not reopen Decided or Superseded items unless the human asks.
4. If a later-stage item genuinely blocks the current stage, say so once, explain the dependency, and ask only what is needed to unblock.
5. After each decision, provide the human with the exact decision wording for approval. Do not ask the human to hand-edit this file; the implementation agent records the approved wording.
6. New items found by the planning partner are proposed to the human in the chat. After the human approves an item, the implementation agent records it.
7. The planning partner does not write repository files; it writes the agent tasks. This restriction applies to the planning partner, not the implementation agent.

## Rules for the human

Ensure this file is included at the start of every stage chat. Make each decision and confirm the wording and status; the implementation agent records them. Review the agent's entries for accuracy.

The human personally authors and maintains only `docs/ENGINEERING-REGISTERS/ENGINEERING-KNOWLEDGE.md`. The implementation agent maintains this file and the other project documentation.

Decisions that shape architecture are marked "ADR candidate". The agent records the approved decision and creates or updates the ADR under `docs/ADRs/`.

**IDs:** `S<stage>-<number>` for items in a stage section (for example S2-03). Items awaiting triage sit in "Discovered during a stage" with a `D-<number>` ID until the human moves them into a stage.

**Status values:** Open, Decided, Superseded.
