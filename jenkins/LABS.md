# Jenkins Hands-on Labs

Use disposable controllers/agents and never production credentials.

## Lab 1 — Controller, agent and executor
1. Pipeline with explicit label; print NODE_NAME, EXECUTOR_NUMBER, WORKSPACE and hostname.
2. Compare with controller.
3. Use nonexistent label and inspect queue reason.
4. Restore valid label.
**Expected:** Separate scheduling/capacity from execution failures.

## Lab 2 — Stages and post
1. Run DAY 2 Jenkinsfile and inspect artifacts.
2. Change Test to check a missing file.
3. Record failed stage and post conditions.
4. Restore test.
**Expected:** Failed step stops later normal stages; post responds to final result.

## Lab 3 — Credentials and artifact hygiene
1. Create disposable Secret Text credential.
2. Run DAY 3 binding example.
3. Confirm secret is not printed or archived.
4. Archive only expected dist files.
5. Delete lab credential.
**Expected:** Credential used by ID without embedding its value.

## Lab 4 — Approval and rollback
1. Run DAY 4 with harmless deployment.
2. Approve; verify next stage.
3. Repeat and abort approval; production must not run.
4. Force health-check failure.
5. Identify previous artifact/revision for real rollback.
**Expected:** Approval, deployment, health verification and rollback are separate controls.

## Lab 5 — Queue/agent triage
Require unavailable label, inspect queue, labels, node status and executor count. Take lab agent offline, observe scheduling, then restore it.
**Expected:** Fix scheduling/capacity rather than application shell command.

## Safety
Use disposable credentials; isolate untrusted PR builds; do not test rollback in production; keep secrets out of artifacts.