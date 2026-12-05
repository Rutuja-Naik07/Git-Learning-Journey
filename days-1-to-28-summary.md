# 🎮 Git Quest: Days 1 to 28 at a Glance

**Created by Rutuja Naik**

Yesterday you planned work with issues and boards. Today you hired a **robot helper**: **GitHub Actions** runs tasks for you automatically every time something happens in your repo. This page recaps every day so far and explains Day 28 in detail.

## 🗺️ The journey so far

```mermaid
flowchart LR
  W1["Week 1 🐣<br/>Days 1-7"] --> W2["Week 2 🌿<br/>Days 8-14"] --> W3["Week 3 🚀<br/>Days 15-21"]
  W3 --> W4["Week 4 🏆<br/>Level Up<br/>Days 22-30<br/>(28 ✅)"]
```

| Day | Topic | One-line takeaway |
|-----|-------|-------------------|
| 1 | Git vs GitHub | Git saves your work. GitHub shares it. |
| 2 | `git init` and your first commit | A commit is a save point. |
| 3 | The 3 areas of Git | Desk, packing table, cupboard. |
| 4 | `git add` and good commit messages | A message is the label on the box. |
| 5 | `git log` | `HEAD` means "you are here". |
| 6 | `git diff` | Red pen = removed, green pen = added. |
| 7 | Week 1 recap | Put it all together. |
| 8 | `.gitignore` | A "do not pack" list. |
| 9 | `git restore` and `git reset` | Pick the right undo. |
| 10 | `git commit --amend` | Reopen the last box. |
| 11 | What is a branch? | A sticky note on a commit. |
| 12 | `git switch` and `git branch` | Switching swaps your files. |
| 13 | `git merge` | Join two timelines. |
| 14 | Week 2 recap | The branching loop. |
| 15 | Remotes and `git push` | Send commits up to GitHub. |
| 16 | `git clone` | Copy a whole repo from GitHub. |
| 17 | `git fetch` vs `git pull` | Fetch = look. Pull = look and update. |
| 18 | Merge conflicts | When two edits clash, you pick the winner. |
| 19 | Forks | Your own copy of someone else's repo. |
| 20 | Pull requests | Ask for your branch to be merged. |
| 21 | Week 3 recap | The whole GitHub flow. |
| 22 | `git stash` | Pocket unfinished work. |
| 23 | `git rebase` | Re-attach your branch for a straight history. |
| 24 | `git cherry-pick` | Copy just one commit. |
| 25 | Tags and releases | A gold sticker on an important commit. |
| 26 | `git reflog` | The diary that lets you undo almost anything. |
| 27 | Issues and Projects | Plan, track and close the loop. |
| 28 | GitHub Actions | A robot that runs tasks whenever something happens. |

## 🤖 Day 28 in detail: GitHub Actions

### The idea

Some jobs are boring and repetitive: run the tests, check the code, publish a release. **GitHub Actions** lets a **robot** do them for you, automatically, on GitHub's computers, every time something happens (a push, a pull request, a timer, a button press).

You describe the robot's job in a small text file called a **workflow**.

```mermaid
flowchart LR
  A["⚡ Event<br/>(you push)"] --> B["🖥️ Runner<br/>(a fresh virtual machine)"]
  B --> C["📋 Steps<br/>(run commands)"]
  C --> D["✅ or ❌<br/>result"]
```

### The building blocks

| Word | Meaning |
|------|---------|
| **Workflow** | One automated process, saved as a `.yml` file in `.github/workflows/` |
| **Event** (`on:`) | What starts it: `push`, `pull_request`, `schedule`, `workflow_dispatch` (manual button) |
| **Job** | A group of steps that run together |
| **Runner** (`runs-on:`) | The machine that runs the job, for example `ubuntu-latest` |
| **Step** | One task: a shell command (`run:`) or a ready-made **action** (`uses:`) |
| **Action** | A reusable building block, e.g. `actions/checkout@v4` |

### Your first workflow

Save this as **`.github/workflows/hello.yml`**:

```yaml
name: Hello Actions

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the code
        uses: actions/checkout@v4

      - name: Say hello
        run: echo "Hello from GitHub Actions!"

      - name: Who woke me up?
        run: echo "Triggered by ${{ github.actor }}"

      - name: List the files
        run: ls -la
```

| Line | What it does |
|------|--------------|
| `name:` | A friendly title |
| `on:` | Start on every push to `main`, **or** when you press **Run workflow** |
| `jobs:` → `say-hello:` | One job called `say-hello` |
| `runs-on: ubuntu-latest` | Run it on a fresh Linux machine |
| `uses: actions/checkout@v4` | Download your repo's files onto that machine |
| `run:` | Run a shell command |
| `${{ github.actor }}` | Fills in the name of whoever triggered it |

### YAML in 4 rules

1. **Indentation is structure.** Use **2 spaces**, never tabs.
2. `key: value` pairs.
3. Lists start with `-`.
4. A wrong indent is the #1 cause of errors. Compare carefully.

### Hands-on

Work in a repo you own (`push-lab` or `git-quest`).

```bash
mkdir -p .github/workflows
# create .github/workflows/hello.yml with the YAML above (use your editor)
git add .
git commit -m "Add hello workflow"
git push
```

**Watch the robot:**

1. On GitHub, open your repo and click the **Actions** tab.
2. Click the newest run, then the job **say-hello**.
3. Expand each step to read its log. A green ✅ means success.

**Run it by hand:** Actions → **Hello Actions** → **Run workflow**. (That works because of `workflow_dispatch`.)

### 💥 Break it on purpose

Add a failing step, push, and see a red ❌:

```yaml
      - name: Fail on purpose
        run: exit 1
```

Read the log, delete the step, push again, and watch it turn green. Failing checks also show as ❌ next to commits and pull requests.

### 🛟 Good to know

- **Free to start.** Public repos get free minutes, and private repos get a monthly allowance.
- **Real jobs:** run tests on every pull request, check formatting, build and publish releases, deploy a website (**tomorrow: GitHub Pages**).
- **Never paste secrets into YAML.** Store them in **Settings → Secrets and variables → Actions** and use `${{ secrets.NAME }}`.
- **Pin versions** of third-party actions (like `@v4`) and trust them carefully.
- **Schedule:** `on: schedule: - cron: "0 9 * * 1"` runs on a timer (here, Mondays at 09:00 UTC).

## 🧰 Combined cheat sheet (Days 1 to 28)

| Command / action | What it does | Day |
|------------------|--------------|-----|
| `git init` / `git add` / `git commit -m` | Create, pack and save | 2 to 4 |
| `git switch -c` / `git merge` | Branch and merge | 12, 13 |
| `git push` / `git clone` / `git pull` | Work with GitHub | 15 to 17 |
| Fork, pull request | Collaborate | 19, 20 |
| `git stash` / `rebase` / `cherry-pick` | Level-up tools | 22 to 24 |
| `git tag` / `git reflog` | Milestones / safety net | 25, 26 |
| Issues and Projects | Plan and track | 27 |
| `.github/workflows/*.yml` | Where workflows live | 28 |
| `on:` / `jobs:` / `runs-on:` / `steps:` | The skeleton of a workflow | 28 |
| `uses:` / `run:` | A ready-made action / a shell command | 28 |

## 🧠 Day 28 mini quiz

1. Which folder holds workflow files?
2. Name the main building blocks of a workflow.
3. What does `uses: actions/checkout@v4` do?

<details>
<summary>👀 Click to see the answers</summary>

1. `.github/workflows/`
2. An event (`on:`), jobs, a runner (`runs-on:`) and steps.
3. It downloads your repository's files onto the runner so the next steps can use them.

</details>

## ✅ Skills unlocked so far

- [x] Everything from Weeks 1 to 3 (commits, undo, branches, GitHub, PRs)
- [x] Stash, rebase, cherry-pick, tags, reflog
- [x] Issues and Projects boards
- [x] Write and run a GitHub Actions workflow
- [x] Read a workflow run and fix a failing one

## 🔜 Coming up in Week 4: Level Up 🏆

| Day | Topic |
|-----|-------|
| 29 | GitHub Pages or a profile README |
| 30 | Finale: full cheat sheet and what's next |

## 📌 Your Day 28 commit

| File | Message |
|------|---------|
| `days-1-to-28-summary.md` | `docs(day28): add days 1-28 summary and github-actions notes` |

---

<p align="center"><i>Progress: 28 / 30 days complete. Robot hired! 🐱</i></p>
