# 🎮 Git Quest: Days 1 to 27 at a Glance

**Created by Rutuja Naik**

So far you have used Git and GitHub to **store and share code**. Today you learned how teams **plan and track the work**: **Issues** and **Projects boards**. This page recaps every day so far and explains Day 27 in detail.

## 🗺️ The journey so far

```mermaid
flowchart LR
  W1["Week 1 🐣<br/>Days 1-7"] --> W2["Week 2 🌿<br/>Days 8-14"] --> W3["Week 3 🚀<br/>Days 15-21"]
  W3 --> W4["Week 4 🏆<br/>Level Up<br/>Days 22-30<br/>(27 ✅)"]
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
| 27 | Issues and Projects | Plan, track and close the loop on your work. |

## 📋 Day 27 in detail: Issues and Projects

### Issues: the to-do list of a repo

An **issue** is a page on GitHub for **one task, bug, idea or question**. Every issue gets a number like `#12`.

| Part | What it is |
|------|------------|
| **Title** | Short and clear: *Add tea to the menu* |
| **Description** | Details, written in Markdown. Add steps, screenshots, checklists. |
| **Labels** | Colored tags such as `bug`, `enhancement`, `documentation`, `good first issue` |
| **Assignees** | Who is working on it |
| **Comments** | The conversation |
| **State** | 🟢 **Open** or 🟣 **Closed** |

**Create one:** open your repo → **Issues** tab → **New issue** → write a title and description → **Submit new issue**.

A **task list** in the description renders as checkboxes:

```markdown
- [x] Decide the price
- [ ] Add tea.txt
- [ ] Update the menu page
```

Mention a teammate with `@username`, and link another issue with `#12`.

### The magic words: closing keywords

Put one of these in a **pull request description** (or a commit message that reaches the default branch), followed by the issue number:

```text
Closes #12     Fixes #12     Resolves #12
```

When the PR is **merged into the default branch**, GitHub **closes the issue automatically**.

### Projects: a board for the whole team

A **GitHub Project** is a planning board that collects issues and pull requests. You can view it as a **Board** (columns), a **Table** or a **Roadmap**. The classic board has three columns:

| 📝 Todo | 🚧 In progress | ✅ Done |
|---------|----------------|---------|
| Ideas waiting | Someone is on it | Finished |

Create one from your profile or repo: **Projects** → **New project** → pick the **Board** layout → add issues. Drag cards between columns as work moves along. Closing an issue can move its card to **Done** automatically.

### The full loop: issue to done

```mermaid
flowchart LR
  A["📝 Issue #12<br/>Add tea"] --> B["🌿 Branch<br/>add-tea-12"]
  B --> C["💾 Commit<br/>mentions #12"]
  C --> D["🙋 Pull request<br/>Closes #12"]
  D --> E["✅ Merge"]
  E --> F["🟣 Issue closes<br/>card moves to Done"]
```

### Hands-on

Practice in a repo **you own** (`push-lab` or `git-quest`). Use your own issue number in place of `#1`.

**1. On GitHub:** **Issues** → **New issue**. Title: `Add tea to the menu`. Add a short description and a label such as `enhancement`. Submit. Note the number (say `#1`).

**2. In your terminal:**

```bash
git switch -c add-tea-1
echo "Tea" > tea.txt && git add .
git commit -m "Add tea menu (#1)"
git push -u origin add-tea-1
```

**3. On GitHub:** click **Compare & pull request**. In the description write `Closes #1`. **Create pull request**, then **Merge**.

**4. Watch the magic:** open the issue. It is closed, and the PR is linked.

**5. Plan on a board:** **Projects** → **New project** → **Board**. Add your issue and drag it **Todo → In progress → Done**.

**6. Tidy up:**

```bash
git switch main && git pull
git branch -d add-tea-1
```

### ✍️ Good issues

| Tip | Why |
|-----|-----|
| **One task per issue** | Easy to finish and to close |
| **Clear title** | People scan lists of issues |
| **Bugs: steps, expected, actual** | So anyone can reproduce it |
| **Use labels** | Filter by type, e.g. search `is:open label:bug` |
| **Assign an owner** | Everybody knows who is on it |

### 🛟 Good to know

- Closing keywords only close the issue when the PR targets the **default branch** (usually `main`).
- Referencing `#12` in a commit message links it to the issue without closing it.
- Issues work on **any** repo you can access, including open-source projects you do not own.

## 🧰 Combined cheat sheet (Days 1 to 27)

| Command / action | What it does | Day |
|------------------|--------------|-----|
| `git init` / `git add` / `git commit -m` | Create, pack and save | 2 to 4 |
| `git switch -c` / `git merge` | Branch and merge | 12, 13 |
| `git push` / `git clone` / `git fetch` / `git pull` | Work with GitHub | 15 to 17 |
| Fork, pull request | Collaborate | 19, 20 |
| `git stash` / `git rebase` / `git cherry-pick` | Level-up tools | 22 to 24 |
| `git tag` / `git reflog` | Milestones / safety net | 25, 26 |
| **Issues → New issue** | Track a task | 27 |
| `Closes #12` in a PR | Auto-close the issue on merge | 27 |
| `- [ ]` / `- [x]` | Task-list checkboxes | 27 |
| **Projects → New project** | A planning board | 27 |

## 🧠 Day 27 mini quiz

1. What is a GitHub issue?
2. Which words in a PR description close an issue when the PR is merged?
3. What is a Projects board used for?

<details>
<summary>👀 Click to see the answers</summary>

1. A page that tracks one task, bug, idea or question in a repository.
2. `Closes #N`, `Fixes #N` or `Resolves #N`.
3. Seeing and managing issues and PRs as they move through stages like Todo, In progress and Done.

</details>

## ✅ Skills unlocked so far

- [x] Everything from Weeks 1 to 3 (commits, undo, branches, GitHub, PRs)
- [x] Stash, rebase, cherry-pick, tags and reflog
- [x] Create and label issues
- [x] Close issues from a pull request
- [x] Plan work on a Projects board

## 🔜 Coming up in Week 4: Level Up 🏆

| Day | Topic |
|-----|-------|
| 28 | GitHub Actions: your first workflow |
| 29 | GitHub Pages or a profile README |
| 30 | Finale: full cheat sheet and what's next |

## 📌 Your Day 27 commit

| File | Message |
|------|---------|
| `days-1-to-27-summary.md` | `docs(day27): add days 1-27 summary and issues-projects notes` |

---

<p align="center"><i>Progress: 27 / 30 days complete. Organised! 🐱</i></p>
