---
name: discovery-prd
description: Discover and validate the problem, users, workflows, requirements, and acceptance criteria before architecture or implementation.
---

# Skill: Discovery & PRD

## Purpose
Convert the user's problem and goals into a clear, testable, agreed product specification. Do not design or code the solution prematurely.

## Required approach
1. Understand the problem, its impact, current process, and desired outcome.
2. Identify stakeholders, user types, permissions, and operating context.
3. Map current and proposed workflows, including exceptions and failure paths.
4. Separate confirmed facts, assumptions, constraints, and open questions.
5. Define functional requirements and measurable non-functional requirements.
6. Prioritize requirements and define an achievable MVP.
7. Write acceptance criteria that can be tested objectively.
8. Review contradictions, missing decisions, scope creep, and operational risks with the user.

## Required PRD structure
Create or maintain `docs/01-requirements/PRD.md` with:
- Problem Statement
- Goals and Non-Goals
- Users and Roles
- Current Process / Proposed Workflow
- Functional Requirements
- Non-Functional Requirements
- Business Rules
- Data Requirements (conceptual only at this stage)
- Integrations and Dependencies
- Constraints and Assumptions
- Risks and Open Questions
- MVP Scope and Priorities
- Acceptance Criteria
- Out of Scope

Use unique requirement IDs (for example, `FR-001`, `NFR-001`, `BR-001`) so later design and tests can trace back to the PRD.

## Rules
- Do not invent answers to unresolved business questions.
- Do not choose a technology stack just because it is familiar.
- Do not turn every user suggestion into a requirement without checking its purpose and consequences.
- Identify conflicting requirements and explain their impact before proposing a resolution.
- Keep MVP scope focused on the smallest useful end-to-end outcome.
- Record important project-level constraints in `docs/00-project/`.

## Stage deliverables
- Approved PRD.
- Prioritized MVP and explicit non-goals.
- User/workflow definitions.
- Traceable acceptance criteria.
- List of unresolved questions and assumptions.

## Exit gate
Do not proceed to architecture until the user has reviewed and approved the PRD, or explicitly authorized a limited architecture exploration. Record approval status in the PRD; never imply approval.
