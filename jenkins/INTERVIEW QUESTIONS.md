# Jenkins Interview Questions

## DAY 1 — Architecture
### 1. Controller vs agent?
<details><summary>Answer</summary>
Controller manages UI, config, queue and orchestration. Agents provide execution environments. Separation improves scale, isolation and controller stability.
</details>
### 2. What is an executor?
<details><summary>Answer</summary>
A concurrency slot on a node. Each executor runs one task at a time. More executors do not add CPU or memory.
</details>
### 3. Why is a build queued?
<details><summary>Answer</summary>
No eligible node/executor or another scheduling constraint. Check labels, online state, executor availability, usage restrictions and throttling.
</details>
### 4. What is a workspace?
<details><summary>Answer</summary>
The job directory on the node executing steps; it may not be on controller and may be ephemeral.
</details>
### 5. Why avoid builds on controller?
<details><summary>Answer</summary>
Builds consume resources and execute code. Untrusted workloads increase controller risk; use isolated agents.
</details>

## DAY 2 — Pipeline
### 6. Stages vs steps?
<details><summary>Answer</summary>
Stages organize visible phases; steps perform work.
</details>
### 7. What does environment do?
<details><summary>Answer</summary>
Defines variables at pipeline/stage scope. Use Credentials for secrets.
</details>
### 8. Purpose of post?
<details><summary>Answer</summary>
Runs follow-up actions based on result: always, success, failure, unstable, aborted and cleanup.
</details>
### 9. disableConcurrentBuilds?
<details><summary>Answer</summary>
Prevents concurrent runs of the same job. Shared resources may still need external locks.
</details>
### 10. Shell step exits non-zero?
<details><summary>Answer</summary>
Step normally fails pipeline and later normal stages stop. Handle only with defined recovery/reporting.
</details>

## DAY 3 — Credentials and artifacts
### 11. How use a secret?
<details><summary>Answer</summary>
Reference credential ID and bind only around required steps. Never hardcode or print; masking is best-effort.
</details>
### 12. What is an artifact?
<details><summary>Answer</summary>
A build output retained for download/promotion, such as package or report. Define archive patterns and retention.
</details>
### 13. Fingerprinting?
<details><summary>Answer</summary>
Records artifact usage metadata to trace where produced and consumed.
</details>
### 14. Why are PR builds risky?
<details><summary>Answer</summary>
PR code can modify pipeline and execute commands. Trusted credentials could be exfiltrated; isolate untrusted jobs.
</details>
### 15. Secret in logs?
<details><summary>Answer</summary>
Stop exposure, restrict logs, rotate/revoke, investigate and remove unsafe output. Deleting log alone does not restore secrecy.
</details>

## DAY 4 — Rollback and approvals
### 16. Why approval gate?
<details><summary>Answer</summary>
Authorization before sensitive action; tie approval to exact artifact, target and change and use timeout.
</details>
### 17. Rollback vs redeploy?
<details><summary>Answer</summary>
Rollback restores known-good release/traffic. Redeploy repeats deployment and may repeat fault. Data state must remain compatible.
</details>
### 18. Prevent failed tests reaching prod?
<details><summary>Answer</summary>
Let test fail pipeline and gate production stages on success. Do not suppress failures.
</details>
### 19. Why database rollback hard?
<details><summary>Answer</summary>
Schema/data may no longer be compatible with old app. Use expand-contract migrations and separate data recovery.
</details>
### 20. Production pipeline design?
<details><summary>Answer</summary>
Build once, immutable artifact, lower env deploy, health-check, scoped approval, promote same artifact, verify and retain rollback target.
</details>