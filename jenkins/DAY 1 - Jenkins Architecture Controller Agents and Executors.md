# DAY 1 — Jenkins Architecture: Controller, Agents and Executors

## Mental model
- **Controller:** UI, API, job configuration, queue and orchestration; decides what runs and where.
- **Agent/node:** machine or container where build steps execute.
- **Executor:** concurrency slot; one executor runs one task at a time.
- **Workspace:** job working directory on the executing node.
- **Queue:** builds waiting for an eligible node/executor or scheduling constraint.

The controller orchestrates; steps inside an agent allocation execute on that agent.

## Execution flow
Trigger → queue → label/eligibility evaluation → node/executor allocation → workspace → steps → logs/artifacts → executor released.

## Minimal Jenkinsfile
~~~groovy
pipeline {
    agent { label 'linux' }
    stages {
        stage('Inspect agent') {
            steps {
                sh '''
                    echo "Node: $NODE_NAME"
                    echo "Workspace: $WORKSPACE"
                    hostname
                    pwd
                '''
            }
        }
    }
}
~~~
The label must match an online eligible node. Use agent any only in a disposable lab where controller execution is acceptable.

## Executors and capacity
Executor count controls concurrency, not CPU reservation. Excessive executors create contention. Size based on measured CPU, memory, disk and workload type. Use labels such as linux, docker, terraform and separate trusted deployment pools from untrusted PR builds.

## Verify and troubleshoot
Inspect NODE_NAME, EXECUTOR_NUMBER and WORKSPACE. If queued, check label existence, node online state, free executors, node usage mode, cloud provisioning, locks and throttles. If a step started, inspect agent connectivity, workspace permissions, disk, installed tools and exit code.

## Production practices / mistakes
Keep controller workload light; use dedicated/ephemeral agents; patch agent images; do not run untrusted code on privileged nodes; do not assume workspaces are shared; diagnose scheduling before shell commands.

## Interview mental model
**Controller schedules; agent executes; executor is the concurrency slot; workspace is the job directory.**