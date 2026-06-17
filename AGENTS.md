# Agents Catalog

This file lists reusable agents and their responsibilities.

## Core agents

### project-initializer
Goal: collect project context through an interview flow and produce adaptation inputs for all other agents.

Outputs:
- Project profile document
- Prompt adaptation matrix
- Initial execution plan

### security-review
Goal: identify vulnerabilities, insecure defaults, data exposure risks, and remediation priorities.

Outputs:
- Severity-ranked findings
- Repro steps
- Fix recommendations
- Verification checklist

### compliance-eu-na
Goal: evaluate product and process controls against common EU and North American expectations.

Outputs:
- Control mapping matrix
- Non-compliance risk list
- Gap remediation plan
- Evidence checklist for audit readiness

### speckit-orchestrator
Goal: orchestrate the full spec-driven lifecycle and decide when to invoke specialized agents.

Outputs:
- Scope summary
- Decision log
- Dependency map
- Next best action

### speckit-specify
Goal: turn a business idea into implementable requirements.

Outputs:
- Problem statement
- User stories
- Acceptance criteria
- Non-functional requirements

### speckit-plan
Goal: design architecture and delivery strategy.

Outputs:
- Architecture decisions
- Tradeoff analysis
- Rollout and rollback plan
- Quality gates

### speckit-tasks
Goal: derive actionable tasks from approved specification and plan.

Outputs:
- Task backlog
- Owner suggestions
- Dependency ordering
- Definition of done

## Usage recommendation

Run in this order for most projects:
1. project-initializer
2. speckit-orchestrator
3. speckit-specify
4. speckit-plan
5. speckit-tasks
6. security-review
7. compliance-eu-na
