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