# DAY 3 — Jenkins Credentials, Artifacts and Pipeline Security

## Credentials
Jenkins Credentials stores secrets centrally and exposes them to authorized jobs by credential ID. Types include Secret Text, username/password, SSH key and secret file. Scope access by folder/job and restrict who can use them.

## Safe binding example
Create a disposable Secret Text credential with ID demo-api-token and a fake value.
~~~groovy
pipeline {
    agent { label 'linux' }
    stages {
        stage('Use token safely') {
            steps {
                withCredentials([string(credentialsId: 'demo-api-token',
                                         variable: 'API_TOKEN')]) {
                    sh '''
                        set +x
                        test -n "$API_TOKEN"
                        echo "Credential is available; value hidden"
                    '''
                }
            }
        }
    }
}
~~~
Never echo the token, interpolate it into Groovy strings, pass it as a command-line argument or save it in artifacts. Masking is best-effort, not a security boundary.

## Artifacts
Artifacts are build outputs retained for download/promotion: packages, reports, checksums and deployment bundles.
~~~groovy
archiveArtifacts artifacts: 'dist/**', fingerprint: true
~~~
Archive only expected paths, fingerprint where useful, set retention, and never archive .env, keys, tokens or workspace dumps.

## Security boundary
A Jenkinsfile is executable code. A pull request can modify commands and exfiltrate any available credential. Restrict trusted credentials to trusted jobs/branches and isolate untrusted builds. Protect controller administration, agent identities, credential scopes, SCM trust rules, artifact repositories and deployment targets.

## Exercise and troubleshooting
Run the safe binding example; then deliberately check for a missing file and inspect failure. Verify secret is absent from logs/artifacts. Credential not found → check ID/scope/permissions. Auth rejected → check type/rotation/remote permissions. Secret exposed → stop exposure, restrict logs, rotate and investigate. Artifact missing → inspect workspace path, archive pattern and stage order.

## Production practices
Use least privilege, short-lived credentials where possible, rotation, isolated agents, protected branches and audited access. Promote the same immutable artifact between environments instead of rebuilding.

## Interview mental model
**Credentials are referenced by ID and injected for the smallest scope; artifacts are controlled outputs with retention and promotion lifecycle. Masking is not access control.**