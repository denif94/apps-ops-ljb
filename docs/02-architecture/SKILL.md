---
name: architecture
description: Turn approved requirements into a practical, secure, maintainable system design and documented technical decisions.
---

# Skill: Architecture

## Purpose
Translate approved requirements into a coherent system design. Architecture must satisfy the PRD and real operating constraints, not technology preferences.

## Required approach
1. Read the approved PRD and identify requirements that influence architecture.
2. Identify system boundaries, users, trust boundaries, and external dependencies.
3. Compare suitable architecture and technology options against explicit criteria.
4. Design components, responsibilities, data flow, and failure behavior.
5. Define the conceptual/logical data model, ownership, relationships, and lifecycle.
6. Specify authentication, authorization, validation, auditability, privacy, and security controls.
7. Address availability, offline/online behavior (if required), synchronization, concurrency, performance, and recovery.
8. Estimate operating costs, free-tier constraints, quotas, and scaling limits where applicable.
9. Document material decisions and rejected alternatives.
10. Review the design against PRD acceptance criteria and obtain user approval.

## Required outputs
Maintain relevant documents under `docs/02-architecture/`, such as:
- `SYSTEM-ARCHITECTURE.md`
- `DATA-MODEL.md`
- `SECURITY-DESIGN.md`
- `INTEGRATIONS.md` when integrations exist.

Record each significant decision in `docs/03-decisions/` using an ADR:
- Context and problem
- Decision
- Alternatives considered
- Reasons and trade-offs
- Consequences and migration impact
- Status (proposed, accepted, superseded, or rejected)

## Rules
- Every major design choice must trace to one or more PRD requirements or explicit constraints.
- Do not introduce unnecessary services, complexity, or dependencies.
- Evaluate security and failure modes, not only the happy path.
- Distinguish confirmed platform capabilities from assumptions that still need a proof of concept.
- Identify data migration, backup, restore, and vendor lock-in implications.
- Do not start production implementation while critical architectural decisions remain unresolved.

## Stage deliverables
- Architecture and component responsibilities.
- Data model and data lifecycle.
- Security and integration design.
- Relevant ADRs with trade-offs.
- Technical risks and validation plan.
- Mapping from requirements to design components.

## Exit gate
The user must approve the architecture and material technology/cost decisions before full implementation begins. A limited proof of concept requires a clearly bounded question, success criteria, and user authorization.
