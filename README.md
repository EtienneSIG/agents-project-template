# Reusable Agents Template

A reusable starter kit for project-level AI agents focused on:

- Security review and hardening
- Compliance review for Europe and North America
- Spec-driven delivery inspired by spec-kit

## Included agent families

1. Security Agent
- Threat modeling, dependency risk review, secret leakage checks, CI/CD hardening, and secure coding guidance.

2. Compliance Agent (EU + NA)
- EU baseline: GDPR, NIS2, DORA (as applicable), EU AI Act awareness checks.
- North America baseline: CCPA/CPRA, PIPEDA, SOC 2 alignment checks, NIST CSF mapping.

3. Spec-Kit Methodology Agents
- Orchestrator: drives the full spec workflow.
- Specifier: clarifies requirements and writes acceptance criteria.
- Planner: builds architecture and implementation plan.
- Tasker: produces execution-ready tasks and milestones.

4. Project Initializer Agent
- Runs a structured interview to tailor all agent inputs before execution.

## Folder structure

- .github/prompts: reusable prompt files for each agent
- templates: reusable spec, plan, and task templates
- checklists: security and compliance checklists
- docs: governance and usage guidelines

## Quick start

1. Copy this repository as a base for a new project.
2. Adapt agent prompt files under .github/prompts.
3. Start work with:
   - project-initializer prompt to collect project context and adaptation inputs
   - speckit-orchestrator prompt for discovery and planning
   - speckit-specify prompt for detailed requirements
   - speckit-plan prompt for architecture and delivery strategy
   - speckit-tasks prompt for implementation breakdown
4. Run security and compliance prompts before merge/release.

## Suggested workflow

1. Discovery and scope: use speckit-orchestrator
2. Requirement precision: use speckit-specify
3. Technical planning: use speckit-plan
4. Delivery slicing: use speckit-tasks
5. Risk gate: use security-review
6. Regulatory gate: use compliance-eu-na

Initialization-first workflow:
1. Run project-initializer and complete questionnaire
2. Save answers in docs/project-profile.md
3. Apply suggested adaptation inputs to each agent run

## Notes

- This template is guidance, not legal advice.
- Compliance obligations vary by sector, jurisdiction, and contract.
- Add organization-specific controls under checklists and docs.
