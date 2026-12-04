# DAY 2 — Declarative Jenkinsfile: Stages, Environment and Post Actions

## Structure
A Declarative Pipeline uses pipeline, agent, environment, options, stages and post. Stages organize workflow; steps perform work.

## Minimal Jenkinsfile
~~~groovy
pipeline {
    agent { label 'linux' }
    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    environment {
        APP_NAME = 'demo-api'
        BUILD_ENV = 'test'
    }
    stages {
        stage('Checkout') {
            steps {
                echo "Preparing ${APP_NAME}"
                sh 'git rev-parse --short HEAD'
            }
        }
        stage('Build') {
            steps {
                sh 'mkdir -p dist && printf "build=%s\\n" "$BUILD_NUMBER" > dist/build.txt'
            }
        }
        stage('Test') {
            steps { sh 'test -s dist/build.txt' }
        }
        stage('Package') {
            steps {
                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }
    }
    post {
        always { echo 'Collect diagnostics and cleanup.' }
        success { echo 'Build succeeded.' }
        failure { echo 'Inspect the first failing stage.' }
        unstable { echo 'Inspect test/quality reports.' }
        aborted { echo 'Build was aborted.' }
        cleanup { echo 'Cleanup after other post conditions.' }
    }
}
~~~

## Environment and post
Pipeline-level environment applies broadly; stage-level environment is local to that stage. Values are strings. Never hardcode secrets—use Jenkins Credentials. Post conditions: always, success, failure, unstable, aborted and cleanup. They are useful for reports, notifications and cleanup, but an abruptly lost agent may prevent cleanup.

## Deliberate failure
Change Test to check dist/missing-file.txt. Run and inspect first failed stage, exit status, skipped Package stage and executed post conditions. Restore the original test.

## Troubleshooting / production
Parse error → inspect Declarative syntax. Queued stage → agent label/executors. Command not found → PATH/tool installation. Permission denied → workspace ownership. Missing notification → post condition, credential, network. Use explicit labels, timeouts, timestamps, bounded concurrency and deterministic artifacts.

## Interview mental model
**Stages describe workflow; steps execute work; environment supplies scoped configuration; post reacts to final result.**