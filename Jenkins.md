## Architecture

|Term|Description|
|---|---|
|Controller (Master)|Jenkins server — hosts UI at :8080, schedules jobs, stores config & history|
|Agent (Node)|Machine that actually runs builds|
|Executor|Single build slot on an agent — 2 executors = 2 parallel jobs|
|Job / Project|A configured task — always Pipeline type for FAT|
|Build|One execution of a job — numbered #1, #2, #3...|
|Workspace|Folder on agent where code is checked out and commands run|

**Ports:**

- `8080` — Jenkins web UI
- `50000` — Agent communication

---

## Installation

### Via Docker (easiest)

```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

### Via Ubuntu (direct)

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y

curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | \
  sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update && sudo apt install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

### Get initial admin password

```bash
# Docker
docker logs jenkins

# Ubuntu direct
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### First login steps

```
Open localhost:8080
→ Paste initial admin password
→ Install suggested plugins (wait)
→ Create admin user (username, password, email)
→ Dashboard ready
```

---

## Key plugins to know

|Plugin|Purpose|
|---|---|
|Git plugin|Pull code from GitHub|
|GitHub plugin|Webhook integration|
|Pipeline|Enables Pipeline jobs and Jenkinsfile|
|Docker Pipeline|Use Docker commands inside Jenkinsfile|

Install path: **Manage Jenkins → Plugins → Available**

---

## Creating a Pipeline job (UI steps)

```
Dashboard → New Item
→ Name: "myapp-pipeline"
→ Type: Pipeline
→ OK

Build Triggers section:
☑ GitHub hook trigger for GITScm polling

Pipeline section:
Definition: Pipeline script from SCM
SCM: Git
Repository URL: https://github.com/you/myproject.git
Credentials: (add if private repo)
Branch: */main
Script Path: Jenkinsfile

→ Save
```

---

## GitHub webhook setup

```
GitHub repo → Settings → Webhooks → Add webhook

Payload URL:  http://<jenkins-ip>:8080/github-webhook/
Content type: application/json
Events:       Just the push event
→ Add webhook
```

Green tick = connection working.

---

## Triggering a build

```
Manual:    Dashboard → job → Build Now
Automatic: git push → GitHub webhook → Jenkins builds
```

---

## Jenkinsfile — complete reference

```groovy
pipeline {

    // ── AGENT ──────────────────────────────────────────
    agent any                          // any available agent
    // agent none                      // set agent per stage
    // agent { label 'linux' }         // specific labelled agent
    // agent { docker { image 'python:3.11' } }  // run in container

    // ── ENVIRONMENT ────────────────────────────────────
    environment {
        APP_NAME   = 'myapp'
        DOCKER_USER = 'myusername'
    }

    // ── TRIGGERS ───────────────────────────────────────
    triggers {
        githubPush()                   // trigger on GitHub webhook push
        // cron('H 9 * * 1')           // scheduled — every Monday 9am
        // pollSCM('H/5 * * * *')      // poll GitHub every 5 minutes
    }

    // ── STAGES ─────────────────────────────────────────
    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/you/myproject.git'
            }
        }

        stage('Build') {
            steps {
                sh 'pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'pytest --verbose'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $DOCKER_USER/$APP_NAME:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh 'docker push $DOCKER_USER/$APP_NAME:latest'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker stop myapp || true'
                sh 'docker rm myapp || true'
                sh '''
                    docker run -d \
                      --name myapp \
                      -p 80:5000 \
                      $DOCKER_USER/$APP_NAME:latest
                '''
            }
        }

        // Parallel stages
        stage('Parallel checks') {
            parallel {
                stage('Unit tests') {
                    steps { sh 'pytest tests/unit' }
                }
                stage('Lint') {
                    steps { sh 'flake8 app.py' }
                }
            }
        }
    }

    // ── POST ───────────────────────────────────────────
    post {
        always   { echo 'Runs no matter what'; cleanWs() }
        success  { echo 'Build succeeded!' }
        failure  { echo 'Build failed!' }
        unstable { echo 'Tests passed with warnings' }
        changed  { echo 'Status changed from last build' }
    }
}
```

---

## Steps reference

```groovy
sh 'command'                    // run shell command (Linux)
bat 'command'                   // run batch command (Windows)
echo 'message'                  // print to console log
sleep 5                         // wait 5 seconds
cleanWs()                       // clean workspace after build

// Multi-line shell
sh '''
    pip install -r requirements.txt
    pytest --verbose
'''

// Use stored credentials securely
withCredentials([usernamePassword(
    credentialsId: 'my-cred-id',
    usernameVariable: 'USER',
    passwordVariable: 'PASS'
)]) {
    sh 'echo $PASS | docker login -u $USER --password-stdin'
}
```

---

## Adding credentials (UI)

```
Manage Jenkins → Credentials → System → Global → Add Credentials

Types:
  Username & password   → Docker Hub, GitHub login
  Secret text           → API keys, tokens
  SSH username + key    → SSH into EC2
```

Give each credential a unique ID — reference it in Jenkinsfile via `credentialsId: 'your-id'`.

---

## Stage View — reading results

```
        Checkout   Build   Test   Docker Build   Deploy
  #4      2s        14s     8s       22s           6s      ← all green = SUCCESS
  #3      2s        13s    FAIL       —             —       ← failed at Test, rest skipped
  #2      2s        15s     9s       20s           5s
  #1      3s        FAIL    —        —             —       ← failed at Build
```

- Green cell = stage passed (shows duration)
- Red cell = stage failed (pipeline stops here)
- Grey dash = skipped (not reached due to earlier failure)
- Click any cell → logs for that stage only

---

## Console Output

```
Dashboard → job name → build number → Console Output

Last line is always:
  Finished: SUCCESS
  Finished: FAILURE
```

---

## Jenkins vs GitHub Actions

||Jenkins|GitHub Actions|
|---|---|---|
|Runs on|Your own server|GitHub's cloud|
|Config file|`Jenkinsfile` in repo root|`.github/workflows/*.yml`|
|Trigger|Webhook from GitHub|Native GitHub events|
|UI|Web UI at :8080|GitHub Actions tab|
|Job type for FAT|Pipeline only|Workflow|