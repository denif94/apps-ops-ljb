---
name: deployment-maintenance
description: Prepare controlled releases and operate, monitor, back up, recover, and maintain the application.
---

# Skill: Deployment & Maintenance

## Purpose
Move an approved and tested release into its target environment safely, then maintain service reliability and data integrity.

## Before deployment
1. Read the approved PRD, architecture, ADRs, test report, and this skill.
2. Confirm release scope, version, target environment, dependencies, and configuration.
3. Verify release acceptance and unresolved risks.
4. Prepare deployment steps, rollback steps, and a responsible approver.
5. Confirm backup and restore readiness where persistent data may be affected.
6. Confirm secrets are supplied securely and are not stored in the repository.
7. Review service cost, quotas, access permissions, and operational limits.
8. Obtain explicit user authorization before production deployment or any action that may incur cost or disrupt service.

## Deployment controls
- Separate development, test, and production environments where practical.
- Use repeatable, documented deployment steps.
- Prefer reversible changes and staged rollout where supported.
- Validate health and critical workflows after deployment.
- Record release version, time, changes, operator, and verification results.
- Stop and roll back or apply the agreed recovery procedure when release checks fail.

## Operations and maintenance
Define and document:
- Monitoring and alert conditions.
- Logs, retention, and access controls.
- Backup schedule, scope, encryption, and retention.
- Restore procedure and periodic restore verification.
- Incident response, escalation, and communication.
- Dependency and security update process.
- Data retention, archival, and deletion procedures.
- Capacity, quotas, performance, and cost review.
- User support and operational ownership.

## Required outputs
Maintain under `docs/05-operations/`:
- Deployment and rollback runbook.
- Environment/configuration guide.
- Backup and recovery procedure.
- Monitoring and incident procedure.
- Maintenance and update schedule.
- Release history and operational limitations.

## Rules
- Never deploy or modify production without explicit authorization.
- Never assume a backup is valid until restoration has been tested.
- Do not promise availability, recovery time, or data-loss targets unless they are designed, measured, and agreed.
- Do not enable paid services or upgrades without explicit approval.
- Protect operational logs and backups as sensitive data.

## Exit gate
A release is operationally complete only after post-deployment checks pass, documentation is updated, recovery arrangements are verified to the agreed level, and the user accepts the release status.
