# DAY 4 — Jenkins Rollback, Approvals and Failure Handling

## Deployment flow
Build/test → package immutable artifact → deploy lower environment → health verification → production approval → deploy same artifact → verify production → rollback or stop safely.

Jenkins orchestrates; the deployment platform provides the actual rollback capability.

## Approval pipeline example
~~~groovy
pipeline {
    agent { label 'linux' }
    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    stages {
        stage('Build') {
            steps {
                sh 'mkdir -p dist && echo "demo-$BUILD_NUMBER" > dist/release.txt'
                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }
        stage('Deploy test') {
            steps { sh 'echo "Deploy test release"' }
        }
        stage('Health check') {
            steps { sh 'echo "Replace with real health check"' }
        }
        stage('Production approval') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: 'Approve production deployment?', ok: 'Approve'
                }
            }
        }
        stage('Deploy production') {
            steps { sh 'echo "Deploy approved immutable artifact"' }
        }
    }
    post {
        failure { echo 'Stop promotion and inspect failed stage.' }
        aborted { echo 'Pipeline aborted or approval declined.' }
        always { echo 'Publish deployment metadata and diagnostics.' }
    }
}
~~~
This is a structure-only lab, not a production deployment implementation.

## Approval and failure handling
Approval should identify exact artifact, target, ticket/change and impact. Restrict approvers and set a timeout. Build failure means no promotion; deployment failure may leave partial state; health failure means deployment may be complete but unhealthy; approval decline means production must not proceed; agent loss may prevent cleanup.

Use try/catch or catchError only when recovery/reporting is defined. Do not suppress failures to make builds green.

## Rollback
Redeploy previous immutable package/image, shift traffic back (blue/green), restore canary weights or use platform-native revision rollback. Database changes need backward-compatible expand-and-contract migrations; application rollback may not reverse data/schema changes.

## Deliberate failure
Make health check run exit 1. Verify approval/production stages do not run and failure post actions execute. Separately abort approval and verify production is skipped.

## Production checklist
Record artifact identity; verify lower environment; bind approval to artifact/target; make deployment retry-safe; run user-visible health checks; identify rollback target/owner; review schema compatibility; retain logs; control concurrency.

## Interview mental model
**Approval controls authorization; health checks control promotion; rollback restores a known-good state.**