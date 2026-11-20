## What this file is

This is the project's single record of conflicts, gaps and open decisions, from Stage 0 to Stage 9. The PRD and the design README could not foresee everything. As the project is built, new contradictions, missing information and undecided questions appear, and they are recorded here instead of being scattered across chats and reports.

- **Conflict:** two sources disagree (PRD, design README, AGENTS.md, other docs, or the real state of the repo or environment).
- **Gap:** something the work needs is not specified anywhere.
- **Open decision:** a choice with more than one reasonable answer that only the human can make.

A risk belongs in `docs/ENGINEERING-REGISTERS/RISK-REGISTER.md`. It appears here only when it needs a decision, with a pointer to the register entry.

## Rules for the implementation agent

1. Read this file in full before every task, after the documents above it in the AGENTS.md reading order.
2. **Decided and Superseded items are binding.** Follow them as constraints. Do not reopen them, work around them or quietly act against them. If you think a Decided item is wrong or has become unworkable, report it as a proposed new item that cites its ID. Do not act on your view.
3. **Open items are not yours to settle.** Do not choose an answer, implement an assumed answer, or build on an Open item. If a task depends on an Open item, stop and report which item and why.
4. If a task's instructions conflict with a Decided item, stop and report the conflict. Do not pick a side.
5. Where the PRD and the design README disagree, the PRD wins on requirements and the design README wins on looks (PRD CV-4). If those two rules do not settle it, report it. Do not resolve it yourself.
6. **Report before recording.** When you find a new conflict, gap or open decision, do not add it to this file. Put it in your task report under "Proposed CONFLICTS.md entries" and wait for the human to approve it. Each proposed entry states: what you found and where (file and line), why it matters to the current task, the options with trade-offs, your recommendation, and which stage you think should resolve it.
7. **You never change a Status or a Decision.** Only the human decides. You may edit this file only when a task explicitly names it and names the lines you may change.
8. A new item that affects the current task blocks that part of the task until the human decides. Say so in the report, and continue only with work that does not depend on it.

## Rules for the planning partner (Claude)

1. Work only on items tagged with the CURRENT stage. Do not raise, ask about, or recommend answers for items tagged with any other stage.
2. At the start of a stage, list that stage's Open items. For each, give the options, the trade-offs and a recommendation, then ask for the human's decision.
3. Do not reopen Decided or Superseded items unless the human asks.
4. If a later-stage item genuinely blocks the current stage, say so once, explain the dependency, and ask only what is needed to unblock.
5. After each decision, give the human the exact lines to paste into this file.
6. New items found by the planning partner are proposed to the human in the chat. They enter this file only after the human approves.

## Rules for the human

Paste this file at the start of every stage chat. After deciding an item, fill in its "Decision" line and change its status. Re-paste the updated file at the start of the next stage. The human writes only `ENGINEERING-KNOWLEDGE.md` by hand. The agent writes the ADRs and the other registers, and the human reviews them before committing.

Decisions that shape architecture are marked "ADR candidate". ADRs and registers are drafted by the agent from facts the human gives it, and the human reviews them before commit. The only file the human writes by hand is `ENGINEERING-KNOWLEDGE.md`. The planning chat does not write repository files; it writes the agent tasks.

**IDs:** `S<stage>-<number>` for items in a stage section (for example S2-03). Items awaiting triage sit in "Discovered during a stage" with a `D-<number>` ID until the human moves them into a stage.

**Status values:** Open, Decided, Superseded.
