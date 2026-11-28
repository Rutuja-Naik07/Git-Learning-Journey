# 🎮 Git Quest: Days 1 to 24 at a Glance

**Created by Rutuja Naik**

Yesterday you learned to move a whole branch with rebase. Today you learned to take **just one commit** from a branch: **`git cherry-pick`**. This page recaps every day so far and explains Day 24 in detail.

## 🗺️ The journey so far

```mermaid
flowchart LR
  W1["Week 1 🐣<br/>Days 1-7"] --> W2["Week 2 🌿<br/>Days 8-14"] --> W3["Week 3 🚀<br/>Days 15-21"]
  W3 --> W4["Week 4 🏆<br/>Level Up<br/>Days 22-30<br/>(24 ✅)"]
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
| 24 | `git cherry-pick` | Copy just one commit onto your branch. |

## 🍒 Day 24 in detail: `git cherry-pick`

### The idea

A branch is a tree full of commits. Sometimes you want **one cherry**, not the whole tree. Merge and rebase bring **everything** from a branch. `git cherry-pick` copies **a single commit** onto the branch you are standing on.

```mermaid
gitGraph
  commit id: "Add menu"
  branch experiments
  checkout experiments
  commit id: "Add pizza"
  commit id: "Add hours"
  commit id: "Add salad"
  checkout main
  cherry-pick id: "Add hours"
```

> 🔎 **Under the hood:** the picked commit is a **copy** with a **new hash** (just like rebase). The original stays untouched on its branch.

### When to use it

| Situation | Why cherry-pick |
|-----------|-----------------|
| 🐛 A bug fix sits on a feature branch, and `main` needs it **now** | Take only the fix, not the unfinished feature |
| 🙈 You committed on the **wrong branch** | Copy the commit to the right branch |
| 🩹 A hotfix must go into a release | Pick just the fix |
| ✨ One nice change from an experiment | Keep it, leave the rest |

### Three steps

1. **Find the hash:** `git log --oneline <branch>`
2. **Stand on the target branch:** `git switch main`
3. **Pick it:** `git cherry-pick <hash>`

### Hands-on

```bash
git init -b main cherry-lab && cd cherry-lab
echo "Pasta" > menu.txt && git add . && git commit -m "Add menu"

git switch -c experiments
echo "Pizza" > pizza.txt && git add . && git commit -m "Add pizza (experiment)"
echo "Open 9am" > hours.txt && git add . && git commit -m "Add opening hours"
echo "Salad" > salad.txt && git add . && git commit -m "Add salad (experiment)"

git log --oneline
# d41e8b6 (HEAD -> experiments) Add salad (experiment)
# 7c0a93f Add opening hours             <- the one we want
# 5e2b1d8 Add pizza (experiment)
# a09f5c2 Add menu

git switch main
git cherry-pick 7c0a93f
# [main 2f8d6a1] Add opening hours
#  1 file changed, 1 insertion(+)
#  create mode 100644 hours.txt

git log --oneline
# 2f8d6a1 (HEAD -> main) Add opening hours      <- new hash!
# a09f5c2 Add menu
ls                                              # menu.txt  hours.txt  (no pizza, no salad)
```

### Handy flags

| Command | What it does |
|---------|--------------|
| `git cherry-pick A B C` | Pick several commits |
| `git cherry-pick -x <hash>` | Adds *"(cherry picked from commit ...)"* to the message so you can trace it |
| `git cherry-pick -n <hash>` | Applies the change but **does not commit** (stages it so you can tweak first) |
| `git cherry-pick --continue` | Carry on after fixing a conflict |
| `git cherry-pick --abort` | Cancel and go back |

### If it conflicts

Same idea as Day 18: Git stops, you fix the file and remove the markers, then:

```bash
git add <file>
git cherry-pick --continue
```

Or bail out with `git cherry-pick --abort`.

### 🙈 Committed on the wrong branch?

```bash
git switch right-branch
git cherry-pick <hash>          # copy it over
git switch wrong-branch
git reset --hard HEAD~1         # remove it from the wrong branch
```

⚠️ Only do the `reset --hard` if that commit has **not been pushed**. Remember Day 9: `--hard` throws work away.

### 🛟 Good to know

- **It copies, it does not move.** The original commit stays on its branch.
- **Do not overuse it.** If you want everything from a branch, merge it.
- **Duplicates can look odd later** when both branches are merged, but Git usually handles identical changes without fuss.
- **`-x` is a good habit** when sharing picked commits with a team.

## 🧰 Combined cheat sheet (Days 1 to 24)

| Command | What it does | Day |
|---------|--------------|-----|
| `git init -b main` / `git add` / `git commit -m` | Create, pack and save | 2 to 4 |
| `git status` / `git log --oneline --graph` / `git diff` | Look around | 2 to 6 |
| `git restore` / `git reset` / `git commit --amend` | Undo and fix | 9, 10 |
| `git switch -c <name>` / `git merge <branch>` | Branch and merge | 12, 13 |
| `git push` / `git clone` / `git fetch` / `git pull` | Work with GitHub | 15 to 17 |
| Fork, PR | Collaborate | 19, 20 |
| `git stash` / `git rebase main` | Pocket work / straighten history | 22, 23 |
| `git cherry-pick <hash>` | Copy one commit here | 24 |
| `git cherry-pick -x` / `-n` | Note the source / don't commit yet | 24 |
| `git cherry-pick --continue` / `--abort` | After a conflict / cancel | 24 |

## 🧠 Day 24 mini quiz

1. What does `git cherry-pick <hash>` do?
2. Does the copied commit have the same hash as the original?
3. How do you cancel a cherry-pick that hit a conflict?

<details>
<summary>👀 Click to see the answers</summary>

1. It copies that one commit onto the branch you are on.
2. No. It is a new commit with a new hash. The original stays where it was.
3. `git cherry-pick --abort`.

</details>

## ✅ Skills unlocked so far

- [x] Everything from Weeks 1 to 3 (commits, undo, branches, GitHub, PRs)
- [x] Pocket unfinished work with `git stash`
- [x] Rebase your own branch
- [x] Copy a single commit with `git cherry-pick`
- [x] Choose between merge, rebase and cherry-pick

## 🔜 Coming up in Week 4: Level Up 🏆

| Day | Topic |
|-----|-------|
| 25 | Tags and releases |
| 26 | `git reflog`: rescue deleted work |
| 27 | Issues and Projects boards |
| 28 | GitHub Actions: your first workflow |
| 29 | GitHub Pages or a profile README |
| 30 | Finale: full cheat sheet and what's next |

## 📌 Your Day 24 commit

| File | Message |
|------|---------|
| `days-1-to-24-summary.md` | `docs(day24): add days 1-24 summary and cherry-pick notes` |

---

<p align="center"><i>Progress: 24 / 30 days complete. Cherry picked! 🐱</i></p>
