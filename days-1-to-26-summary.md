# 🎮 Git Quest: Days 1 to 26 at a Glance

**Created by Rutuja Naik**

Yesterday you put gold stickers on your best commits. Today you learned the ultimate safety net: **`git reflog`**, the command that rescues work you thought was gone. This page recaps every day so far and explains Day 26 in detail.

## 🗺️ The journey so far

```mermaid
flowchart LR
  W1["Week 1 🐣<br/>Days 1-7"] --> W2["Week 2 🌿<br/>Days 8-14"] --> W3["Week 3 🚀<br/>Days 15-21"]
  W3 --> W4["Week 4 🏆<br/>Level Up<br/>Days 22-30<br/>(26 ✅)"]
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

## 🛟 Day 26 in detail: `git reflog`

### The idea

On Day 9 you met `git reset --hard`, which can make commits seem to vanish. Good news: they are usually **not gone**. Git keeps a private diary called the **reflog** (reference log) that records **every place `HEAD` has been**: each commit, switch, reset, merge, rebase and amend.

> **`git log`** shows the history of your *branch*. **`git reflog`** shows the history of *you*: everything you did, including the things that "disappeared".

```mermaid
flowchart LR
  A["😱 git reset --hard<br/>commits vanish from git log"] --> B["🔎 git reflog<br/>they're still in the diary"]
  B --> C["🛟 git reset --hard &lt;hash&gt;<br/>back they come"]
```

### Reading the reflog

```text
a09f5c2 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~2
5c0f8a2 HEAD@{1}: commit: Add coffee
3e7a1c9 HEAD@{2}: commit: Add dessert
a09f5c2 HEAD@{3}: commit (initial): Add menu
```

| Part | Meaning |
|------|---------|
| `5c0f8a2` | The commit `HEAD` pointed at |
| `HEAD@{1}` | "One move ago" (`HEAD@{0}` is right now) |
| `commit: Add coffee` | What happened (commit, reset, checkout, merge, rebase...) |

The line **just before the mistake** is your way back.

### Hands-on: undo a `reset --hard`

```bash
git init -b main reflog-lab && cd reflog-lab
echo "Pasta" > menu.txt && git add . && git commit -m "Add menu"
echo "Dessert" >> menu.txt && git add . && git commit -m "Add dessert"
echo "Coffee" >> menu.txt && git add . && git commit -m "Add coffee"

git log --oneline
# 5c0f8a2 Add coffee
# 3e7a1c9 Add dessert
# a09f5c2 Add menu

git reset --hard HEAD~2              # 😱 oops!
# HEAD is now at a09f5c2 Add menu
git log --oneline                    # only "Add menu" is left
cat menu.txt                         # Pasta

git reflog                           # 🔎 don't panic: read the diary
# a09f5c2 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~2
# 5c0f8a2 HEAD@{1}: commit: Add coffee      <- the way back

git reset --hard 5c0f8a2             # 🛟 jump back to that moment
# HEAD is now at 5c0f8a2 Add coffee
cat menu.txt                         # Pasta, Dessert, Coffee
```

### More rescue recipes

| Disaster | Rescue |
|----------|--------|
| `git reset --hard` ate commits | `git reflog`, then `git reset --hard <hash>` |
| Deleted a branch with `git branch -D` | `git switch -c <name> <hash>` (Git even prints the hash when you delete) |
| A rebase went wrong (Day 23) | `git reflog`, find the entry **before** `rebase (start)`, then `git reset --hard HEAD@{n}` |
| A bad amend (Day 10) | `git reflog`, then reset to the entry before the amend |

**Deleted-branch example:**

```bash
git switch -c idea
echo "Pizza" > pizza.txt && git add . && git commit -m "Add pizza"
git switch main
git branch -D idea
# Deleted branch idea (was 7d1f3b8).
git switch -c idea 7d1f3b8           # the branch is back!
```

### 🛡️ A gentler rescue

Not sure? Rescue onto a **new branch** instead of resetting:

```bash
git switch -c rescue 5c0f8a2
```

Look around safely, then decide what to do.

### ⚠️ Limits (read these!)

- **Only committed work.** If you never committed it, the reflog cannot save it (Day 9's warning still stands).
- **It is local.** The reflog lives on your computer and is never pushed.
- **It expires.** Old entries are cleaned up after weeks (typically at least 30 days).
- **Commit often.** Every commit is a chance for the reflog to save you.

## 🧰 Combined cheat sheet (Days 1 to 26)

| Command | What it does | Day |
|---------|--------------|-----|
| `git init -b main` / `git add` / `git commit -m` | Create, pack and save | 2 to 4 |
| `git status` / `git log --oneline --graph` / `git diff` | Look around | 2 to 6 |
| `git restore` / `git reset` / `git commit --amend` | Undo and fix | 9, 10 |
| `git switch -c <name>` / `git merge <branch>` | Branch and merge | 12, 13 |
| `git push` / `git clone` / `git fetch` / `git pull` | Work with GitHub | 15 to 17 |
| `git stash` / `git rebase` / `git cherry-pick` | Level-up tools | 22 to 24 |
| `git tag -a v1.0.0 -m "msg"` | Gold sticker | 25 |
| `git reflog` | See everywhere HEAD has been | 26 |
| `git reset --hard <hash>` | Jump back to a moment | 9, 26 |
| `git switch -c <name> <hash>` | Rebuild a branch from a commit | 26 |

## 🧠 Day 26 mini quiz

1. What does `git reflog` record?
2. You ran `git reset --hard HEAD~2` by mistake. How do you get the commits back?
3. Can the reflog recover changes you never committed?

<details>
<summary>👀 Click to see the answers</summary>

1. Every place `HEAD` has been: commits, switches, resets, merges, rebases and more.
2. Run `git reflog`, find the commit from before the reset, and `git reset --hard <hash>`.
3. No. Only committed work is in the reflog.

</details>

## ✅ Skills unlocked so far

- [x] Everything from Weeks 1 to 3 (commits, undo, branches, GitHub, PRs)
- [x] Stash, rebase, cherry-pick and tags
- [x] Read the reflog
- [x] Undo a `reset --hard`
- [x] Recover a deleted branch

## 🔜 Coming up in Week 4: Level Up 🏆

| Day | Topic |
|-----|-------|
| 27 | Issues and Projects boards |
| 28 | GitHub Actions: your first workflow |
| 29 | GitHub Pages or a profile README |
| 30 | Finale: full cheat sheet and what's next |

## 📌 Your Day 26 commit

| File | Message |
|------|---------|
| `days-1-to-26-summary.md` | `docs(day26): add days 1-26 summary and reflog notes` |

---

<p align="center"><i>Progress: 26 / 30 days complete. Safety net deployed! 🐱</i></p>
