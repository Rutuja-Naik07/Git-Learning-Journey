# 🏆 Git Quest: The Complete Series (Days 1 to 30)

**Created by Rutuja Naik**

## 🎉 You did it!

Thirty days ago you asked *"What is Git?"* Today you can create repositories, write clear commits, branch and merge, undo mistakes, collaborate on GitHub, automate with Actions and publish a website. This page is your **finale**: the whole journey, the **full cheat sheet**, a final quiz, a capstone quest and **what to learn next**.

## 🗺️ Your 30-day journey

```mermaid
flowchart LR
  W1["Week 1 🐣<br/>First Steps<br/>Days 1-7"] --> W2["Week 2 🌿<br/>Undo and Branch<br/>Days 8-14"]
  W2 --> W3["Week 3 🚀<br/>GitHub Superpowers<br/>Days 15-21"]
  W3 --> W4["Week 4 🏆<br/>Level Up<br/>Days 22-30"]
```

### Week 1: First Steps 🐣

| Day | Topic | One-line takeaway |
|-----|-------|-------------------|
| 1 | Git vs GitHub | Git saves your work. GitHub shares it. |
| 2 | `git init` and your first commit | A commit is a save point. |
| 3 | The 3 areas of Git | Desk, packing table, cupboard. |
| 4 | `git add` and good commit messages | A message is the label on the box. |
| 5 | `git log` | `HEAD` means "you are here". |
| 6 | `git diff` | Red pen = removed, green pen = added. |
| 7 | Week 1 recap | Put it all together. |

### Week 2: Undo and Branch 🌿

| Day | Topic | One-line takeaway |
|-----|-------|-------------------|
| 8 | `.gitignore` | A "do not pack" list. |
| 9 | `git restore` and `git reset` | Pick the right undo. |
| 10 | `git commit --amend` | Reopen the last box. |
| 11 | What is a branch? | A sticky note on a commit. |
| 12 | `git switch` and `git branch` | Switching swaps your files. |
| 13 | `git merge` | Join two timelines. |
| 14 | Week 2 recap | The branching loop. |

### Week 3: GitHub Superpowers 🚀

| Day | Topic | One-line takeaway |
|-----|-------|-------------------|
| 15 | Remotes and `git push` | Send commits up to GitHub. |
| 16 | `git clone` | Copy a whole repo from GitHub. |
| 17 | `git fetch` vs `git pull` | Fetch = look. Pull = look and update. |
| 18 | Merge conflicts | When two edits clash, you pick the winner. |
| 19 | Forks | Your own copy of someone else's repo. |
| 20 | Pull requests | Ask for your branch to be merged. |
| 21 | Week 3 recap | The whole GitHub flow. |

### Week 4: Level Up 🏆

| Day | Topic | One-line takeaway |
|-----|-------|-------------------|
| 22 | `git stash` | Pocket unfinished work. |
| 23 | `git rebase` | Re-attach your branch for a straight history. |
| 24 | `git cherry-pick` | Copy just one commit. |
| 25 | Tags and releases | A gold sticker on an important commit. |
| 26 | `git reflog` | The diary that lets you undo almost anything. |
| 27 | Issues and Projects | Plan, track and close the loop. |
| 28 | GitHub Actions | A robot that runs tasks automatically. |
| 29 | GitHub Pages and a profile README | Put your work on the web. |
| 30 | **Finale** | You are here 🏆 |

## 🧠 The big picture in one diagram

```mermaid
flowchart LR
  A["🪑 Working directory<br/>(desk)"] -- "git add" --> B["📦 Staging area<br/>(packing table)"]
  B -- "git commit" --> C["🗄️ Local repository<br/>(cupboard)"]
  C -- "git push" --> D["☁️ GitHub<br/>(remote: origin)"]
  D -- "git fetch / git pull" --> C
  D -- "pull request + merge" --> D
```

## 🧰 The full cheat sheet

### 🛠️ Setup

| Command | What it does |
|---------|--------------|
| `git --version` | Check Git is installed |
| `git config --global user.name "Name"` | Tell Git who you are |
| `git init -b main` | Create a repository here |
| `git clone <url>` | Copy a repo from GitHub |

### 🔁 The daily loop

| Command | What it does |
|---------|--------------|
| `git status` | Which area is each file in? |
| `git add <file>` / `git add .` | Desk → packing table |
| `git commit -m "message"` | Packing table → cupboard |
| `git log --oneline` | Read your history |

### 🔍 Look around

| Command | What it does |
|---------|--------------|
| `git diff` / `git diff --staged` | Compare desk, table, cupboard |
| `git show <hash>` | Open one commit |
| `git log --oneline --graph --all` | See every branch as a map |
| `.gitignore` | Tell Git which files to skip |

### ↩️ Undo and fix

| Command | What it does |
|---------|--------------|
| `git restore --staged <file>` | Unstage, keep your edits |
| `git restore <file>` | Discard edits ⚠️ |
| `git reset --soft HEAD~1` | Undo a commit, keep changes staged |
| `git reset --hard HEAD~1` | Undo a commit, delete changes ⚠️ |
| `git commit --amend` | Fix the last commit |
| `git reflog` | Diary of everywhere HEAD has been (your safety net) |

### 🌿 Branches

| Command | What it does |
|---------|--------------|
| `git branch` | List branches (`*` = here) |
| `git switch -c <name>` | Create a branch and move onto it |
| `git switch <name>` / `git switch -` | Move onto a branch / back to the last one |
| `git branch -d <name>` | Delete a merged branch |

### 🔀 Combine and tidy

| Command | What it does |
|---------|--------------|
| `git merge <branch>` | Bring a branch into the one you are on |
| `git merge --abort` | Cancel a merge |
| `git rebase main` | Replay your branch on top of main (own branches only!) |
| `git cherry-pick <hash>` | Copy one commit here |
| `git stash push -m "msg"` / `git stash pop` | Pocket and restore unfinished work |

### ☁️ GitHub and collaboration

| Command / action | What it does |
|------------------|--------------|
| `git remote add origin <url>` | Link a remote called origin |
| `git push -u origin main` / `git push` | Send commits to GitHub |
| `git fetch` / `git pull` | Look / look and update |
| Fork + `git remote add upstream <url>` | Your own copy of someone's repo |
| **Compare & pull request**, **Merge pull request** | Ask for and accept changes |
| `Closes #12` in a PR | Auto-close an issue on merge |

### 🏅 Level-up extras

| Command / action | What it does |
|------------------|--------------|
| `git tag -a v1.0.0 -m "msg"` / `git push origin v1.0.0` | Mark and publish a release point |
| Issues and Projects | Plan and track work |
| `.github/workflows/*.yml` | GitHub Actions workflows |
| `index.html` + Settings → Pages | A free website |
| Repo named `YOUR-USERNAME` | Profile README |

### ⚠️ The golden rules

1. **Commit often, with clear messages.**
2. **Look before you leap:** `git status` and `git diff` first.
3. **`reset --hard` and `restore <file>` delete work.**
4. **Never rebase or amend commits that are already shared.**
5. **Never commit secrets.**
6. **Lost something? Run `git reflog` before you panic.**

## 📝 Final quiz (12 questions)

1. What is the difference between Git and GitHub?
2. Name the 3 areas of Git.
3. What makes a good commit message?
4. Which command shows what you are about to commit?
5. What is a branch, really?
6. What are the two kinds of merge?
7. What does `git fetch` do that `git pull` does not?
8. What causes a merge conflict, and how do you finish resolving one?
9. What is a fork?
10. In a pull request, what are the base and compare branches?
11. How is a tag different from a branch?
12. You ran `git reset --hard` by mistake. How do you get your commits back?

<details>
<summary>👀 Click to see the answers</summary>

1. Git saves your work on your computer. GitHub is the website that stores and shares it.
2. Working directory (desk), staging area (packing table), repository (cupboard).
3. Short, starts with a verb, no full stop, and covers one logical change.
4. `git diff --staged`
5. A movable label that points at one commit.
6. Fast-forward (the label just slides forward) and a true merge (a merge commit with two parents).
7. Nothing: fetch only downloads. `git pull` is fetch **plus** merge, so it also changes your branch and files.
8. Both sides changed the same lines. Edit the file to remove the markers, then `git add` and `git commit`.
9. Your own copy of someone else's repository, in your GitHub account.
10. **Base** is the branch the changes go into. **Compare** is the branch that has the changes.
11. A branch moves forward with every commit. A tag stays on one commit forever.
12. `git reflog`, find the commit from before the reset, then `git reset --hard <hash>`.

</details>

## 🎯 Capstone quest: ship a project end to end

Prove everything you learned by doing it all in one go:

1. Create a new repository on GitHub and **clone** it.
2. Add a `README.md` and a `.gitignore`, then **commit** and **push**.
3. Open an **issue**: *Add a menu page*.
4. Create a **branch**, add `menu.html`, and **commit** with `(#1)` in the message.
5. **Push** the branch and open a **pull request** that says `Closes #1`.
6. **Merge** it and watch the issue close.
7. `git switch main && git pull`, then tag the milestone: `git tag -a v1.0.0 -m "First release"` and `git push origin v1.0.0`.
8. Publish a **GitHub Release** from the tag.
9. Turn on **GitHub Pages** and visit your live site.
10. Link the site from your **profile README**.

**Success looks like:** a live website, a merged pull request, a closed issue, a release, and a tidy history you can read with `git log --oneline --graph`.

## 🚀 What's next?

| Idea | How to start |
|------|--------------|
| **Practise daily** | Use Git for everything: notes, school work, side projects. Every commit counts. |
| **Contribute to open source** | Search GitHub for issues labelled `good first issue`, and read the project's `CONTRIBUTING.md`. Fork, branch, pull request. |
| **Learn more Git** | `git blame` (who changed this line?), `git bisect` (find the commit that broke things), `git rebase -i` (squash and reword commits), `git worktree`. |
| **Try the GitHub CLI** | `gh` lets you create PRs and issues from the terminal. |
| **Review other people's code** | Reading pull requests is one of the fastest ways to learn. |
| **Teach someone** | Explaining Git to a friend is the best test of what you know. |

**Free places to keep learning:**

- **Pro Git**, the free official book: `git-scm.com/book`
- **GitHub Docs**: `docs.github.com`
- **GitHub Skills**, hands-on courses: `skills.github.com`
- **Learn Git Branching**, an interactive visual game: `learngitbranching.js.org`

## ✅ Skills unlocked in all 30 days

- [x] Create repositories and write clear commits
- [x] Use the 3 areas, read history and compare changes
- [x] Ignore files, undo mistakes and fix the last commit
- [x] Branch, switch, merge, rebase and cherry-pick
- [x] Push, clone, fetch and pull
- [x] Resolve merge conflicts
- [x] Fork, open and merge pull requests
- [x] Stash work, tag releases and rescue with the reflog
- [x] Plan with issues and boards, automate with Actions
- [x] Publish a profile README and a website

## 📌 Your Day 30 commit

| File | Message |
|------|---------|
| `days-1-to-30-summary.md` | `docs(day30): add final summary, cheat sheet and whats-next` |

> 💡 Finishing touch for your series repo: update the progress badge in your main `README.md` to **30/30** and add a "Series complete" line to the typing header.

---

<p align="center"><b>Thank you for following Git Quest.</b><br/><i>Progress: 30 / 30 days complete. You are a Git hero! 🐱🏆</i></p>
