# Jenkins

Jenkins orchestrates CI/CD workflows and executes build/deployment workloads on agents.

## Learning Structure
- [DAY 1 — Architecture: Controller, Agents and Executors](DAY%201%20-%20Jenkins%20Architecture%20Controller%20Agents%20and%20Executors.md)
- [DAY 2 — Declarative Jenkinsfile: Stages, Environment and Post Actions](DAY%202%20-%20Declarative%20Jenkinsfile%20Stages%20Environment%20and%20Post%20Actions.md)
- [DAY 3 — Credentials, Artifacts and Pipeline Security](DAY%203%20-%20Jenkins%20Credentials%20Artifacts%20and%20Pipeline%20Security.md)
- [DAY 4 — Rollback, Approvals and Failure Handling](DAY%204%20-%20Jenkins%20Rollback%20Approvals%20and%20Failure%20Handling.md)
- [Hands-on Labs](LABS.md)
- [Interview Questions](INTERVIEW%20QUESTIONS.md)

## Study sequence
1. Trace controller → queue → agent → executor → workspace.
2. Build Declarative Pipeline with ordered stages, scoped environment and post conditions.
3. Bind credentials by ID, archive safe artifacts and assess trust boundaries.
4. Add approval, health verification, failure handling and rollback strategy.

For each topic, build the smallest Jenkinsfile, run it, inspect stage/console output, deliberately break one stage and identify failure/recovery point. Use disposable credentials and isolated agents.