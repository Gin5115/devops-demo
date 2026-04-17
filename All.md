# DevOps Lab FAT — Master Cheatsheet

## Topics covered

1. [Git](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#git)
2. [GitHub](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#github)
3. [GitHub Actions](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#github-actions)
4. [Jenkins](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#jenkins)
5. [Ansible](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#ansible)
6. [Docker](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#docker)
7. [AWS](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#aws)
8. [Prometheus](https://claude.ai/chat/2652e68a-6988-4d16-b336-0ec63f9c711f#prometheus)

---

# Git, GitHub & GitHub Actions — Cheatsheet

---

## Git

### Three areas

|Area|Description|
|---|---|
|Working directory|Actual files on disk you edit|
|Staging area (index)|Changes selected for next commit|
|Repository (.git)|All committed history|

```
Working dir  →  git add  →  Staging  →  git commit  →  Repository
Repository   →  git checkout / git restore  →  Working dir
```

---

### Config

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.editor "nano"
git config --list
```

|Level|Flag|Scope|File|
|---|---|---|---|
|System|`--system`|All users on machine|/etc/gitconfig|
|Global|`--global`|Your user account|~/.gitconfig|
|Local|`--local`|This repo only|.git/config|

Local overrides global overrides system.

---

### Core workflow

```bash
git init                        # create repo (.git folder)
git status                      # see what's changed
git add filename.py             # stage one file
git add .                       # stage everything
git commit -m "message"         # save snapshot
git log                         # full history
git log --oneline               # compact one line per commit
git log --oneline --graph       # show branch structure
```

---

### Branching & merging

```bash
git branch                      # list branches
git branch feature-x            # create branch
git checkout feature-x          # switch to branch
git checkout -b feature-x       # create + switch in one step
git merge feature-x             # merge into current branch
git branch -d feature-x         # delete merged branch
git branch -D feature-x         # force delete unmerged branch
```

**Resolving a merge conflict:**

```
<<<<<<< HEAD
your version
=======
incoming version
>>>>>>> feature-x
```

Edit the file → remove markers → `git add` → `git commit`

**Reading `git log --oneline --graph`:**

```
*   a1b2c3 Merge feature-x into main
|\
| * f4e5d6 Add feature
|/
* 9g8h7i Initial commit
```

---

### Undoing changes

```bash
git restore app.py              # discard unsaved edits (permanent)
git restore --staged app.py     # unstage a file (edits kept)

git reset --soft HEAD~1         # undo commit, keep changes staged
git reset --mixed HEAD~1        # undo commit, keep changes in working dir
git reset --hard HEAD~1         # undo commit, DELETE changes entirely

git revert <hash>               # safe undo — creates new reverting commit
                                # use this when commit is already pushed

git stash                       # shelve work-in-progress
git stash pop                   # restore shelved work
git stash list                  # see all stashes
git stash drop                  # delete latest stash
git stash apply                 # apply stash without removing it
```

|Situation|Command|
|---|---|
|Edit not staged yet|`git restore <file>`|
|Staged by mistake|`git restore --staged <file>`|
|Committed locally|`git reset HEAD~1`|
|Committed + pushed|`git revert <hash>`|
|Switch branch mid-work|`git stash` / `git stash pop`|

---

### Tags & releases

```bash
git tag                              # list tags
git tag -a v1.0 -m "First release"  # create annotated tag
git tag -a v1.0 <hash> -m "msg"     # tag a past commit
git show v1.0                        # view tag details
git tag -d v1.0                      # delete tag locally

git push origin v1.0                 # push one tag
git push origin --tags               # push all tags
git push origin --delete v1.0        # delete remote tag
```

- Tags are frozen bookmarks — they never move
- Branches move forward, tags stay fixed forever
- Used as release triggers in Jenkins and GitHub Actions (`tags: ['v*']`)

---

## GitHub

### Remote repositories

```bash
git remote add origin <url>          # link local repo to GitHub
git remote -v                        # list remotes
git remote set-url origin <new-url>  # change remote URL
git remote remove origin             # remove remote

git clone <url>                      # download repo (sets up origin automatically)
git push -u origin main              # first push, sets upstream
git push                             # subsequent pushes
git pull origin main                 # fetch + merge latest
git fetch origin                     # download only, don't merge
git merge origin/main                # merge after fetch
```

- `origin` — conventional name for your primary remote
- `-u` flag — sets upstream so future `git push` needs no arguments
- `fetch` = safe, inspect before merging. `pull` = fetch + merge in one step

---

### Forks & pull requests

```bash
# After forking on GitHub:
git clone https://github.com/you/project.git
git remote add upstream https://github.com/owner/project.git

# Create feature branch and work
git checkout -b fix-issue-42
git add . && git commit -m "Fix — closes #42"
git push origin fix-issue-42
# Then open PR on GitHub

# Sync fork with original:
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

**PR lifecycle:** Open → Changes requested → Approved → Merged / Closed

**Same-repo workflow (teams):**

```bash
git checkout -b feature-dashboard
git push origin feature-dashboard
# Open PR: feature-dashboard → main
```

---

## GitHub Actions

### Workflow file location

```
repo/
└── .github/
    └── workflows/
        └── pipeline.yml
```

---

### Complete reference workflow

```yaml
name: Pipeline name                      # shown on Actions tab

# ── TRIGGERS ──────────────────────────────────────────────────────
on:
  push:
    branches: [ main, develop ]          # on push to these branches
    tags: [ 'v*' ]                       # on any tag starting with v
  pull_request:
    branches: [ main ]                   # on PR targeting main
  schedule:
    - cron: '0 9 * * 1'                  # every Monday 9am UTC
  workflow_dispatch:                     # manual run button on GitHub UI

# ── GLOBAL ENV VARS (available to all jobs) ───────────────────────
env:
  APP_ENV: production

# ── JOBS ──────────────────────────────────────────────────────────
jobs:

  test:
    runs-on: ubuntu-latest               # ubuntu-latest / windows-latest / macos-latest / self-hosted
    env:                                 # job-level env var
      REGION: us-east-1

    # Matrix: run this job N times in parallel across versions
    strategy:
      matrix:
        python-version: ['3.9', '3.10', '3.11']
      fail-fast: false                   # don't cancel others if one fails

    steps:

      - name: Checkout code
        uses: actions/checkout@v4        # pre-built action

      - name: Set up Python
        uses: actions/setup-python@v5
        with:                            # inputs to the action
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: pip install -r requirements.txt   # shell command

      - name: Run tests
        run: pytest --verbose
        env:                             # step-level env var
          API_KEY: ${{ secrets.API_KEY }}

      # Multi-line shell command
      - name: Build and verify
        run: |
          echo "Building..."
          python setup.py build
          echo "Done"

      # Bash loop inside a step
      - name: Deploy to multiple servers
        run: |
          for server in server1 server2 server3; do
            ssh ubuntu@$server "docker pull myapp:latest"
          done

      # Save output files as artifacts
      - name: Upload test report
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: reports/

  build:
    runs-on: ubuntu-latest
    needs: test                          # waits for test job to pass first

    steps:
      - uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/myapp:latest

  deploy:
    runs-on: ubuntu-latest
    needs: build                         # waits for build to pass

    steps:
      - name: SSH into EC2 and deploy
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ubuntu
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            docker pull myusername/myapp:latest
            docker stop myapp || true
            docker rm myapp || true
            docker run -d --name myapp -p 80:5000 myusername/myapp:latest
```

---

### Context variables

```yaml
${{ github.ref }}            # refs/heads/main or refs/tags/v1.0
${{ github.sha }}            # full commit hash
${{ github.actor }}          # username who triggered the run
${{ github.repository }}     # owner/repo-name
${{ github.event_name }}     # push / pull_request / schedule etc.
${{ runner.os }}             # Linux / Windows / macOS
${{ matrix.python-version }} # current matrix value
${{ secrets.MY_SECRET }}     # secret value (masked in logs)
${{ env.MY_VAR }}            # environment variable
```

---

### Common pre-built actions

|Action|Purpose|
|---|---|
|`actions/checkout@v4`|Pull repo code onto runner|
|`actions/setup-python@v5`|Install Python|
|`actions/setup-node@v4`|Install Node.js|
|`actions/setup-java@v4`|Install Java|
|`actions/upload-artifact@v4`|Save files from the run|
|`actions/download-artifact@v4`|Retrieve saved files|
|`docker/login-action@v3`|Log in to Docker Hub / ECR|
|`docker/build-push-action@v5`|Build + push Docker image|
|`appleboy/ssh-action@v1`|SSH into server and run commands|
|`aws-actions/configure-aws-credentials`|Set up AWS CLI auth|

---

### Job dependency patterns

```yaml
# Sequential: A → B → C
build:
  needs: test
deploy:
  needs: build

# Fan-in: C waits for both A and B
deploy:
  needs: [test, build]

# Parallel: A and B run at the same time (no needs)
test:
  runs-on: ubuntu-latest
lint:
  runs-on: ubuntu-latest
```

---

### Loops reference

```yaml
# Matrix loop — parallel jobs (job level)
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    version: ['3.9', '3.11']
# Spawns 2×2 = 4 parallel jobs

# Bash loop — sequential iteration (step level)
run: |
  for item in a b c; do
    echo "Processing $item"
  done

# Loop over JSON list
strategy:
  matrix:
    region: ${{ fromJSON('["us-east-1","eu-west-1"]') }}
```

# Jenkins — Cheatsheet

---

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

# Ansible — Cheatsheet

---

## Core concepts

|Term|Description|
|---|---|
|Control node|Your machine — Ansible installed here, runs playbooks|
|Managed node|Target servers — no Ansible needed, only SSH + Python|
|Inventory|File listing all managed nodes|
|Playbook|YAML file describing tasks to run|
|Play|Mapping of tasks to a group of hosts|
|Task|Single call to a module|
|Module|Built-in function (apt, service, copy, user, etc.)|
|Handler|Task that only runs when notified by another task|
|Facts|Auto-collected host info available as variables|

**Key advantage:** Agentless — connects via plain SSH, nothing installed on managed nodes.

---

## Installation

```bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

Install only on the **control node**.

---

## Inventory

### INI format (most common)

```ini
# Ungrouped host
192.168.1.10

# Named host
webserver1 ansible_host=192.168.1.10

# Groups
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=ubuntu
web2 ansible_host=192.168.1.11 ansible_user=ubuntu

[databases]
db1 ansible_host=192.168.1.20 ansible_user=ubuntu

# Group variables
[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/mykey.pem

# Group of groups
[production:children]
webservers
databases
```

### For AWS EC2

```ini
[webservers]
ec2 ansible_host=<public-ip> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/mykey.pem
```

### Host variable reference

|Variable|Purpose|
|---|---|
|`ansible_host`|IP or hostname to connect to|
|`ansible_user`|SSH username|
|`ansible_port`|SSH port (default 22)|
|`ansible_ssh_private_key_file`|Path to .pem key|
|`ansible_python_interpreter`|Python path on managed node|

### Targeting hosts

```bash
ansible all                          # every host
ansible webservers                   # one group
ansible 'webservers:databases'       # multiple groups
ansible 'all:!databases'             # all except databases
ansible web1                         # single host
```

---

## Ad-hoc commands

```bash
# Syntax
ansible <target> -i <inventory> -m <module> -a "<args>" -b

# Connectivity test
ansible all -m ping

# Shell commands
ansible all -m shell -a "uptime"
ansible all -m shell -a "df -h"
ansible all -m shell -a "free -m"

# Copy file
ansible all -m copy -a "src=/local/file.txt dest=/remote/file.txt"

# Install package
ansible webservers -m apt -a "name=nginx state=present" -b
ansible webservers -m apt -a "name=nginx state=absent" -b      # remove
ansible webservers -m apt -a "update_cache=yes" -b             # apt update

# Manage services
ansible webservers -m service -a "name=nginx state=started" -b
ansible webservers -m service -a "name=nginx state=stopped" -b
ansible webservers -m service -a "name=nginx state=restarted" -b
ansible webservers -m service -a "name=nginx enabled=yes" -b

# Create file / directory
ansible all -m file -a "path=/tmp/test state=touch"
ansible all -m file -a "path=/opt/myapp state=directory mode=0755" -b

# Gather facts
ansible all -m setup
ansible all -m setup -a "filter=ansible_os_family"
```

### Output states

|State|Meaning|
|---|---|
|SUCCESS changed: false|Task ran, server already in desired state|
|SUCCESS changed: true|Task ran and made a change|
|FAILED|Task failed — check msg field|
|UNREACHABLE|SSH connection failed|

**Idempotency** — running the same command twice gives the same result. Second run shows `changed: false`.

---

## Running playbooks

```bash
ansible-playbook playbook.yml
ansible-playbook -i inventory.ini playbook.yml
ansible-playbook -i inventory.ini playbook.yml -v         # verbose
ansible-playbook -i inventory.ini playbook.yml --check    # dry run
ansible-playbook -i inventory.ini playbook.yml --diff     # show changes
ansible-playbook -i inventory.ini playbook.yml -e "port=8080"  # extra vars
```

### PLAY RECAP

```
web1 : ok=4  changed=2  unreachable=0  failed=0
```

Want: `failed=0` and `unreachable=0`

---

## Playbook structure

```yaml
---
- name: Play name
  hosts: webservers
  become: yes                        # run as sudo

  vars:
    app_port: 5000
    app_dir: /opt/myapp

  tasks:
    - name: Task name
      module_name:
        param: value

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

---

## Core modules

```yaml
# apt — packages
apt:
  name: nginx
  state: present      # present / absent / latest
  update_cache: yes

# apt — multiple packages
apt:
  name:
    - nginx
    - git
    - python3
  state: present

# service
service:
  name: nginx
  state: started      # started / stopped / restarted / reloaded
  enabled: yes

# copy
copy:
  src: ./file.conf
  dest: /etc/nginx/nginx.conf
  owner: root
  group: root
  mode: '0644'

# template (renders Jinja2 variables)
template:
  src: ./nginx.conf.j2
  dest: /etc/nginx/nginx.conf

# file
file:
  path: /opt/myapp
  state: directory    # directory / touch / absent
  mode: '0755'

# shell
shell: echo "hello" >> /tmp/log.txt

# git
git:
  repo: https://github.com/you/myapp.git
  dest: /opt/myapp
  version: main

# debug
debug:
  msg: "Value is {{ variable }}"

debug:
  var: ansible_default_ipv4
```

---

## Handlers

Run only when notified — used for restarts after config changes:

```yaml
tasks:
  - name: Copy nginx config
    copy:
      src: ./nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: Restart nginx        # only triggers if task changed something

handlers:
  - name: Restart nginx
    service:
      name: nginx
      state: restarted
```

---

## Variables

```yaml
# In playbook
vars:
  app_port: 5000
  app_dir: /opt/myapp

# Usage
"{{ app_port }}"
"{{ app_dir }}/app.py"
"{{ var | default('fallback') }}"
```

### Variable files

```
project/
├── group_vars/
│   ├── all.yml           # all hosts
│   └── webservers.yml    # webservers group only
└── host_vars/
    └── web1.yml          # web1 only
```

### Priority (lowest → highest)

```
inventory vars → playbook vars → group_vars → host_vars → -e cli vars
```

---

## Facts (auto-collected)

```yaml
ansible_hostname                    # web1
ansible_os_family                   # Debian
ansible_distribution                # Ubuntu
ansible_distribution_version        # 22.04
ansible_default_ipv4.address        # 192.168.1.10
ansible_memtotal_mb                 # 2048
ansible_processor_vcpus             # 2
```

```bash
ansible web1 -m setup               # see all facts for a host
```

---

## Conditionals — `when`

```yaml
# Single condition
when: ansible_os_family == "Debian"

# AND — both true
when:
  - ansible_os_family == "Debian"
  - ansible_memtotal_mb >= 1024

# OR
when: ansible_distribution == "Ubuntu" or ansible_distribution == "Debian"
```

---

## Register — capture output

```yaml
- name: Check service
  shell: systemctl is-active myapp
  register: app_status
  ignore_errors: yes

- name: Use result
  debug:
    msg: "{{ app_status.stdout }}"

- name: Conditional on result
  service:
    name: myapp
    state: started
  when: app_status.stdout != "active"
```

|Field|Value|
|---|---|
|`.stdout`|Command output|
|`.rc`|Return code (0 = success)|
|`.failed`|Boolean|

---

## Loops

```yaml
# Simple list
loop:
  - nginx
  - git
  - python3

# List of dicts
loop:
  - { name: alice, shell: /bin/bash }
  - { name: bob,   shell: /bin/bash }

# Loop over variable
loop: "{{ packages }}"

# Merge two lists
loop: "{{ web_packages + app_packages }}"

# With index
loop_control:
  index_var: loop_idx
```

`{{ item }}` = current loop value. `with_items` is old style — use `loop` (Ansible 2.5+).

---

## User management

```yaml
# Create user
user:
  name: alice
  shell: /bin/bash
  home: /home/alice
  create_home: yes
  groups: [sudo, docker]
  append: yes              # append groups, don't replace
  state: present

# System user (no login)
user:
  name: myapp
  system: yes
  shell: /usr/sbin/nologin

# Set password (hashed)
user:
  name: alice
  password: "{{ 'mypassword' | password_hash('sha512') }}"

# Delete user
user:
  name: alice
  state: absent
  remove: yes              # also removes home dir

# Group
group:
  name: developers
  state: present

# SSH key
authorized_key:
  user: alice
  state: present
  key: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
```

---

## Complete real examples

### Install and start Apache

```yaml
---
- name: Web server setup
  hosts: webservers
  become: yes
  tasks:
    - name: Update apt
      apt:
        update_cache: yes

    - name: Install Apache
      apt:
        name: apache2
        state: present

    - name: Start and enable Apache
      service:
        name: apache2
        state: started
        enabled: yes
```

### Create multiple users with SSH keys

```yaml
---
- name: User management
  hosts: all
  become: yes
  vars:
    users:
      - name: alice
        groups: [sudo, docker]
        key: "ssh-rsa AAAA... alice@laptop"
      - name: deploy
        groups: [www-data]
        key: "ssh-rsa AAAA... deploy@ci"
  tasks:
    - name: Create users
      user:
        name: "{{ item.name }}"
        shell: /bin/bash
        groups: "{{ item.groups }}"
        append: yes
        state: present
      loop: "{{ users }}"

    - name: Add SSH keys
      authorized_key:
        user: "{{ item.name }}"
        key: "{{ item.key }}"
        state: present
      loop: "{{ users }}"
```

### Deploy Flask app

```yaml
---
- name: Deploy Flask app
  hosts: webservers
  become: yes
  vars:
    app_dir: /opt/myapp
  tasks:
    - name: Install dependencies
      apt:
        name: [python3, python3-pip, git]
        state: present
        update_cache: yes

    - name: Clone repo
      git:
        repo: https://github.com/you/myapp.git
        dest: "{{ app_dir }}"
        version: main

    - name: Install Python packages
      shell: pip3 install -r {{ app_dir }}/requirements.txt

    - name: Start app service
      service:
        name: myapp
        state: started
        enabled: yes
```

# Docker — Cheatsheet

---

## Core concepts

|Term|Description|
|---|---|
|Image|Read-only template — like a class in OOP|
|Container|Running instance of an image — like an object|
|Dockerfile|Instructions to build an image|
|Docker Hub|Public registry for images|
|Layer|Each Dockerfile instruction adds a cached layer|
|Volume|Persistent storage outside the container|
|Network|How containers communicate|

```
Dockerfile → (docker build) → Image → (docker run) → Container
```

---

## Installation on Ubuntu

```bash
sudo apt remove docker docker-engine docker.io containerd runc
sudo apt update && sudo apt install ca-certificates curl gnupg -y

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update && sudo apt install docker-ce docker-ce-cli containerd.io -y
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER && newgrp docker
docker run hello-world
```

---

## Container commands

```bash
# Run
docker run nginx                          # pull and run
docker run -d nginx                       # detached (background)
docker run -d -p 8080:80 nginx            # port mapping host:container
docker run -d --name mynginx nginx        # named container
docker run -it ubuntu bash                # interactive terminal
docker run --rm ubuntu echo "hi"          # auto-remove on exit
docker run -d --restart unless-stopped nginx   # auto-restart

# List
docker ps                                 # running containers
docker ps -a                              # all including stopped

# Control
docker stop mynginx
docker start mynginx
docker restart mynginx
docker kill mynginx                       # force stop

# Remove
docker rm mynginx                         # remove stopped
docker rm -f mynginx                      # force remove running
docker container prune                    # remove all stopped

# Inspect & debug
docker logs mynginx
docker logs -f mynginx                    # follow logs
docker exec -it mynginx bash              # shell inside container
docker inspect mynginx                    # full details
docker stats                              # live resource usage
docker port mynginx                       # show port mappings
```

---

## Image commands

```bash
docker pull nginx                         # pull latest
docker pull nginx:1.25                    # specific version
docker images                             # list local images
docker rmi nginx                          # remove image
docker image prune                        # remove dangling
docker image prune -a                     # remove all unused
docker build -t myapp:latest .            # build from Dockerfile
docker build -t myapp:1.0 .
docker build --no-cache -t myapp .        # force rebuild all layers
docker push myusername/myapp:latest       # push to Docker Hub
```

---

## Dockerfile — complete reference

```dockerfile
FROM python:3.11-slim            # base image — must be first
LABEL maintainer="you@email.com" # metadata
ENV APP_HOME=/app \              # environment variables
    PYTHONUNBUFFERED=1
WORKDIR /app                     # set working directory
COPY requirements.txt .          # copy from host to image
RUN pip install -r requirements.txt   # run during build
COPY . .                         # copy app code last (cache trick)
RUN useradd -m appuser           # create user
USER appuser                     # switch to non-root user
EXPOSE 5000                      # document port (informational only)
CMD ["python", "app.py"]         # default run command
```

### Dockerfile instructions

|Instruction|Purpose|
|---|---|
|`FROM`|Base image|
|`ENV`|Environment variable|
|`WORKDIR`|Working directory|
|`COPY`|Copy files from host|
|`ADD`|Like COPY + handles URLs/tar|
|`RUN`|Execute during build|
|`EXPOSE`|Document port (does not publish)|
|`USER`|Switch user|
|`CMD`|Default command — overridable|
|`ENTRYPOINT`|Fixed command — args appended|
|`ARG`|Build-time variable only|
|`VOLUME`|Declare mount point|

### CMD vs ENTRYPOINT

```dockerfile
CMD ["python", "app.py"]          # fully replaceable
ENTRYPOINT ["python"]             # fixed — args appended to this
CMD ["app.py"]                    # default arg to ENTRYPOINT
```

### Layer caching — correct order

```dockerfile
COPY requirements.txt .           # rarely changes → cache hit
RUN pip install ...               # skipped if requirements unchanged
COPY . .                          # changes often → always rebuilds from here
```

### .dockerignore

```
__pycache__/
*.pyc
.git/
.env
node_modules/
tests/
```

---

## Common stack Dockerfiles

### Python Flask

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Node.js

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### Nginx static files

```dockerfile
FROM nginx:alpine
COPY ./html /usr/share/nginx/html
EXPOSE 80
```

---

## Volumes

```bash
# Named volumes (Docker manages location)
docker volume create mydata
docker run -d -v mydata:/var/lib/mysql mysql:8
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune

# Bind mount (you specify host path)
docker run -d -v $(pwd):/app myapp:latest
docker run -d -v /host/config:/app/config myapp:latest

# --mount syntax (explicit)
docker run -d --mount type=volume,source=mydata,target=/var/lib/mysql mysql:8
docker run -d --mount type=bind,source=$(pwd),target=/app myapp:latest
```

|Type|Flag|Use case|
|---|---|---|
|Named volume|`-v mydata:/path`|Databases, persistent data|
|Bind mount|`-v /host/path:/path`|Dev — live code editing|
|tmpfs|`--tmpfs /path`|Secrets, temp data (memory only)|

---

## Port mapping

```bash
docker run -d -p 8080:80 nginx           # host:container
docker run -d -p 80:80 -p 443:443 nginx  # multiple ports
docker run -d -p 127.0.0.1:80:80 nginx   # localhost only
```

---

## Environment variables

```bash
docker run -d -e APP_ENV=production myapp
docker run -d -e DB_HOST=localhost -e DB_PORT=3306 myapp
docker run -d --env-file .env myapp       # from file
```

---

## Restart policies

|Policy|Behaviour|
|---|---|
|`no`|Never restart (default)|
|`always`|Always restart|
|`unless-stopped`|Restart unless manually stopped|
|`on-failure`|Restart only on non-zero exit|

---

## Networking

```bash
docker network ls
docker network create mynet
docker network create --driver bridge mynet
docker network create --subnet 172.20.0.0/16 mynet
docker network inspect mynet
docker network connect mynet mycontainer
docker network disconnect mynet mycontainer
docker network rm mynet
docker network prune
```

### Network drivers

|Driver|Use case|
|---|---|
|`bridge`|Default — container to container on same host|
|`host`|No isolation — container uses host network|
|`none`|Fully isolated — no network access|
|`overlay`|Multi-host (Docker Swarm / Kubernetes)|

### Default bridge vs custom bridge

```bash
# Default bridge — containers use IP, no DNS
docker run -d --name web nginx
docker run -d --name db mysql
# web cannot reach db by name

# Custom bridge — automatic DNS by container name
docker network create appnet
docker run -d --name web --network appnet nginx
docker run -d --name db  --network appnet mysql
# web can reach db at hostname "db"
```

---

## Docker Compose

### docker-compose.yml structure

```yaml
version: '3.8'

services:
  web:
    build: .                            # from Dockerfile
    # image: nginx                      # or from Docker Hub
    container_name: myapp-web
    ports:
      - "80:5000"
    environment:
      - APP_ENV=production
      - DB_HOST=db                      # use service name as hostname
    env_file:
      - .env
    volumes:
      - ./app:/app                      # bind mount
      - mydata:/app/data                # named volume
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - appnet

  db:
    image: mysql:8
    environment:
      - MYSQL_ROOT_PASSWORD=secret
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      retries: 5
    networks:
      - appnet

volumes:
  mysql-data:

networks:
  appnet:
    driver: bridge
```

### Compose commands

```bash
docker compose up                       # start foreground
docker compose up -d                    # start background
docker compose up --build               # rebuild images first
docker compose up -d --scale web=3      # scale service to 3 instances
docker compose down                     # stop + remove containers + network
docker compose down -v                  # also remove volumes
docker compose stop                     # stop without removing
docker compose start                    # start stopped containers
docker compose ps                       # list service containers
docker compose logs                     # all logs
docker compose logs -f web              # follow specific service
docker compose exec web bash            # shell in running container
docker compose build                    # rebuild images
```

---

## Load balancing with Nginx

### nginx.conf

```nginx
upstream flask_app {
    server flask-app-1:5000;      # round robin (default)
    server flask-app-2:5000;
    server flask-app-3:5000;
}

server {
    listen 80;
    location / {
        proxy_pass http://flask_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Load balancing algorithms

```nginx
upstream backend {
    # Round robin — default, no keyword needed
    server app1:5000;
    server app2:5000;
}

upstream backend {
    least_conn;              # least connections
    server app1:5000;
    server app2:5000;
}

upstream backend {
    ip_hash;                 # session persistence
    server app1:5000;
    server app2:5000;
}

upstream backend {
    server app1:5000 weight=3;   # weighted
    server app2:5000 weight=1;
}
```

### Compose with Nginx load balancer

```yaml
version: '3.8'
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - flask-app
    networks:
      - appnet

  flask-app:
    build: .
    networks:
      - appnet
    # no port mapping — internal only

networks:
  appnet:
```

```bash
# Scale at runtime
docker compose up -d --scale flask-app=3
```

---

## Full run command reference

```bash
docker run -d \
  --name myapp \
  -p 80:5000 \
  -v myapp-data:/app/data \
  -v $(pwd)/config:/app/config \
  -e APP_ENV=production \
  --env-file .env \
  --network appnet \
  --restart unless-stopped \
  myapp:latest
```

# AWS — Cheatsheet

---

## Global Infrastructure

|Term|Description|
|---|---|
|Data center|Physical building with servers — you never touch this|
|Availability Zone (AZ)|One or more data centers, physically separate, e.g. ap-south-1a|
|Region|Cluster of 2+ AZs, e.g. ap-south-1 (Mumbai), us-east-1 (N. Virginia)|
|Edge location|CloudFront CDN PoP — 400+ worldwide, closer to users than regions|

### Key regions

|Code|Location|
|---|---|
|us-east-1|N. Virginia (most services launch here first)|
|ap-south-1|Mumbai|
|ap-southeast-1|Singapore|
|eu-west-1|Ireland|

### Cloud models

|Model|Description|
|---|---|
|Public cloud|Everything on AWS|
|On-premise|Your own data center|
|Hybrid|Mix — on-premise + AWS connected via VPN or Direct Connect|

### Pricing models

|Model|Description|Use case|
|---|---|---|
|On-demand|Pay per hour/second|Testing, unpredictable workloads|
|Reserved|1 or 3 year commitment, 72% discount|Steady workloads|
|Spot|Bid for unused capacity, 90% discount|Fault-tolerant batch jobs|
|Free tier|750 hrs/month t2.micro, 12 months|Learning, FAT|

---

## VPC & Networking

### Key components

|Term|Description|
|---|---|
|VPC|Your private isolated network in AWS|
|CIDR block|IP range of VPC e.g. 10.0.0.0/16 = 65,536 IPs|
|Subnet|Subdivision of VPC within one AZ|
|Public subnet|Has route to Internet Gateway — internet accessible|
|Private subnet|No IGW route — internal only|
|Internet Gateway (IGW)|Door between VPC and internet|
|NAT Gateway|Lets private subnet instances reach internet (outbound only)|
|Route table|Rules for where traffic goes|
|Elastic IP (EIP)|Static public IP — doesn't change on stop/start|

### Public IP vs Elastic IP

||Public IP|Elastic IP|
|---|---|---|
|Changes on stop/start|Yes|No|
|Cost|Free|Free when attached, charged when not|

### Route table examples

```
Public subnet:
  10.0.0.0/16  → local
  0.0.0.0/0    → igw-xxx     (internet)

Private subnet:
  10.0.0.0/16  → local
  0.0.0.0/0    → nat-xxx     (outbound only)
```

### Key ports

|Port|Use|
|---|---|
|22|SSH|
|80|HTTP|
|443|HTTPS|
|3306|MySQL|
|8080|Jenkins / alt HTTP|
|5000|Flask|
|50000|Jenkins agents|

### Security Groups vs NACLs

||Security Group|NACL|
|---|---|---|
|Level|Instance|Subnet|
|State|Stateful|Stateless|
|Rules|Allow only|Allow and Deny|
|Default|Deny all inbound|Allow all|

**Stateful** = responses automatically allowed. Only need inbound rule.

---

## IAM

### Components

|Term|Description|
|---|---|
|Root account|Unlimited access — use only for billing, enable MFA|
|IAM user|Identity for a person or app — has only granted permissions|
|IAM group|Collection of users sharing the same policies|
|Policy|JSON document defining allow/deny actions on resources|
|Role|Temporary credentials — for EC2, Lambda, cross-account access|

### Policy structure

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:StartInstances", "ec2:StopInstances"],
    "Resource": "*"
  }]
}
```

**Deny always overrides Allow.**

### Common managed policies

|Policy|Access|
|---|---|
|AdministratorAccess|Full access to everything|
|AmazonEC2FullAccess|Full EC2 control|
|AmazonS3FullAccess|Full S3 control|
|ReadOnlyAccess|View everything, change nothing|

### Attaching role to EC2

```
IAM → Roles → Create role
→ Trusted entity: AWS service → EC2
→ Attach policy: e.g. AmazonS3FullAccess
→ Name: ec2-s3-role → Save

EC2 → Instance → Actions → Security
→ Modify IAM role → select role
```

### IAM best practices

```
Never use root for daily tasks
Enable MFA on root and admin users
Least privilege — only permissions needed
Use groups, not individual user policies
Use roles for EC2/services — never hardcode keys
Rotate access keys regularly
```

### AWS Organizations

```
Management account
├── OU: Production
│   ├── prod-web account
│   └── prod-db account
└── OU: Development
    └── dev account
```

SCPs (Service Control Policies) — set maximum permissions across accounts, override IAM.

---

## EC2

### Key terms

|Term|Description|
|---|---|
|AMI|Template — OS + software. e.g. Ubuntu 22.04 LTS|
|Instance type|Hardware spec — CPU, RAM|
|Key pair|SSH credentials — download .pem once, don't lose it|
|Security group|Virtual firewall for the instance|
|EBS|Hard drive attached to instance|
|User data|Script that runs automatically on first boot|

### Instance type naming

```
t  2  .  micro
↑  ↑     ↑
│  │     Size: nano/micro/small/medium/large/xlarge
│  └──── Generation (higher = newer)
└─────── Family: t=burstable, m=general, c=compute, r=memory
```

t2.micro = 1 vCPU, 1GB RAM — **free tier eligible**

### Launch steps

```
EC2 → Instances → Launch instances

1. Name: my-web-server
2. AMI: Ubuntu 22.04 LTS (free tier)
3. Instance type: t2.micro
4. Key pair: Create new → download .pem
5. Network: VPC + subnet + security group
   Inbound: SSH port 22 My IP
            HTTP port 80 0.0.0.0/0
            HTTPS port 443 0.0.0.0/0
6. Storage: 8GB gp3 (default)
7. User data (optional): paste bash script
8. Launch instance
```

### SSH into instance

```bash
chmod 400 mykey.pem
ssh -i mykey.pem ubuntu@<public-ip>

# Default users:
# ubuntu      → Ubuntu AMI
# ec2-user    → Amazon Linux
# admin       → Debian
```

### User data — auto-run on first boot

```bash
#!/bin/bash
apt update -y
apt install -y apache2
systemctl start apache2
systemctl enable apache2
echo "<h1>Hello from EC2</h1>" > /var/www/html/index.html
```

Paste in: Advanced details → User data when launching.

### Instance states

|State|Meaning|
|---|---|
|Pending|Starting up|
|Running|Active — billed|
|Stopped|Off — billed for EBS only|
|Terminated|Deleted permanently — unrecoverable|

**Stop ≠ Terminate. Stop = shut down. Terminate = delete forever.**

### Instance metadata (from inside EC2)

```bash
curl http://169.254.169.254/latest/meta-data/public-ipv4
curl http://169.254.169.254/latest/meta-data/instance-id
curl http://169.254.169.254/latest/meta-data/instance-type
```

---

## Security Groups

### Creating a security group

```
EC2 → Security Groups → Create security group
Name: my-web-sg
VPC: select VPC

Inbound rules:
  SSH      TCP  22    My IP       SSH access
  HTTP     TCP  80    0.0.0.0/0   Web traffic
  HTTPS    TCP  443   0.0.0.0/0   HTTPS
  Custom   TCP  8080  0.0.0.0/0   Jenkins (if needed)

Outbound rules:
  All traffic  All  All  0.0.0.0/0   (default)
```

### Source options

```
0.0.0.0/0         → entire internet
203.45.67.89/32   → single IP
10.0.0.0/16       → IP range
sg-xxxxxxxx       → another security group
My IP             → your current public IP
```

### Attach to instance

```
During launch: Network settings → select security group
After launch:  Instance → Actions → Security → Change security groups
```

Multiple security groups per instance — rules combined (union).

### Common setups

**Web server:**

```
22   My IP      SSH
80   0.0.0.0/0  HTTP
443  0.0.0.0/0  HTTPS
```

**Jenkins:**

```
22    My IP      SSH
8080  0.0.0.0/0  Jenkins UI
50000 0.0.0.0/0  Agent port
```

**Database (private — never public):**

```
3306  sg-web-server  MySQL from web servers only
```

### Connectivity troubleshooting

```
1. Instance running?          → EC2 console check state
2. Port open in SG?           → check inbound rules
3. Subnet public?             → route table has 0.0.0.0/0 → IGW
4. Instance has public IP?    → check Public IPv4
5. OS firewall blocking?      → sudo ufw status
6. App running?               → ssh in, systemctl status
```

---

## EBS — Elastic Block Store

### What is EBS?

Persistent block storage (hard drive) attached to EC2. Data survives instance stop/start. Does not survive termination by default unless "Delete on termination" is unchecked.

### EBS volume types

|Type|Use case|
|---|---|
|gp3|General purpose SSD — default, good for most workloads|
|gp2|Older general purpose SSD|
|io2|High performance SSD — databases needing high IOPS|
|st1|Throughput HDD — big data, log processing|
|sc1|Cold HDD — infrequent access, lowest cost|

### Creating and attaching a volume

```
EC2 → Elastic Block Store → Volumes → Create volume

Volume type: gp3
Size: 10 GiB
Availability Zone: MUST match your instance's AZ (e.g. ap-south-1a)
→ Create volume

Select the new volume → Actions → Attach volume
→ Instance: select your EC2 → Device: /dev/xvdf
→ Attach
```

### Mount the volume on Ubuntu (after attaching)

```bash
# 1. Check it appeared
lsblk
# Shows xvdf as unformatted disk

# 2. Format it (first time only — WIPES existing data)
sudo mkfs -t ext4 /dev/xvdf

# 3. Create mount point
sudo mkdir /mydata

# 4. Mount it
sudo mount /dev/xvdf /mydata

# 5. Verify
df -h

# 6. Auto-mount on reboot (add to /etc/fstab)
echo "/dev/xvdf  /mydata  ext4  defaults,nofail  0  2" | sudo tee -a /etc/fstab
```

### Detach a volume

```bash
# Unmount first
sudo umount /mydata

# Then in console:
EC2 → Volumes → select volume → Actions → Detach volume
```

### EBS Snapshots — backups

```
Volumes → select volume → Actions → Create snapshot
→ Give it a description → Create snapshot

Restore:
Snapshots → select → Actions → Create volume from snapshot
```

---

## Hosting a website with Apache on EC2

### Complete setup from scratch

```bash
# 1. SSH into instance
ssh -i mykey.pem ubuntu@<public-ip>

# 2. Update and install Apache
sudo apt update -y
sudo apt install apache2 -y

# 3. Start and enable Apache
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2        # confirm running

# 4. Check default page works
# Open browser → http://<public-ip>
# Should see "Apache2 Ubuntu Default Page"

# 5. Deploy your website
sudo rm /var/www/html/index.html     # remove default page
sudo nano /var/www/html/index.html   # create your page

# Or copy files
sudo cp -r /home/ubuntu/mysite/* /var/www/html/

# 6. Set correct permissions
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

### Security group needed

```
Port 80   TCP   0.0.0.0/0   HTTP — must be open
Port 443  TCP   0.0.0.0/0   HTTPS (if using SSL)
Port 22   TCP   My IP       SSH
```

### Apache useful commands

```bash
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2        # reload config without downtime
sudo systemctl status apache2

# Config file
sudo nano /etc/apache2/apache2.conf

# Virtual host config
sudo nano /etc/apache2/sites-available/000-default.conf

# Logs
sudo tail -f /var/log/apache2/access.log
sudo tail -f /var/log/apache2/error.log
```

### Apache virtual host — serve multiple sites

```apache
<VirtualHost *:80>
    ServerName mysite.com
    DocumentRoot /var/www/mysite
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

---

## AWS Load Balancing (ALB)

### Types of load balancers

|Type|Use case|
|---|---|
|ALB (Application)|HTTP/HTTPS — routes by path, host, headers|
|NLB (Network)|TCP/UDP — extreme performance, static IP|
|CLB (Classic)|Legacy — avoid for new setups|

ALB is what you use for web apps.

### Key components

|Term|Description|
|---|---|
|Load balancer|Entry point — receives traffic and distributes|
|Listener|Rules on a port (e.g. port 80 HTTP)|
|Target group|Pool of EC2 instances that receive traffic|
|Health check|ALB pings instances — removes unhealthy ones automatically|

### Creating an ALB

```
EC2 → Load Balancers → Create load balancer → Application Load Balancer

Name: my-alb
Scheme: Internet-facing
IP type: IPv4
VPC: select VPC
Subnets: select at least 2 public subnets in different AZs

Security group: allow port 80 and 443 inbound

Listener: HTTP port 80 → forward to target group

Target group:
  Type: Instances
  Protocol: HTTP
  Port: 80
  Health check path: /
  → Register targets: select your EC2 instances

→ Create load balancer
```

### After creation

```
DNS name: my-alb-123456789.ap-south-1.elb.amazonaws.com
Use this instead of individual EC2 IPs
Point your domain CNAME to this DNS name
```

### Health checks

```
Protocol: HTTP
Path: /                     # ALB hits this URL on each instance
Healthy threshold: 2        # 2 consecutive successes = healthy
Unhealthy threshold: 3      # 3 consecutive failures = removed from rotation
Timeout: 5 seconds
Interval: 30 seconds
```

---

## Connectivity checklist for FAT

```
Can't SSH?
  → Port 22 open in security group? Source = My IP
  → chmod 400 mykey.pem done?
  → Correct username? (ubuntu for Ubuntu)
  → Instance running?

Can't reach website?
  → Port 80 open in security group? Source = 0.0.0.0/0
  → Apache running? sudo systemctl status apache2
  → Public IP correct?
  → Using http:// not https:// ?

Volume not showing?
  → Same AZ as instance?
  → lsblk to confirm attached
  → Formatted and mounted?
  → /etc/fstab for persistence?
```

# Prometheus — Cheatsheet

---

## What is Prometheus?

An open-source monitoring and alerting toolkit. It scrapes metrics from targets at regular intervals, stores them as time-series data, and lets you query them.

**Pull-based** — Prometheus pulls metrics from targets (not the other way around).

---

## Architecture

```
Targets (apps, servers)
  └── expose metrics at /metrics endpoint
        ↑
  Prometheus server scrapes them
        ↓
  Time-series database (local storage)
        ↓
  PromQL queries
        ↓
  Grafana (visualization) or Alertmanager (alerts)
```

### Key components

|Component|Description|
|---|---|
|Prometheus server|Scrapes, stores, and serves metrics|
|Exporter|Agent that exposes metrics from a target|
|Node Exporter|Exposes Linux host metrics (CPU, RAM, disk)|
|Alertmanager|Handles alerts from Prometheus rules|
|Grafana|Dashboard UI — connects to Prometheus as data source|
|/metrics endpoint|HTTP endpoint where targets expose metrics|

---

## Installation

### Via Docker (easiest)

```bash
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

### Via binary on Ubuntu

```bash
# Download
wget https://github.com/prometheus/prometheus/releases/download/v2.45.0/prometheus-2.45.0.linux-amd64.tar.gz
tar xvf prometheus-2.45.0.linux-amd64.tar.gz
cd prometheus-2.45.0.linux-amd64

# Run
./prometheus --config.file=prometheus.yml
```

**Access UI:** `http://localhost:9090`

---

## prometheus.yml — config file

```yaml
global:
  scrape_interval: 15s         # how often to scrape targets
  evaluation_interval: 15s     # how often to evaluate rules

scrape_configs:

  # Prometheus scrapes itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Scrape Node Exporter
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']

  # Scrape a Flask app
  - job_name: 'myapp'
    static_configs:
      - targets: ['localhost:5000']
    metrics_path: /metrics      # default is /metrics

  # Scrape multiple EC2 instances
  - job_name: 'webservers'
    static_configs:
      - targets:
          - '10.0.1.10:9100'
          - '10.0.1.11:9100'
          - '10.0.1.12:9100'
```

---

## Node Exporter — host metrics

Exposes Linux OS metrics at port `9100`.

### Install on Ubuntu

```bash
# Download
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xvf node_exporter-1.6.1.linux-amd64.tar.gz
cd node_exporter-1.6.1.linux-amd64

# Run
./node_exporter

# Or via Docker
docker run -d \
  --name node-exporter \
  -p 9100:9100 \
  prom/node-exporter
```

**Metrics available at:** `http://localhost:9100/metrics`

### What Node Exporter exposes

```
node_cpu_seconds_total          CPU usage
node_memory_MemAvailable_bytes  Available memory
node_disk_io_time_seconds_total Disk I/O
node_filesystem_avail_bytes     Disk space
node_network_receive_bytes_total Network traffic
node_load1                      1-minute load average
```

---

## PromQL — query language

Query metrics in the Prometheus UI at `http://localhost:9090`.

### Basic queries

```promql
# Instant vector — current value
node_memory_MemAvailable_bytes

# Filter by label
node_cpu_seconds_total{mode="idle"}
node_cpu_seconds_total{instance="localhost:9100", mode="user"}

# All labels for a metric
up

# Check if target is up (1=up, 0=down)
up{job="node"}
```

### Functions

```promql
# Rate — per-second rate over 5 min window
rate(node_cpu_seconds_total[5m])

# Average over time
avg_over_time(node_memory_MemAvailable_bytes[10m])

# Sum across all instances
sum(node_memory_MemAvailable_bytes)

# CPU usage percentage
100 - (avg by (instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Free memory in MB
node_memory_MemAvailable_bytes / 1024 / 1024

# Disk usage percentage
100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes)
```

---

## Ports reference

|Service|Port|
|---|---|
|Prometheus UI|9090|
|Node Exporter|9100|
|Alertmanager|9093|
|Grafana|3000|

---

## Grafana integration

```bash
# Run Grafana
docker run -d \
  --name grafana \
  -p 3000:3000 \
  grafana/grafana
```

```
Access: http://localhost:3000
Default login: admin / admin

Add data source:
  Configuration → Data sources → Add data source
  → Prometheus
  → URL: http://localhost:9090
  → Save & Test

Create dashboard:
  + → Dashboard → Add panel
  → Write PromQL query
  → Select visualization type (graph, gauge, stat)
  → Apply
```

---

## Docker Compose — full monitoring stack

```yaml
version: '3.8'

services:

  prometheus:
    image: prom/prometheus
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    restart: unless-stopped

volumes:
  prometheus-data:
  grafana-data:
```

```bash
docker compose up -d
```

---

## Key concepts for quiz

```
Pull-based         Prometheus pulls metrics, targets don't push
Scrape interval    How often Prometheus collects metrics (default 15s)
Exporter           Exposes metrics in Prometheus format from a system
/metrics           Standard HTTP endpoint all targets expose
Time-series        Metric name + labels + timestamp + value
Labels             Key=value pairs to filter/group metrics e.g. {job="web"}
PromQL             Prometheus Query Language for querying stored metrics
Grafana            Visualization layer — NOT part of Prometheus itself
Alertmanager       Handles alert routing, deduplication, notifications
```

---

## Monitoring flow summary

```
EC2 / App
  └── Node Exporter running on port 9100
        ↑ scrape every 15s
  Prometheus (port 9090)
        ↓ query with PromQL
  Grafana (port 3000)
        └── dashboards showing CPU, memory, disk, network
```