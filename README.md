# Human-Directed Agentic Engineering (HDAE)

A reusable project template for applying Human-Directed Agentic Engineering (HDAE) to software development.

HDAE is a development approach in which AI agents handle implementation while the human remains actively involved in planning, architectural decisions, code review, verification and approval.

The goal is to accelerate software development without sacrificing understanding, engineering discipline or control over the implementation process.

## Getting Started

1. Create a new repository using this template.
2. Review `AGENTS.md` and the documentation in `docs/`.
3. Define your project requirements in `PRD.md`.
4. Use the implementation prompts below to coordinate your LLM and the agent/agents of your choice.

## Implementation Workflow

The workflow involves two main prompts:

- **LLM Implementation Prompt:** Establishes the LLM's role as your HDAE planning partner, architecture adviser and technical reviewer.
- **Agent Planning Prompt:** Instructs the OpenCode Plan Agent or any agentic harness of your choice (eg Claude Code, Codex, Grok Build, DeepSeek Harness etc) to inspect the project and produce an actionable implementation plan for the Build Agent. This prompt is meant to be attached with the instructions from the LLM, then the agent reads both and outputs an implementation plan.

The resulting plan is reviewed and approved before being passed to the Build Agent for implementation.

## Implementation Prompts

### 1. LLM Implementation Prompt

I'm using OpenCode (or the agent harness of your choice) as my implementation environment.

The implementation will be handled by an agent of my choice within OpenCode. The agent can inspect my local repository, read and modify files, execute terminal commands, and run tests, depending on its configured permissions.

You are my HDAE planning partner, architecture adviser and technical reviewer.

When preparing implementation tasks:
- Write clear, self-contained instructions that I can directly paste into OpenCode.
- Identify the relevant project files and documentation the agent must read.
- Specify the expected outcome and acceptance criteria.
- Define constraints and things the agent must not change.
- Include testing and verification requirements.
- Identify decisions that require my approval.
- Avoid asking the implementation agent to make unapproved architectural decisions.

Assume the project-level AGENTS.md, HDAE framework and Git workflow are already available to the OpenCode agent.

Do not give me vague suggestions. Give me actionable implementation instructions.

**Project documentation provided for reference:**

- `docs/GIT-WORKFLOW.md` — Version-control conventions and procedures.
- `docs/HDAE-FRAMEWORK.md` — The project's HDAE methodology.
- `PRD.md` — Approved project objectives and requirements.


### 2. OpenCode Agent Planning Prompt

Read `AGENTS.md` and all relevant project documentation before proceeding.

Analyse the implementation instructions below and inspect the existing codebase.

Your task is to produce a clear, actionable implementation plan for the Build agent.

The plan must include:
1. Implementation objectives and expected outcomes.
2. Files and components to create, modify or remove.
3. Dependencies, interfaces and integration requirements.
4. Step-by-step implementation tasks in the correct order.
5. Potential architectural, security and reliability risks.
6. Testing and verification requirements.
7. Acceptance criteria for determining successful completion.

Respect the approved PRD, architecture decisions, HDAE framework and Git workflow.

Do not modify files, execute implementation tasks or commit changes.

Make the plan sufficiently detailed and self-contained that I can paste it directly into a separate Build agent session for execution.

If critical information is missing, identify it instead of making assumptions.

## Project Documentation

Refer to the following documents for the project's methodology and operating procedures:

- `AGENTS.md` — Instructions governing agent behaviour and project operations.
- `docs/HDAE-FRAMEWORK.md` — HDAE principles, workflow and human-agent collaboration.
- `docs/GIT-WORKFLOW.md` — Version-control conventions and procedures.
- `PRD.md` — Project requirements and scope.
- Other project documentation as applicable.

## Core Principle

AI accelerates implementation. Engineering principles guide decisions. Verification establishes confidence. Human judgment controls delivery.