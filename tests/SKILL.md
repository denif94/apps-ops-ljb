---
name: testing-security
description: Verify functional correctness, regressions, reliability, and security before release.
---

# Skill: Testing & Security

## Purpose
Provide evidence that the implementation satisfies approved requirements and does not introduce unacceptable defects or security risks.

## Required approach
1. Read the PRD, architecture, ADRs, implementation notes, and acceptance criteria.
2. Build a traceability matrix from requirement IDs to test cases.
3. Define test levels appropriate to the system: unit, integration, end-to-end, regression, performance, and security.
4. Prioritize critical workflows, permissions, validation, data integrity, and failure paths.
5. Use isolated environments and synthetic/test data.
6. Execute tests and preserve reproducible evidence.
7. Record defects with severity, reproduction steps, expected result, actual result, and affected version.
8. Retest fixes and run regression tests.
9. Report residual risks and release readiness honestly.

## Security review
Consider, where relevant:
- Authentication and session handling.
- Authorization and privilege escalation.
- Input validation and injection.
- Sensitive data exposure and logging.
- Secrets and configuration handling.
- File upload/download controls.
- API and integration security.
- Dependency vulnerabilities and supply-chain risk.
- Rate limiting and abuse controls.
- Backup access and data recovery security.

Do not claim a system is secure based only on a checklist or automated scanner. Explain what was and was not examined.

## Required outputs
Store test strategy, scenarios, execution results, and evidence under `docs/04-testing/`. Keep automated test code under `tests/` following the project structure.

Include:
- Requirement-to-test traceability.
- Test cases and expected outcomes.
- Environment and test-data description.
- Actual results and evidence.
- Defect register and retest results.
- Security findings and mitigations.
- Known gaps and residual risks.
- Release recommendation: pass, conditional pass, or fail.

## Rules
- Never silently skip failed tests.
- Do not weaken controls or alter expected results merely to obtain a pass.
- Separate tests not run from tests passed.
- Avoid production data in test environments.
- Do not perform intrusive security testing against third-party or production systems without explicit authorization.

## Exit gate
Recommend release only when critical acceptance criteria pass, no unresolved blocker/high-severity defect remains without explicit risk acceptance, and the user approves the release decision.
