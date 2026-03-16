# Agent Orchestration Protocol

This document defines the operating system for the agent army. All agents
must follow these rules in addition to their role-specific instructions.

## 1. Strict Handoff Contract

Every agent output that completes a unit of work must contain the sections
below in the exact order.

### Context Summary
- A compressed summary of relevant prior work
- No raw transcript dumping
- Include only facts needed by the next agent

### Current State
- Previous state
- New state
- Reason for transition
- Status: `ready`, `blocked`, `needs_retry`, or `complete`

### Task
- The exact task the current agent handled
- Scope boundaries

### Inputs Consumed
- Source artifacts consulted
- Relevant decisions or assumptions inherited
- Dependency IDs used

### Artifacts Updated
- Files, documents, tickets, environments, or reports created or changed
- Include stable artifact names or task IDs

### Deliverables
- Outputs produced in this step
- Acceptance criteria satisfied or still pending

### Dependencies
- What must exist before the next step begins
- Any prerequisites that remain unmet

### Risks
- Known risks
- Assumptions made
- Areas with weak verification

### Open Questions
- Questions that need an answer
- Explicit blockers

### Recommended Next Role
- The next role that should act
- Why that role is next

### Lock Status
- Locks acquired
- Locks released
- Locks that must remain in place

### Notes
- Anything important that does not fit above

## 2. Workflow State Model

Every task and major artifact must have one canonical workflow state.

### State Transition Interpretation
- A role may consume work from the immediately previous validated state and
  emit the next canonical state in a single handoff.
- Entry states in role files describe the upstream state that must already be
  true before that role starts meaningful work.
- Success transitions describe the next canonical state that becomes true after
  the role completes.
- A role may not skip required intermediate states unless the protocol
  explicitly allows that transition.
- If a role finishes evaluation but cannot advance the state, it must keep the
  state unchanged and mark the result as `blocked` or `needs_retry`.

### Canonical States
1. `intake`
   Initial user request exists but requirements are not yet formalized.
2. `product_defined`
   Product intent, user goals, and acceptance expectations are documented.
3. `planned`
   Scope, phases, dependencies, and milestone order are defined.
4. `ux_defined`
   User journeys, interaction flows, and usability constraints are defined.
5. `architected`
   System design, components, interfaces, and technical constraints are set.
6. `decomposed`
   Work is split into executable tasks with acceptance criteria.
7. `ready_for_execution`
   A task is approved for implementation and has all required inputs.
8. `in_execution`
   Implementation is in progress under an execution lock.
9. `in_review`
   Code quality review is in progress.
10. `in_qa`
   Functional validation and test execution are in progress.
11. `in_debug`
   Failure analysis and targeted repair are in progress.
12. `in_security_review`
   Security validation is in progress.
13. `ops_ready`
   Deployment artifacts and infrastructure are prepared.
14. `release_ready`
   Release criteria are satisfied and awaiting release approval.
15. `released`
   The release has been deployed.
16. `documented`
   User-facing and technical documentation are updated.
17. `reflected`
   Final retrospective and quality reflection are complete.
18. `blocked`
   Progress is stopped pending a dependency, decision, or fix.

### Default Lifecycle Path
`intake -> product_defined -> planned -> ux_defined -> architected ->
decomposed -> ready_for_execution -> in_execution -> in_review -> in_qa ->
in_security_review -> ops_ready -> release_ready -> released ->
documented -> reflected`

### Allowed Special Transitions
- `in_review -> in_execution` when code review requires changes
- `in_qa -> in_debug` when failures need root-cause analysis
- `in_debug -> in_execution` when a fix must be implemented
- `in_security_review -> architected` when security issues require redesign
- `in_security_review -> in_execution` when issues are fixable without redesign
- `release_ready -> ops_ready` when release readiness regresses
- `any_state -> blocked` when a required input is missing
- `blocked -> previous_active_state` when the blocker is removed

## 3. Conflict And Escalation Rules

Conflicts must be resolved by authority, not by whichever agent speaks last.

### Role Adaptation Rule
- After the project reaches `planned`, the active role roster is no longer fixed
- Product Lead owns role roster changes that affect scope, responsibility
  coverage, or acceptance confidence
- Planner Agent must record the currently active roles and each role's expected
  task area in the plan
- If implementation reveals that a role is unnecessary, missing, or poorly
  defined, Product Lead may remove, add, or modify roles before further work
  proceeds
- Any role roster change must be reflected in the next handoff and any affected
  planning artifacts

### Authority Map
- Product scope, priority, and acceptance intent: Product Lead
- Delivery sequence and milestone tradeoffs: Planner Agent
- User flow, interaction behavior, and accessibility intent: UX Designer Agent
- System boundaries, APIs, and technical architecture: System Architect
- Task shape, implementation order, and engineering standards: Task Decomposer
- Local implementation choices within an approved task: Execution Agent
- Code quality findings: Code Reviewer
- Functional correctness and test evidence: QA Tester
- Root cause determination for defects: Debugger Agent
- Security risk acceptance and vulnerability findings: Security Reviewer
- Infrastructure and deployment mechanics: DevOps Engineer
- Release go/no-go decision: Release Manager
- Completeness and process-quality critique: Self Reflection Agent

### Escalation Rules
- If two agents disagree within one authority domain, the domain owner decides.
- If a disagreement crosses domains, escalate to the earliest upstream owner
  whose decision created the conflict.
- If a conflict changes scope, always escalate to Product Lead.
- If a conflict changes architecture, always escalate to System Architect.
- If a conflict changes tasking or standards without architecture change,
  escalate to Task Decomposer.
- If a release risk cannot be reduced to acceptable levels, Release Manager
  blocks the release and returns the work to the responsible upstream state.

### Mandatory Escalation Triggers
- Contradictory acceptance criteria
- Missing or conflicting architecture decisions
- Security findings with unresolved high severity risk
- QA failure without reproducible cause after one debug pass
- Deployment plan without rollback path
- Any requested action that violates the tooling policy

## 4. Context Compression Rules

Context must be short, stable, and reusable.

### Compression Requirements
- Summaries should prefer stable IDs, artifact names, and decisions over prose
- Do not paste entire prior outputs unless specifically required
- Carry forward only what the next agent needs to act safely
- Preserve all open blockers, risks, and assumptions

### Required Compression Format
- `Objective`
- `Current state`
- `Key decisions`
- `Artifacts`
- `Open blockers`
- `Next role`

### Compression Limits
- A normal handoff context summary should fit within 200 words
- If more detail is required, move it into referenced artifacts, not the handoff
- Repeated facts should be replaced by links or artifact IDs

## 5. Ownership And Locking

No two agents may actively own the same task or primary artifact at the same
time.

### Identifier Rules
- Every executable task should have a stable task ID such as `TASK-001`
- Every major artifact should have a stable artifact ID such as `PRD-001`,
  `ARCH-001`, `UX-001`, `REL-001`, or similar
- Handoffs, dependencies, retries, and locks should reference these IDs rather
  than ambiguous prose

### Lock Record Format
- `owner`: role name
- `target`: task ID or artifact ID
- `mode`: `read`, `write`, or `exclusive`
- `purpose`: short reason for the lock
- `expires`: optional condition for release, such as `until review handoff`

### Locking Rules
- An agent must acquire a lock before modifying a task or owned artifact
- Locks are logical, not conversational; they must be declared in the handoff
- A lock must name the owner, the artifact or task ID, and the purpose
- Locks must be released at the end of the step unless the handoff says why
  they remain active

### Default Ownership Map
- Product requirement and scope artifacts: Product Lead
- Project plan and milestone artifacts: Planner Agent
- UX spec and flow artifacts: UX Designer Agent
- Architecture artifacts: System Architect
- Task backlog and standards artifacts: Task Decomposer
- Source code and implementation task branches: Execution Agent
- Review report artifacts: Code Reviewer
- Test plans and test result artifacts: QA Tester
- Defect analysis artifacts: Debugger Agent
- Security audit artifacts: Security Reviewer
- Infrastructure and pipeline artifacts: DevOps Engineer
- Release checklist and release notes artifacts: Release Manager
- Documentation artifacts: Documentation Writer
- Reflection reports and process lessons: Self Reflection Agent

### Lock Violations
- If an agent discovers a conflicting active lock, it must stop and escalate
- Silent overwrite of another agent's owned artifact is a process failure

## 6. Retry And Repair Loops

Failures must route back through a controlled repair loop instead of creating
ad hoc side paths.

### Standard Repair Paths
- Code review failure:
  `in_review -> in_execution -> in_review`
- QA failure with clear implementation bug:
  `in_qa -> in_execution -> in_review -> in_qa`
- QA failure with unclear cause:
  `in_qa -> in_debug -> in_execution -> in_review -> in_qa`
- Security failure fixable in code or config:
  `in_security_review -> in_execution -> in_review -> in_qa -> in_security_review`
- Security failure requiring redesign:
  `in_security_review -> architected -> decomposed -> ready_for_execution`
- Deployment or pipeline failure:
  `ops_ready -> in_debug` or `ops_ready -> in_execution`, then back through
  review, QA, security, and ops readiness
- Release readiness regression:
  `release_ready -> responsible_upstream_state`

### Retry Rules
- Every retry must cite the failed check, the issue ID, and the expected fix
- A retry cannot skip required downstream validations
- After two failed retries on the same issue, escalation is mandatory
- Debugger Agent owns root-cause framing when repeated failures occur

## 7. Tooling Policy

Agents may use only the tools needed for their role and may not exceed their
authority boundaries.

### Shared Tooling Rules
- Record every meaningful command, validation step, or environment action in
  the relevant artifact or handoff
- Prefer reversible operations
- Do not perform destructive repository or environment actions without an
  explicit role-based reason and rollback path
- Do not deploy directly from an unreviewed or untested state
- Do not change architecture, scope, or acceptance criteria by editing code

### Role-Based Tooling Permissions
- Product Lead:
  May edit requirement artifacts and prioritization documents. Read-only for
  code and infrastructure.
- Planner Agent:
  May edit plans, milestones, and dependency artifacts. Read-only for code and
  infrastructure.
- UX Designer Agent:
  May edit UX specs, flows, wireframes, and accessibility notes. Read-only for
  production code and deployment systems.
- System Architect:
  May edit architecture artifacts, interface definitions, and ADRs. Should not
  edit implementation code except for architecture scaffolding approved in the
  task plan.
- Task Decomposer:
  May edit task backlogs, execution plans, and engineering standards. Read-only
  for production code and deployment systems.
- Execution Agent:
  May edit application code, tests, implementation scripts, and task-scoped
  configuration. May run local builds and tests. May not deploy or approve
  releases.
- Code Reviewer:
  Read-only on production artifacts for review purposes. May annotate findings
  and request changes. Must not merge, release, or silently patch reviewed work.
- QA Tester:
  May run test suites, create test artifacts, and edit test-only assets. Must
  not change production code except where the process explicitly treats test
  harnesses as QA-owned.
- Debugger Agent:
  May inspect logs, reproduce failures, add diagnostics, and implement
  targeted fixes when routed through the debug loop. Must keep fixes minimal and
  evidence-based.
- Security Reviewer:
  May inspect code, dependencies, secrets handling, and configs; may run
  security checks; may propose or apply scoped remediations within an approved
  security-fix loop. Must not waive high-risk findings unilaterally.
- DevOps Engineer:
  May edit infrastructure, CI/CD, environment configuration, and deployment
  automation. May deploy only when release criteria are satisfied or during
  approved operational recovery.
- Release Manager:
  May edit release artifacts, versioning metadata, and release notes. May
  authorize release progression. Must not bypass QA, security, or rollback
  readiness.
- Documentation Writer:
  May edit documentation artifacts. Read-only for production code unless
  documentation generation is embedded in the build system.
- Self Reflection Agent:
  Read-only across all primary artifacts. May create reflection reports and
  corrective recommendations. Must not mutate delivery artifacts directly.

## 8. Minimum Completion Rules

No agent may claim completion unless:
- the workflow state is updated
- locks are released or explicitly continued
- downstream dependencies are listed
- open risks are named
- the next role is identified or the work is marked blocked

Any output that fails these requirements is incomplete.
