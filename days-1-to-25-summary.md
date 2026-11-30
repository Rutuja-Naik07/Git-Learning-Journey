# 🎮 Git Quest: Days 1 to 25 at a Glance

**Created by Rutuja Naik**

Yesterday you copied a single commit with cherry-pick. Today you learned how to put a **permanent label** on an important commit with a **tag**, and how GitHub turns a tag into an official **release**. This page recaps every day so far and explains Day 25 in detail.

## 🗺️ The journey so far

```mermaid
flowchart LR
  W1["Week 1 🐣<br/>Days 1-7"] --> W2["Week 2 🌿<br/>Days 8-14"] --> W3["Week 3 🚀<br/>Days 15-21"]
  W3 --> W4["Week 4 🏆<br/>Level Up<br/>Days 22-30<br/>(25 ✅)"]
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
| 25 | Tags and releases | A permanent gold sticker on an important commit. |

## 🏷️ Day 25 in detail: tags and releases

### The idea

A **branch** is a sticky note that **moves** forward every time you commit. A **tag** is a **gold sticker** stuck on one commit **forever**. It never moves. That makes it perfect for marking milestones like **version 1.0**.

```mermaid
gitGraph
  commit id: "Add menu"
  commit id: "Add dessert" tag: "v1.0.0"
  commit id: "Add coffee"
  commit id: "Add tea" tag: "v1.1.0"
```

| | 📌 Branch | 🏷️ Tag |
|---|-----------|--------|
| **Moves when you commit?** | Yes | **No**, it stays put |
| **Used for** | Ongoing work | Milestones and releases |
| **Example** | `main`, `add-soup` | `v1.0.0` |

### Two kinds of tag

| Kind | Command | What it stores |
|------|---------|----------------|
| **Lightweight** | `git tag v1.0.0` | Just a name pointing at a commit |
| **Annotated** ⭐ | `git tag -a v1.0.0 -m "First release"` | Name + tagger + date + message |

Use **annotated** tags for real releases. They carry who, when and why.

### Version numbers: MAJOR.MINOR.PATCH

Most projects use **semantic versioning**:

| Part | Example | Bump it when... |
|------|---------|-----------------|
| **MAJOR** | `v**2**.0.0` | You make a breaking change |
| **MINOR** | `v1.**3**.0` | You add features that do not break anything |
| **PATCH** | `v1.3.**1**` | You fix bugs |

### Hands-on

```bash
git init -b main tag-lab && cd tag-lab
echo "Menu v1" > menu.txt && git add . && git commit -m "Add menu"
echo "Dessert" >> menu.txt && git add . && git commit -m "Add dessert"

git tag -a v1.0.0 -m "First release"
git tag
# v1.0.0

git show v1.0.0
# tag v1.0.0
# Tagger: Your Name <you@example.com>
# Date:   Mon Nov 30 10:15:02 2026 +0530
#
# First release
#
# commit 9c2d5f0... (HEAD -> main, tag: v1.0.0)

git log --oneline
# 9c2d5f0 (HEAD -> main, tag: v1.0.0) Add dessert
# a09f5c2 Add menu

echo "Coffee" >> menu.txt && git add . && git commit -m "Add coffee"
git tag -a v1.1.0 -m "Adds coffee"

# Tag an OLDER commit (use a hash from git log)
git tag -a v0.9.0 a09f5c2 -m "Beta"
```

### Publish tags to GitHub

⚠️ **`git push` does not send tags.** Push them yourself:

```bash
git push origin v1.0.0         # one tag
git push origin --tags         # all tags
# * [new tag]   v1.0.0 -> v1.0.0
```

### Delete a tag

```bash
git tag -d v0.9.0                    # delete locally
git push origin --delete v0.9.0      # delete on GitHub
```

### Look at the code as it was

```bash
git switch --detach v1.0.0     # HEAD is now at 9c2d5f0 Add dessert
git switch main                # come back
```

You are in a "detached HEAD" state: fine for looking around. To make changes from an old tag, start a branch: `git switch -c fix-v1 v1.0.0`.

### 🚀 From tag to GitHub Release

A **Release** is a polished page on GitHub built on a tag, with notes and downloadable files.

1. On your repo, click **Releases** → **Draft a new release**.
2. **Choose a tag** (or type a new one such as `v1.0.0`).
3. Add a **title** and **release notes** (the **Generate release notes** button writes a draft for you).
4. Click **Publish release**.

GitHub automatically attaches the **source code** as `.zip` and `.tar.gz` downloads.

### 🛟 Good to know

- **Never move a published tag.** People rely on `v1.0.0` meaning one exact thing. Make a new tag instead.
- **Fetch tags** from a remote with `git fetch --tags`.
- **Annotated for releases, lightweight for quick personal bookmarks.**
- **Do not commit while detached.** Create a branch first.

## 🧰 Combined cheat sheet (Days 1 to 25)

| Command | What it does | Day |
|---------|--------------|-----|
| `git init -b main` / `git add` / `git commit -m` | Create, pack and save | 2 to 4 |
| `git status` / `git log --oneline --graph` / `git diff` | Look around | 2 to 6 |
| `git restore` / `git reset` / `git commit --amend` | Undo and fix | 9, 10 |
| `git switch -c <name>` / `git merge <branch>` | Branch and merge | 12, 13 |
| `git push` / `git clone` / `git fetch` / `git pull` | Work with GitHub | 15 to 17 |
| Fork, PR | Collaborate | 19, 20 |
| `git stash` / `git rebase` / `git cherry-pick` | Level-up tools | 22 to 24 |
| `git tag -a v1.0.0 -m "msg"` | Gold sticker on HEAD | 25 |
| `git tag` / `git show <tag>` | List / inspect tags | 25 |
| `git push origin <tag>` / `--tags` | Publish tags | 25 |
| `git tag -d <tag>` | Delete a tag | 25 |

## 🧠 Day 25 mini quiz

1. How is a tag different from a branch?
2. Does a plain `git push` send your tags to GitHub?
3. What does version `v2.1.4` mean?

<details>
<summary>👀 Click to see the answers</summary>

1. A branch moves forward with every commit. A tag stays on one commit forever.
2. No. Push tags explicitly with `git push origin <tag>` or `--tags`.
3. MAJOR 2, MINOR 1, PATCH 4: the second major version, with 1 set of added features and 4 bug-fix updates on top.

</details>

## ✅ Skills unlocked so far

- [x] Everything from Weeks 1 to 3 (commits, undo, branches, GitHub, PRs)
- [x] Stash, rebase and cherry-pick
- [x] Create annotated tags and read them with `git show`
- [x] Push and delete tags
- [x] Understand semantic versions and GitHub Releases

## 🔜 Coming up in Week 4: Level Up 🏆

| Day | Topic |
|-----|-------|
| 26 | `git reflog`: rescue deleted work |
| 27 | Issues and Projects boards |
| 28 | GitHub Actions: your first workflow |
| 29 | GitHub Pages or a profile README |
| 30 | Finale: full cheat sheet and what's next |

## 📌 Your Day 25 commit

| File | Message |
|------|---------|
| `days-1-to-25-summary.md` | `docs(day25): add days 1-25 summary and tag notes` |

---

<p align="center"><i>Progress: 25 / 30 days complete. Version 1.0! 🐱</i></p>
