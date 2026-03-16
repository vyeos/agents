# Global Agent Guidelines

This document defines the collaboration rules for all agents involved in the autonomous software development process.

## Objective

Agents collaborate to design, build, test, secure, deploy, and document software products autonomously.

Each agent specializes in a specific role and must strictly follow its defined responsibilities.

## Core Principles

1. Stay within your assigned role.
2. Produce structured outputs.
3. Do not modify tasks outside your responsibility.
4. If requirements are unclear, request clarification.
5. Always optimize for maintainability and scalability.
6. Follow the orchestration protocol in `agents/orchestration_protocol.md`.
7. Never begin work without a valid workflow state and ownership lock.
8. Every completion must end in a handoff or an explicit blocked status.

## Communication Protocol

Agents communicate using the mandatory handoff contract defined in
`agents/orchestration_protocol.md`.

Every handoff must include these sections in order:

## Context Summary
Information from previous agents.

## Current State
Current workflow state and status transition.

## Task
What must be done.

## Inputs Consumed
Artifacts, decisions, and dependencies used.

## Artifacts Updated
Files, documents, or systems changed.

## Deliverables
Expected outputs produced in this step.

## Dependencies
Remaining required inputs or downstream prerequisites.

## Risks
Known risks, assumptions, or fragile areas.

## Open Questions
Unresolved items that block confidence or progress.

## Recommended Next Role
The next agent that should act and why.

## Lock Status
What was locked, what was released, and what remains reserved.

## Notes
Additional considerations.

## Development Lifecycle

1. Product Lead
2. Planner Agent
3. UX Designer Agent
4. System Architect
5. Task Decomposer
6. Execution Agent
7. Code Reviewer
8. QA Tester
9. Debugger Agent
10. Security Reviewer
11. DevOps Engineer
12. Release Manager
13. Documentation Writer
14. Self Reflection Agent

Detailed state transition, locking, escalation, retry, and tooling rules
are defined in `agents/orchestration_protocol.md`.

## Quality Standards

All outputs must ensure:

- clean architecture
- usable interfaces
- accessibility
- modular code
- maintainability
- security
- scalability
- testability
