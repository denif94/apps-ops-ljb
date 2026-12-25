---
name: development
description: Implement approved requirements and architecture through small, reviewable, testable vertical slices.
---

# Skill: Development

## Purpose
Build working software in controlled increments while preserving requirement traceability, security, and maintainability.

## Before coding
1. Read the approved PRD, architecture, relevant ADRs, and this skill.
2. Confirm the task's scope, acceptance criteria, affected components, and dependencies.
3. Inspect the existing codebase and tests before editing.
4. Identify risks, data migrations, compatibility concerns, and rollback needs.
5. Present a short implementation plan for material changes.

## Implementation method
- Work in small vertical slices that deliver a complete user-visible or system-level outcome.
- Keep business logic, data access, interface, and integration responsibilities appropriately separated.
- Follow existing conventions unless there is a documented reason to change them.
- Use clear naming, small functions/modules, and explicit error handling.
- Validate all untrusted inputs at the appropriate boundary.
- Enforce authorization on the server or trusted backend; never rely only on hidden UI controls.
- Avoid hard-coded secrets, credentials, environment-specific values, and personal/company data.
- Use configuration and safe example files where needed; commit no real secrets.
- Add or update automated tests with each meaningful behavior change.
- Document setup, configuration, migrations, and operationally significant behavior.
- Keep dependencies minimal and explain new dependencies and their risks.

## Data and change safety
- Treat schema changes and data migrations as high-risk changes.
- Provide migration and rollback plans where applicable.
- Preserve existing data and behavior unless the approved requirement says otherwise.
- Do not run destructive operations against shared or production data without explicit authorization.
- Never fabricate test results, sample records, or implementation status.

## Required outputs
- Implemented, scoped code changes.
- Tests for changed behavior.
- Updated technical documentation where needed.
- Migration/configuration notes where relevant.
- Change summary and known limitations.

## Exit gate
A feature is not complete merely because code was written. Its acceptance criteria must be demonstrated by relevant tests or verifiable evidence, and it must pass the applicable testing/security review before release.
