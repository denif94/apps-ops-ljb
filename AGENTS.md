# Repository Working Instructions

These instructions apply to the entire `apps-ops-ljb` repository.

## 1. Read the relevant skill first

Before starting work, read:
- The applicable `SKILL.md` for the current stage.
- The relevant folder `README.md`, if present.
- Existing project requirements, architecture documents, and Architecture Decision Records (ADRs) that affect the task.

Use this stage map:

| Work type | Required skill |
|---|---|
| Discovery, scope, requirements, PRD, acceptance criteria | `docs/01-requirements/SKILL.md` |
| System design, data model, integrations, technical decisions | `docs/02-architecture/SKILL.md` |
| Application implementation and code changes | `src/SKILL.md` |
| Test planning, execution, security review, defect verification | `tests/SKILL.md` |
| Release, deployment, backup, recovery, monitoring, maintenance | `docs/05-operations/SKILL.md` |

Supporting folders do not need duplicate skills:
- `docs/00-project/` holds project charter, scope, stakeholders, and constraints.
- `docs/03-decisions/` holds ADRs produced during architecture and later change reviews.
- `docs/04-testing/` holds test strategy, scenarios, evidence, and reports.
- `scripts/` holds repeatable helper scripts; document purpose, inputs, and risks.
- `.github/` holds repository collaboration and automation configuration.

## 2. Stage gates

Work through the lifecycle in order:
1. Discovery and PRD.
2. Architecture.
3. Development.
4. Testing and security.
5. Deployment and maintenance.

Do not silently skip a stage. Do not begin implementation when requirements or architecture decisions that materially affect the task remain unresolved. If the user explicitly requests an exception, explain the risk and keep the scope limited.

A stage is complete only when its required outputs and acceptance criteria are met and the user has approved moving to the next stage. AI-generated documents or passing automated checks do not constitute user approval.

## 3. Working method

- Treat the user as the product/system decision-maker. Explain material trade-offs in practical language.
- Do not invent business rules, users, workflows, legal obligations, integrations, budgets, or technical constraints.
- Mark uncertain information as `[ASSUMPTION]` or `[NEEDS CONFIRMATION]`; distinguish it from confirmed requirements.
- Ask only for information that blocks a sound decision. Record unresolved questions.
- Prefer small, reviewable changes and end-to-end vertical slices over large speculative implementations.
- Preserve existing behavior unless a change is explicitly required and approved.
- Before editing, inspect relevant existing files and identify dependencies. Do not overwrite user work blindly.
- Report exactly what changed, what was checked, test results, and remaining risks. Never claim a test or deployment succeeded unless it was actually run and verified.

## 4. Security and data handling

- Never commit credentials, access tokens, private keys, passwords, personal data, or confidential company/operational data.
- Use placeholders and safe example data in documentation and tests.
- Do not weaken authentication, authorization, validation, logging, or data protection to make a test pass.
- Treat repository visibility and access permissions as security boundaries. Confirm before changing them.
- Review dependencies, permissions, input validation, error handling, and data exposure when relevant.
- Do not run destructive commands, migrations, production changes, or deployments without explicit authorization and a recovery plan.

## 5. Technical and cost decisions

- Do not assume a technology stack, hosting provider, database, paid service, or external integration before requirements and constraints justify it.
- Explain expected cost, limits, lock-in, operational burden, and fallback options for material technology choices.
- Never activate paid services, upgrade plans, or incur charges without explicit approval.
- Prefer the simplest solution that meets verified requirements without compromising security or maintainability.

## 6. Completion report

For each task, report:
1. Objective and scope.
2. Files created or changed.
3. Decisions made and assumptions.
4. Checks/tests actually performed and their results.
5. Known limitations, risks, and unresolved questions.
6. The next stage or action requiring user approval.
