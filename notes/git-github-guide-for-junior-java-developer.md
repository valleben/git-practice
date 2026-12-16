# Git & GitHub Guide for a Junior Java Developer

A practical reference you can keep open while you work. Every command is generic: replace placeholders in `<angle brackets>` with your own values.

**Conventions used in this guide**

| Symbol | Meaning |
|---|---|
| `<repo>`, `<branch>`, `<user>`, `<hash>` | Replace with your own value |
| 🟢 | Safe: read-only, or easy to undo |
| 🟡 | Changes things, but recoverable |
| 🔴 | Dangerous: can lose work or rewrite history |

Commands are written for **Git Bash** (Windows), and work the same in macOS/Linux terminals and in the IntelliJ IDEA terminal.

---

## Table of contents

1. [The mental model](#1-the-mental-model)
2. [First-time setup](#2-first-time-setup)
3. [Part 1: Local repository](#3-part-1-local-repository)
4. [Part 2: Remote repository (GitHub)](#4-part-2-remote-repository-github)
5. [Part 3: Practice flow (daily work and pull requests)](#5-part-3-practice-flow)
6. [Part 4: The editor (Vim): commit messages, squash, rebase](#6-part-4-the-editor-vim)
7. [Java project specifics](#7-java-project-specifics)
8. [Good commit messages and branch names](#8-good-commit-messages-and-branch-names)
9. [Undo cheat sheet: "I made a mistake"](#9-undo-cheat-sheet)
10. [Common errors and fixes](#10-common-errors-and-fixes)
11. [Practice sandbox: exercises](#11-practice-sandbox-exercises)
12. [One-page cheat sheet](#12-one-page-cheat-sheet)
13. [Glossary](#13-glossary)

---

## 1. The mental model

Git has **four places** where your code can live. Almost every command moves changes between them.

```
 Working directory  --git add-->   Staging area   --git commit-->   Local repository   --git push-->   Remote repository
 (files you edit)   <--restore--   (index: what    <--reset-----    (your commits,      <--fetch/pull--  (GitHub)
                                    goes in the                       on your machine)
                                    next commit)
```

| Place | What it holds | Check it with |
|---|---|---|
| **Working directory** | Your files as you edit them | `git status` |
| **Staging area (index)** | Changes you marked for the next commit | `git diff --staged` |
| **Local repository** | The full history of commits on your machine | `git log` |
| **Remote repository** | A shared copy of the history (GitHub) | `git log origin/main` |

Key terms:

- **Commit**: a snapshot of the project plus a message, identified by a hash like `a1b2c3d`.
- **Branch**: a movable label that points to a commit. Creating a branch is instant and cheap.
- **HEAD**: "where you are now", usually the tip of your current branch.
- **`origin`**: the default name for the remote you cloned from.
- **`origin/main`**: your local, read-only memory of where `main` is on the remote (updated by `fetch`/`pull`).

**Git is not GitHub.** Git is the version control tool on your computer. GitHub is a website that hosts Git repositories and adds pull requests, issues, code review, and Actions (CI).

---

## 2. First-time setup

Do this once per computer.

```bash
git --version                                   # 🟢 check Git is installed

git config --global user.name  "Your Name"      # name shown on your commits
git config --global user.email "you@example.com"  # use the email tied to your GitHub account (or its noreply address)

git config --global init.defaultBranch main     # new repos start on "main", not "master"
git config --global core.autocrlf true          # Windows only: handle line endings (macOS/Linux: input)
git config --global pull.rebase false           # choose how "git pull" combines (see section 4.3)
git config --global core.editor "code --wait"   # optional: use VS Code instead of Vim (see section 6.9)

git config --global --list                      # 🟢 view your settings
git config user.email                           # 🟢 which email will THIS repo use right now
```

**Config levels** (the more specific one wins):

| Level | Flag | Stored in | Applies to |
|---|---|---|---|
| System | `--system` | Git install folder | Every user on the machine |
| Global | `--global` | `~/.gitconfig` | Every repo of your user |
| Local | `--local` (default inside a repo) | `<repo>/.git/config` | Only this repo |

See where a value comes from: `git config --show-origin user.email`.

**Authentication to GitHub** (you need one of these to push):

| Method | Remote URL looks like | How it works |
|---|---|---|
| HTTPS | `https://github.com/<user>/<repo>.git` | Git Credential Manager opens a browser login once and remembers it. GitHub no longer accepts account passwords for Git; use the browser login or a **personal access token**. |
| SSH | `git@github.com:<user>/<repo>.git` | You create a key pair (`ssh-keygen -t ed25519 -C "you@example.com"`) and add the **public** key (`.pub`) in GitHub → Settings → SSH and GPG keys. Test with `ssh -T git@github.com`. |

Never share or commit your private key or tokens.

---

## 3. Part 1: Local repository

### 3.1 Create or copy a repository

```bash
git init                         # 🟢 turn the current folder into a Git repo
git init my-project              # create a new folder and init it
git clone <url>                  # 🟢 copy a remote repo (with full history) to your machine
git clone <url> my-folder        # clone into a specific folder name
git clone --depth 1 <url>        # shallow clone: latest snapshot only (faster for big repos)
```

### 3.2 Check the state (use these constantly)

```bash
git status                       # 🟢 what changed, what is staged, which branch
git status -s                    # 🟢 short format (M = modified, A = added, ?? = untracked)
git diff                         # 🟢 unstaged changes (working directory vs staging)
git diff --staged                # 🟢 staged changes (what the next commit will contain)
git diff <branchA>..<branchB>    # 🟢 differences between two branches
git diff <hash1> <hash2>         # 🟢 differences between two commits
```

**Habit:** run `git status` before and after almost everything.

### 3.3 Stage and commit

```bash
git add <file>                   # 🟡 stage one file
git add src/ pom.xml             # stage several paths
git add .                        # stage everything in the current folder (check status first!)
git add -p                       # stage piece by piece (interactive: y = yes, n = no, s = split, q = quit)
git add -u                       # stage modifications and deletions of tracked files only (no new files)

git commit -m "Add player validation"     # 🟡 commit what is staged
git commit                                # open the editor to write a longer message (see Part 4)
git commit -am "Fix typo"                 # stage tracked files + commit (does NOT include new files)
git commit --amend -m "Better message"    # 🟡 replace the last commit's message
git commit --amend --no-edit              # 🟡 add currently staged changes to the last commit, keep message
```

> **Rule of thumb:** one commit = one logical change that compiles and makes sense by itself.

### 3.4 Look at history

```bash
git log                                   # 🟢 full history (press q to quit the pager)
git log --oneline                         # 🟢 one line per commit
git log --oneline --graph --decorate --all   # 🟢 branch graph: the best overview
git log -5                                # last 5 commits
git log --author="<name>"                 # commits by an author
git log --since="2 weeks ago"             # recent commits
git log -- <file>                         # history of one file
git log -p <file>                         # history of one file, with the changes
git log --format="%h %an <%ae> %s"        # custom format: hash, author, email, message
git show <hash>                           # 🟢 details and changes of one commit
git show HEAD                             # the last commit
git blame <file>                          # 🟢 who last changed each line
git shortlog -sn                          # commit count per author
```

Handy alias so you don't retype the graph command:

```bash
git config --global alias.lg "log --oneline --graph --decorate --all"
git lg
```

### 3.5 Undo local changes (not committed yet)

```bash
git restore <file>                # 🔴 discard working-directory changes of a file (cannot be undone!)
git restore .                     # 🔴 discard ALL unstaged changes
git restore --staged <file>       # 🟡 unstage a file (keeps your edits)
git restore --source=<hash> <file>   # bring a file back as it was in a commit
git clean -n                      # 🟢 preview which untracked files would be deleted
git clean -fd                     # 🔴 delete untracked files and folders (cannot be undone)
```

> Always run `git clean -n` (dry run) first.

### 3.6 Undo commits

| Goal | Command | History rewritten? |
|---|---|---|
| Undo the last commit, **keep changes staged** | `git reset --soft HEAD~1` | Yes (local only) |
| Undo the last commit, **keep changes unstaged** | `git reset HEAD~1` (same as `--mixed`) | Yes (local only) |
| Undo the last commit and **throw changes away** | `git reset --hard HEAD~1` 🔴 | Yes (local only) |
| Undo a commit **safely, by adding a new opposite commit** | `git revert <hash>` | No (safe for shared branches) |
| Fix the last commit's message | `git commit --amend -m "..."` | Yes |

```bash
git reset --soft HEAD~3           # go back 3 commits, keep all their changes staged (great for re-committing as one)
git reset --hard <hash>           # 🔴 move the branch AND your files to that commit
git revert <hash>                 # create a new commit that undoes <hash>
git revert -m 1 <merge-hash>      # undo a merge commit (-m 1 = keep the first parent's side)
```

> **Golden rule:** `reset` and `amend` rewrite history, so use them only on commits that are **not pushed** (or on your own branch nobody else uses). For anything shared, use `revert`.

### 3.7 Stash: put work aside temporarily

Use it when you must switch branches but aren't ready to commit.

```bash
git stash                         # 🟡 shelve tracked changes
git stash push -m "wip: login form"   # shelve with a name
git stash -u                      # also include untracked files
git stash list                    # 🟢 list stashes (stash@{0} is the newest)
git stash show -p stash@{0}       # 🟢 see what is inside
git stash pop                     # re-apply the newest stash and remove it
git stash apply stash@{1}         # re-apply a specific stash, keep it in the list
git stash drop stash@{0}          # delete a stash
git stash clear                   # 🔴 delete all stashes
```

### 3.8 Branches

```bash
git branch                        # 🟢 list local branches (* = current)
git branch -a                     # 🟢 list local + remote-tracking branches
git branch -vv                    # 🟢 show each branch's upstream and last commit
git branch <name>                 # create a branch (stay where you are)
git switch <name>                 # 🟡 move to a branch
git switch -c <name>              # create a branch and move to it (most common)
git switch -c <name> <hash|branch>   # create from a specific starting point
git switch -                      # jump back to the previous branch
git branch -m <old> <new>         # rename a branch
git branch -d <name>              # delete a merged branch (safe: refuses if unmerged)
git branch -D <name>              # 🔴 force-delete a branch even if unmerged
```

`git checkout` does the same things (`git checkout <branch>`, `git checkout -b <branch>`), plus file restoring. It's older and does too many jobs, so `switch` and `restore` are the clearer modern commands. You will still see `checkout` everywhere in tutorials.

**Detached HEAD** (you checked out a commit or tag directly, `git checkout <hash>`): you're not on any branch, and new commits can get lost. To keep your work: `git switch -c <new-branch>`. To get out: `git switch main`.

### 3.9 Combine branches: merge vs rebase

```bash
git switch main
git merge <feature>               # 🟡 bring <feature> into main
git merge --no-ff <feature>       # always create a merge commit (keeps the branch visible in history)
git merge --squash <feature>      # 🟡 take all changes as staged, then YOU commit once (one tidy commit)
git merge --abort                 # cancel a merge in progress (e.g., conflicts you don't want to handle now)
```

| | **Merge** | **Rebase** |
|---|---|---|
| What it does | Joins two histories with a merge commit (or fast-forwards) | Replays your commits on top of another branch, making history linear |
| History | Preserved as it happened | Rewritten (new hashes) |
| Safe on shared/pushed branches? | Yes | **No**, only on your own unpushed branches |
| Typical use | Merging a finished feature into `main` | Updating your feature branch with the latest `main` before opening a PR |

```bash
git switch feature/login
git rebase main                   # 🟡 replay your branch on top of the latest main
git rebase --continue             # after fixing a conflict and staging the fix
git rebase --abort                # 🟢 give up, go back to how it was before the rebase
git rebase --skip                 # drop the commit that conflicts
```

**Fast-forward** means `main` simply moves forward because your branch is directly ahead, so no merge commit is needed.

### 3.10 Conflicts

A conflict happens when two branches changed the same lines. Git stops and marks the file:

```
<<<<<<< HEAD
int maxPlayers = 10;           // your current branch's version
=======
int maxPlayers = 12;           // the incoming branch's version
>>>>>>> feature/limits
```

Resolve it:

1. Open the file, decide what the final code should be, and **delete the three marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`).
2. `git add <file>` to mark it resolved.
3. Finish: after a merge run `git commit` (or `git merge --continue`); after a rebase run `git rebase --continue`.
4. Build and run the tests, since a resolved conflict can still break the code.

```bash
git status                        # lists "both modified" files = conflicts
git diff --name-only --diff-filter=U   # just the conflicted files
git checkout --ours <file>        # take your side of a file entirely
git checkout --theirs <file>      # take the incoming side entirely
```

> During a **rebase**, "ours" and "theirs" are swapped (ours = the branch you're rebasing onto). Be careful.

**In IntelliJ IDEA:** Git → Resolve Conflicts → Merge. You get a 3-pane view (yours / result / theirs); use the arrows to accept changes and click **Apply**.

### 3.11 Tags (releases)

```bash
git tag                           # 🟢 list tags
git tag v1.0.0                    # lightweight tag at the current commit
git tag -a v1.0.0 -m "First release"   # annotated tag (recommended; has author, date, message)
git tag -a v0.9.0 <hash> -m "msg"      # tag an older commit
git push origin v1.0.0            # tags are NOT pushed automatically
git push origin --tags            # push all tags
git tag -d v1.0.0                 # delete locally
git push origin --delete v1.0.0   # delete on the remote
```

### 3.12 Cherry-pick (copy one commit)

```bash
git switch release/1.0
git cherry-pick <hash>            # 🟡 copy that commit onto the current branch
git cherry-pick <hash1> <hash2>   # several commits
git cherry-pick --abort           # cancel if it conflicts and you don't want it
```

Typical use: a bug fix made on `main` must also go into a release branch.

### 3.13 Remove, rename, and ignore files

```bash
git rm <file>                     # delete a file and stage the deletion
git rm --cached <file>            # stop tracking a file but KEEP it on disk (use after adding it to .gitignore)
git rm -r --cached .idea/         # stop tracking a whole folder
git mv <old> <new>                # rename/move a file and stage it
```

**.gitignore** lists files Git should never track. It only affects files that are **not yet tracked**; for already-tracked files use `git rm --cached` first. See section 7 for a Java template.

### 3.14 Find things

```bash
git grep "TODO"                   # 🟢 search tracked files
git log -S"methodName"            # commits that added/removed that text
git log --grep="login"            # commits whose message contains "login"
git bisect start                  # binary-search which commit introduced a bug:
git bisect bad                    #   mark the current commit as bad
git bisect good <hash>            #   mark a known good commit; Git checks out midpoints
git bisect reset                  #   finish and return
```

### 3.15 Reflog: the safety net 🟢

`git reflog` records every place `HEAD` has been, including commits you "lost" with `reset --hard`, a bad rebase, or a deleted branch. Entries are kept for about 90 days by default.

```bash
git reflog                        # list recent HEAD positions: HEAD@{0}, HEAD@{1}, ...
git reset --hard HEAD@{1}         # 🔴 go back to where HEAD was one step ago
git switch -c rescued <hash>      # recreate a lost branch from a hash found in the reflog
```

This only works for commits that were once in your **local** repo. Uncommitted changes that you discarded are **not** recoverable.

---

## 4. Part 2: Remote repository (GitHub)

### 4.1 Connect a local repo to a remote

```bash
git remote -v                                  # 🟢 list remotes and their URLs
git remote add origin <url>                    # add a remote named "origin"
git remote set-url origin <new-url>            # change a remote's URL (e.g., HTTPS → SSH)
git remote rename origin upstream              # rename a remote
git remote remove <name>                       # delete a remote entry
git remote show origin                         # 🟢 detailed info (branches, tracking, stale refs)
```

**Publishing a brand-new local project:**

1. On GitHub, create a repository. For an existing local project, create it **empty** (no README, .gitignore, or license), otherwise histories differ and the first push is rejected.
2. Then:
   ```bash
   git branch -M main                 # make sure the local branch is called main
   git remote add origin <url>
   git push -u origin main            # first push; -u remembers the upstream
   ```

### 4.2 Send changes: push

```bash
git push                                   # push the current branch to its upstream
git push -u origin <branch>                # first push of a new branch; links local ↔ remote
git push origin <branch>                   # push a specific branch
git push origin --delete <branch>          # 🟡 delete a branch on the remote
git push --force-with-lease                # 🔴 safer force push, refuses if someone else pushed meanwhile
git push --force                           # 🔴🔴 overwrites the remote no matter what: avoid
```

Use a force push only after rewriting **your own** branch (amend, rebase, squash). Never force-push `main` or a shared branch.

### 4.3 Receive changes: fetch vs pull

```bash
git fetch                          # 🟢 download new commits, but DON'T touch your files or branch
git fetch --prune                  # also remove references to branches deleted on the remote
git log HEAD..origin/main --oneline   # 🟢 see what's new on the remote before merging
git pull                           # fetch + integrate into your current branch
git pull --rebase                  # fetch + rebase your local commits on top (linear history)
git pull --ff-only                 # only fast-forward; refuse if a merge would be needed
```

- **`fetch`** is the safe way to look first.
- **`pull`** = `fetch` + (`merge` or `rebase`). Which one depends on your config: `git config --global pull.rebase true|false`. Teams usually agree on one; follow your team's convention.

### 4.4 Tracking branches

```bash
git branch -vv                                  # 🟢 which remote branch each local branch tracks
git branch -u origin/<branch>                   # set the upstream of the current branch
git switch <branch>                             # if <branch> exists only on origin, Git creates a tracking branch for you
git push -u origin HEAD                         # push the current branch under the same name and set upstream
```

### 4.5 Forks and upstream (contributing to someone else's repo)

You cannot push to a repo you don't own. The standard open-source flow:

1. Click **Fork** on GitHub (creates your own copy).
2. Clone **your fork**, then add the original as `upstream`:
   ```bash
   git clone https://github.com/<you>/<repo>.git
   cd <repo>
   git remote add upstream https://github.com/<original-owner>/<repo>.git
   git remote -v        # origin = your fork, upstream = the original
   ```
3. Create a branch, commit, `git push -u origin <branch>`.
4. Open a **Pull Request** from your fork's branch to the original repo's `main`.
5. Keep your fork up to date:
   ```bash
   git switch main
   git fetch upstream
   git merge upstream/main        # or: git rebase upstream/main
   git push origin main
   ```

### 4.6 Pull Requests (PRs) on GitHub

A PR is a request to merge one branch into another, with discussion and review.

**Good PR checklist**

- Branch is up to date with `main` and builds locally; tests pass.
- Small and focused (one feature or fix).
- Clear title and description: what changed, why, and how to test.
- Link the issue, for example `Closes #42` (it closes the issue on merge).
- Reply to every review comment; push fixes to the same branch (the PR updates automatically).

**Merge options on GitHub**

| Option | Result | Use when |
|---|---|---|
| **Create a merge commit** | All commits kept + one merge commit | You want full history |
| **Squash and merge** | All PR commits become **one** commit on `main` | Many small "wip" commits; keeps `main` clean (very common) |
| **Rebase and merge** | Commits replayed one by one on `main`, no merge commit | You want linear history with all commits |

After merging: delete the branch on GitHub (button on the PR), then locally:

```bash
git switch main
git pull
git branch -d <feature-branch>
git fetch --prune
```

> After a **squash merge**, `git branch -d` may say the branch is "not fully merged" (the commits have different hashes). If the PR is merged, `git branch -D <branch>` is fine.

### 4.7 Other GitHub features worth knowing

- **Issues**: track bugs and tasks; reference with `#number` in commits and PRs.
- **README.md**: the front page of the repo (Markdown).
- **Actions**: automatic builds and tests (CI) defined in `.github/workflows/*.yml`.
- **Branch protection** (Settings → Branches): require PR review and passing checks before merging to `main`.
- **Releases**: packaged versions attached to tags.
- **Stars, Watch, Fork**: bookmarking, notifications, copying.
- **Draft PR**: signals "work in progress, not ready for review".

---

## 5. Part 3: Practice flow

### 5.1 The daily feature workflow (memorize this)

```bash
# 1. Start from an up-to-date main
git switch main
git pull

# 2. Create a branch for your task
git switch -c feature/player-validation

# 3. Work: edit code, then check what you changed
git status
git diff

# 4. Commit small, logical steps
git add src/main/java/.../PlayerService.java
git commit -m "Add validation for player age"

# 5. (Optional) Stay up to date while working
git fetch
git rebase origin/main          # or: git merge origin/main (follow your team's rule)

# 6. Push your branch (first time with -u)
git push -u origin feature/player-validation

# 7. Open a Pull Request on GitHub → review → merge

# 8. Clean up
git switch main
git pull
git branch -d feature/player-validation
git fetch --prune
```

### 5.2 Before you open a PR: tidy your branch

```bash
git fetch origin
git rebase origin/main              # put your work on top of the latest main
git rebase -i origin/main           # (optional) squash "wip"/"fix typo" commits (see Part 4)
mvn test        # or: ./gradlew test   ← make sure everything still passes
git push --force-with-lease         # needed if you rebased a branch that was already pushed
```

### 5.3 Responding to review comments

```bash
# make the requested changes
git add .
git commit -m "Address review: extract validation method"
git push                            # the PR updates automatically
```

If the reviewer wants a clean history, squash at the end with `rebase -i` (or use **Squash and merge**).

### 5.4 Hotfix flow (urgent bug while you're mid-task)

```bash
git stash push -m "wip: half-done feature"   # shelve your current work
git switch main && git pull
git switch -c hotfix/null-pointer-login
# fix, test
git add . && git commit -m "Fix NPE when login name is empty"
git push -u origin hotfix/null-pointer-login
# open PR → merge
git switch feature/player-validation
git stash pop                                 # continue where you left off
```

### 5.5 Committed to the wrong branch

```bash
# Example: you committed on main but meant to use a feature branch (nothing pushed yet)
git switch -c feature/new-work        # new branch starts at your current commit (keeps the commit)
git switch main
git reset --hard origin/main          # 🔴 move main back to the remote state
```

### 5.6 Resolve a conflict during a pull request update

```bash
git fetch origin
git rebase origin/main        # conflict appears
# edit files → remove markers
git add <resolved-files>
git rebase --continue
git push --force-with-lease
```

---

## 6. Part 4: The editor (Vim)

Git opens a text editor when it needs you to write or confirm text: commit messages (`git commit` without `-m`), interactive rebase (`git rebase -i`), merge commit messages, `git tag -a` without `-m`, `git commit --amend`. On Git for Windows this editor is usually **Vim**, which is the one with the strange "`i` to insert, `:wq` to save" behavior.

### 6.1 The one idea you need: Vim has modes

| Mode | How to enter | What it does |
|---|---|---|
| **Normal mode** (default when it opens) | Press `Esc` | Keys are **commands**, not text. Typing letters does not write them. |
| **Insert mode** | Press `i` | Keys type **text**, like a normal editor. The bottom shows `-- INSERT --`. |
| **Command-line mode** | Press `:` (from Normal mode) | Type a command at the bottom, then `Enter`. |

**If you are ever lost: press `Esc` a couple of times, and you're back in Normal mode.**

### 6.2 Survival kit: the 5 things you must know

| I want to... | Keys |
|---|---|
| Start typing | `i` |
| Stop typing (back to Normal mode) | `Esc` |
| **Save and quit** | `Esc`, then `:wq`, then `Enter` |
| **Quit without saving** | `Esc`, then `:q!`, then `Enter` |
| Save only (stay in editor) | `Esc`, then `:w`, then `Enter` |

Shortcuts for save and quit: `:x` (same as `:wq`), or `ZZ` in Normal mode (capital Z twice). Quit without saving: `ZQ`.

### 6.3 More useful Vim commands (Normal mode)

| Keys | Action |
|---|---|
| Arrow keys, or `h` `j` `k` `l` | Move left / down / up / right |
| `0` / `$` | Start / end of line |
| `gg` / `G` | First / last line of the file |
| `dd` | Delete (cut) the current line |
| `yy` then `p` | Copy the current line, then paste it below |
| `dd` then `p` | Move a line down (cut + paste below). Use `P` to paste above |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `cw` | Change the word under the cursor (deletes it and enters Insert mode, great for swapping `pick` → `squash`) |
| `ciw` | Change the whole word the cursor is on |
| `A` | Jump to the end of the line and start inserting |
| `o` | Open a new line below and start inserting |
| `x` | Delete the character under the cursor |
| `/text` then `Enter` | Search; `n` = next match |
| `:set number` | Show line numbers |

### 6.4 Writing a commit message in the editor

`git commit` (without `-m`) opens something like:

```

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# On branch feature/login
# Changes to be committed:
#       modified:   src/main/java/LoginService.java
```

Steps:

1. Press `i` (Insert mode).
2. Type the message: first line = short summary; blank line; then (optionally) a longer description.
3. Press `Esc`.
4. Type `:wq` and press `Enter`. The commit is created.

Rules: lines starting with `#` are ignored. **An empty message cancels the commit.** If you change your mind, quit with `:q!` and Git aborts.

### 6.5 Interactive rebase: squash, reword, reorder, drop commits

This is where you combine many small commits into one before a PR.

**Example:** your branch has three commits:

```
git log --oneline
c3c3c3c fix typo
b2b2b2b wip validation
a1a1a1a Add player validation
```

Run:

```bash
git rebase -i HEAD~3          # edit the last 3 commits
# or relative to main:
git rebase -i origin/main     # edit all commits of your branch
```

Git opens the **todo list**. **Oldest commit is at the top** (the opposite of `git log`):

```
pick a1a1a1a Add player validation
pick b2b2b2b wip validation
pick c3c3c3c fix typo

# Commands:
# p, pick   <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit   <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup  <commit> = like "squash", but discard this commit's log message
# d, drop   <commit> = remove commit
```

To squash everything into the first commit, change the **second and third** lines (keep the first as `pick`):

1. Move the cursor to the word `pick` on line 2 (arrow keys).
2. Press `cw`, type `squash` (or `s`), press `Esc`. Repeat on line 3.
   (Or: press `i`, delete `pick` with Backspace, type `squash`, then `Esc`.)

Result:

```
pick a1a1a1a Add player validation
squash b2b2b2b wip validation
squash c3c3c3c fix typo
```

3. Save and close: `Esc`, `:wq`, `Enter`.
4. Git opens **a second editor window** to write the combined commit message. It lists all three messages. Edit it down to what you want (use `dd` to delete lines you don't need, keep or rewrite the first line), then `Esc`, `:wq`, `Enter`.
5. Check: `git log --oneline` now shows one commit.
6. If this branch was already pushed: `git push --force-with-lease`.

**The commands in the todo list**

| Command | Short | What it does | Asks for a message editor? |
|---|---|---|---|
| `pick` | `p` | Keep the commit as is | No |
| `reword` | `r` | Keep the changes, change the message | Yes |
| `edit` | `e` | Pause here so you can change the commit's contents (then `git commit --amend` and `git rebase --continue`) | Only if you amend |
| `squash` | `s` | Merge into the previous commit, **combine** messages | Yes |
| `fixup` | `f` | Merge into the previous commit, **discard** this message | No |
| `drop` | `d` | Delete the commit completely | No |

**Reorder commits:** just move the lines (`dd` on a line, move the cursor, `p` to paste below).

**Cancel the whole thing:** in the todo list, delete all lines (or `:q!` without saving) and the rebase aborts. If a rebase is already in progress and you're stuck: `git rebase --abort`.

**Shortcut for "fix up a specific earlier commit" without opening the editor to type commands:**

```bash
git commit --fixup <hash-of-the-commit-to-fix>
git rebase -i --autosquash origin/main     # Git arranges the fixup lines for you; just save and close
```

### 6.6 Squash with `reset` (editor-free alternative)

If you just want to turn the last N commits into one:

```bash
git reset --soft HEAD~3        # uncommit the last 3 commits, keep all changes staged
git commit -m "Add player validation"
```

This is simpler than `rebase -i` when you don't need to choose per commit. It only works for the **last N commits**.

### 6.7 Merge commit message editor

`git merge` (without fast-forward) opens the editor with a prefilled message like `Merge branch 'feature/login' into main`. Just save and close: `Esc`, `:wq`, `Enter` (or run `git merge --no-edit <branch>` to skip it).

### 6.8 "Stuck!" situations

| What you see | What to do |
|---|---|
| Keys type nothing / strange behavior | You're in Normal mode. Press `i` to type. |
| `-- INSERT --` at the bottom and you want to save | `Esc`, then `:wq`, `Enter` |
| You typed `:wq` and it appeared as text in the file | You were in Insert mode. Press `Esc` first, then delete the text, then `:wq`. |
| `E37: No write since last change` when using `:q` | Use `:wq` to save, or `:q!` to discard. |
| You pressed `Ctrl+S` and the screen froze | Terminal flow control. Press `Ctrl+Q` to unfreeze. |
| You pressed `Ctrl+Z` and the editor vanished | It's suspended. Type `fg` and press `Enter` to bring it back. |
| Editor closed but Git says "rebase in progress" | `git rebase --continue` (if resolved) or `git rebase --abort` (to cancel). |
| "Aborting commit due to empty commit message" | You saved without any message. Run `git commit` again. |

### 6.9 Change the editor (if you dislike Vim)

```bash
git config --global core.editor "nano"             # simple terminal editor: Ctrl+O save, Enter confirm, Ctrl+X exit
git config --global core.editor "code --wait"      # VS Code (--wait makes Git wait until you close the tab)
git config --global core.editor "notepad"          # Windows Notepad (not great for rebase)
git config --global --unset core.editor            # go back to the default
```

IntelliJ users can skip editors completely: **Git → Commit** has a message box, and **Git tool window → Log → right-click a commit** offers *Squash Commits*, *Edit Commit Message*, *Interactively Rebase from Here* with a visual dialog.

---

## 7. Java project specifics

### 7.1 .gitignore for Java (Maven/Gradle + IntelliJ)

Create `.gitignore` in the project root **before your first commit**:

```gitignore
# Compiled files
*.class

# Build output
target/
build/
out/
.gradle/

# Packages
*.jar
*.war
*.ear
!gradle/wrapper/gradle-wrapper.jar

# IntelliJ IDEA
.idea/
*.iml
*.iws
*.ipr

# Eclipse / VS Code
.classpath
.project
.settings/
.vscode/

# Logs
*.log
logs/

# OS files
.DS_Store
Thumbs.db

# Secrets and local config: NEVER commit these
.env
*.env
application-local.properties
application-local.yml
```

Tips:

- Generate templates at [gitignore.io](https://www.toptal.com/developers/gitignore) (search "Java, Maven, Gradle, IntelliJ").
- Commit `pom.xml` / `build.gradle`, the Gradle/Maven wrapper (`mvnw`, `gradlew`, `.mvn/`, `gradle/wrapper/`), `src/`, and `README.md`. Don't commit build output.
- If you committed something by mistake (for example `.idea/` or `target/`):
  ```bash
  git rm -r --cached .idea target
  git commit -m "Stop tracking IDE and build files"
  ```

### 7.2 Secrets: never commit them

Passwords, API keys, tokens, and database credentials must not be in Git. **Deleting them in a later commit does not remove them from history.** If you leaked a secret, **revoke/rotate it immediately** (assume it is compromised), then clean history if needed. Use environment variables or a local config file listed in `.gitignore`, and commit a safe template such as `application-example.yml`.

### 7.3 IntelliJ IDEA Git integration: where things are

| Task | Where in IDEA |
|---|---|
| See changes and commit | Commit tool window (`Ctrl+K` opens it) |
| Push | `Ctrl+Shift+K` |
| Update (pull) project | `Ctrl+T` |
| Branches (create, switch, merge, rebase) | Bottom-right branch widget, or Git → Branches |
| Log / history graph | Git tool window → Log |
| Compare file with previous version | Right-click file → Git → Show History / Compare with Branch |
| Resolve conflicts | Git → Resolve Conflicts |
| Squash/reword/drop commits | Git → Log → right-click commit |
| Shelve (like stash) | Git → Shelve Changes / Stash Changes |
| Terminal | `Alt+F12` |

Settings: **Settings → Version Control → Git**: verify the Git path; set *SSH executable* to **Native** if you use SSH config aliases.

### 7.4 Line endings on Windows

`core.autocrlf true` (Windows) converts line endings so that files in the repo use LF while your working files use CRLF. If you see "LF will be replaced by CRLF" warnings, they're harmless. Teams often add a `.gitattributes` file with `* text=auto` for consistency.

### 7.5 Don't commit generated or big binaries

Avoid committing JARs, large images, and database dumps. If you need to share big files, use releases, artifact repositories, or Git LFS.

---

## 8. Good commit messages and branch names

### 8.1 Commit messages

Format:

```
<short summary, up to ~50 chars, imperative mood>

<optional body: what and why (not how), wrapped at ~72 chars>

<optional footer: Closes #42>
```

| ✅ Good | ❌ Bad |
|---|---|
| `Add email validation to registration` | `fixed stuff` |
| `Fix NPE when player list is empty` | `changes` |
| `Refactor OrderService to use streams` | `asdf` |
| `Update Spring Boot to 3.3.0` | `final version real final` |

**Imperative mood** = "Add", "Fix", "Remove" (it completes the sentence: "If applied, this commit will _Add email validation_").

**Conventional Commits** (a popular convention):

```
feat: add player search endpoint
fix: handle null name in PlayerMapper
docs: update README with Docker instructions
refactor: extract validation into separate class
test: add unit tests for ScoreCalculator
chore: bump Maven plugin versions
```

### 8.2 Branch names

```
feature/player-search
bugfix/login-npe
hotfix/payment-timeout
docs/update-readme
refactor/order-service
feature/JIRA-123-add-filter     # include a ticket number if your team uses one
```

Use lowercase, hyphens, short but meaningful; no spaces.

---

## 9. Undo cheat sheet

| Situation | Fix |
|---|---|
| Edited a file, want the old version back (not committed) | `git restore <file>` 🔴 |
| Staged the wrong file | `git restore --staged <file>` |
| Typo in the last commit message (not pushed) | `git commit --amend -m "New message"` |
| Forgot a file in the last commit (not pushed) | `git add <file>` then `git commit --amend --no-edit` |
| Last commit was a mistake, keep the code | `git reset --soft HEAD~1` |
| Last commit was a mistake, discard the code | `git reset --hard HEAD~1` 🔴 |
| A pushed commit was a mistake | `git revert <hash>` then `git push` |
| Wrong branch for my commit | See section 5.5 |
| Deleted a branch by accident | `git reflog` → `git switch -c <name> <hash>` |
| Did `reset --hard` and lost commits | `git reflog` → `git reset --hard <hash>` |
| Merge went badly (still in progress) | `git merge --abort` |
| Rebase went badly (still in progress) | `git rebase --abort` |
| Rebase finished but it's wrong | `git reflog` → `git reset --hard ORIG_HEAD` or the pre-rebase `HEAD@{n}` |
| Committed a secret | Rotate the secret first; then remove from history (needs history rewrite tools, ask a senior) |
| Want to discard all local changes and match remote | `git fetch` then `git reset --hard origin/<branch>` 🔴 |
| Accidentally committed a large/unwanted file (not pushed) | `git rm --cached <file>` → `git commit --amend` |

---

## 10. Common errors and fixes

| Error message | Meaning | Fix |
|---|---|---|
| `fatal: not a git repository` | You're not inside a repo folder | `cd` into the project, or `git init` / `git clone` |
| `error: src refspec main does not match any` | Your local branch isn't called `main`, or there are no commits | `git branch -M main` and make at least one commit |
| `! [rejected] main -> main (fetch first)` / `non-fast-forward` | Remote has commits you don't have | `git pull --rebase` (or `git pull`), then push again |
| `fatal: refusing to merge unrelated histories` | Two repos with no common ancestor (e.g., repo created with a README on GitHub + separate local history) | `git pull origin main --allow-unrelated-histories` (only if you really intend to combine them) |
| `Permission denied (publickey)` | SSH key not accepted | Check `ssh -T git@github.com`, make sure the public key is on your GitHub account and the correct key is offered |
| `remote: Support for password authentication was removed` | GitHub doesn't accept account passwords | Use browser login via Git Credential Manager, or a personal access token, or SSH |
| `fatal: Authentication failed` / `403` | Wrong or expired credentials/token, or no write access to that repo | Re-authenticate, check the repo permissions, or fork it instead |
| `Your local changes would be overwritten by checkout/merge` | Uncommitted edits conflict with the incoming change | Commit or `git stash` first |
| `You are in 'detached HEAD' state` | You checked out a commit/tag | `git switch -c <name>` to keep work, or `git switch main` to leave |
| `error: failed to push some refs` | Many causes, read the line above it for the real reason | Often the remote is ahead: pull first |
| `warning: LF will be replaced by CRLF` | Line-ending conversion notice | Harmless; see section 7.4 |
| `fatal: pathspec '<x>' did not match any files` | Typo, or the file doesn't exist/untracked | Check the name with `git status` / `ls` |
| `error: The branch '<x>' is not fully merged` | Branch has commits not in the current branch | If you're sure, `git branch -D <x>` |
| `GH007: Your push would publish a private email address` | GitHub email privacy is on | Use your `...@users.noreply.github.com` address for commits |
| `fatal: unable to access ... Could not resolve host` | No internet/DNS/proxy problem | Check the network or proxy settings |
| `Another git process seems to be running` (`index.lock`) | A crashed Git left a lock file | Make sure no Git process is running, then delete `.git/index.lock` |
| Vim appeared and you don't know what to do | See [Part 4](#6-part-4-the-editor-vim) | `Esc`, `:q!` to cancel, or `i` → type → `Esc` → `:wq` to save |

---

## 11. Practice sandbox: exercises

Create a throwaway repo and break it safely. Nothing here touches GitHub until exercise 9.

```bash
mkdir git-sandbox && cd git-sandbox
git init
git config user.name "Practice User"        # local identity for the sandbox only
git config user.email "practice@example.com"
```

### Exercise 1: first commits

```bash
echo "# Sandbox" > README.md
git status                       # untracked
git add README.md
git commit -m "Add README"
echo "Line 2" >> README.md
git diff                         # see the change
git commit -am "Update README"
git log --oneline
```

### Exercise 2: branches and merge

```bash
git switch -c feature/hello
echo "public class Hello {}" > Hello.java
git add . && git commit -m "Add Hello class"
git switch main
git merge feature/hello          # fast-forward
git branch -d feature/hello
git log --oneline --graph --decorate
```

### Exercise 3: create and resolve a conflict

```bash
echo "color=red" > config.txt
git add . && git commit -m "Add config"

git switch -c branch-a
echo "color=blue" > config.txt
git commit -am "Set blue"

git switch main
echo "color=green" > config.txt
git commit -am "Set green"

git merge branch-a               # CONFLICT!
git status                       # "both modified: config.txt"
# open config.txt, choose the final content, remove the <<<<<<< ======= >>>>>>> lines
git add config.txt
git commit                       # opens the editor: Esc, :wq (see Part 4)
```

### Exercise 4: undo things

```bash
echo "mistake" >> README.md
git restore README.md                    # discard it
echo "oops" > oops.txt
git add oops.txt
git restore --staged oops.txt            # unstage it
git commit --allow-empty -m "Bad commit"
git reset --soft HEAD~1                  # undo the commit, keep changes
git reset --hard HEAD                    # 🔴 drop staged/working changes
git reflog                               # see your whole journey
```

### Exercise 5: stash

```bash
echo "half done" >> README.md
git stash push -m "half-done work"
git status                               # clean
git stash list
git stash pop
```

### Exercise 6: squash with the editor

```bash
git switch -c feature/squash-me
for i in 1 2 3; do echo "step $i" >> notes.txt; git add notes.txt; git commit -m "wip $i"; done
git log --oneline                        # 3 wip commits
git rebase -i HEAD~3
# In Vim: keep line 1 as "pick", change lines 2 and 3 to "squash" (cw → squash → Esc)
# :wq → edit the combined message → :wq
git log --oneline                        # now 1 commit
```

Variant: repeat with `fixup` instead of `squash` (no second editor), or use `git reset --soft HEAD~3` + `git commit`.

### Exercise 7: reword, reorder, drop

```bash
git rebase -i HEAD~3
# change "pick" to "reword" on one line, "drop" on another, swap two lines with dd + p
```

### Exercise 8: rescue a "lost" commit with reflog

```bash
git switch main
git switch -c temp
echo "important" > important.txt && git add . && git commit -m "Important work"
git switch main
git branch -D temp                       # 🔴 oops, deleted the branch
git reflog                               # find the hash of "Important work"
git switch -c rescued <hash>             # it's back
```

### Exercise 9: connect to GitHub (real remote)

1. On GitHub, create a new **empty** repository named `git-sandbox` (no README).
2. Back in the terminal:
   ```bash
   git branch -M main
   git remote add origin https://github.com/<your-username>/git-sandbox.git
   git push -u origin main
   ```
3. Create a branch, push it, and open a PR in the browser:
   ```bash
   git switch -c feature/pr-practice
   echo "PR practice" >> README.md
   git commit -am "Add PR practice line"
   git push -u origin feature/pr-practice
   ```
4. On GitHub: click **Compare & pull request**, review the diff, try each of the three merge options on different practice PRs, then sync locally:
   ```bash
   git switch main
   git pull
   git branch -d feature/pr-practice     # after a squash merge you may need -D
   git fetch --prune
   ```

### Exercise 10: simulate a teammate (conflict with the remote)

1. On GitHub, edit `README.md` in the browser and commit directly to `main` ("Edit file").
2. Locally, without pulling, edit the same line and commit it.
3. Try `git push` (rejected), then `git pull` (conflict), resolve, `git add`, `git commit` (or `git rebase --continue`), `git push`.

When you're finished, delete the sandbox: `cd .. && rm -rf git-sandbox`, and delete the GitHub repo in Settings → Danger Zone.

---

## 12. One-page cheat sheet

**Setup:** `git config --global user.name "…"` · `git config --global user.email "…"` · `git config --list`

**Start:** `git init` · `git clone <url>`

**Inspect:** `git status` · `git diff` · `git diff --staged` · `git log --oneline --graph --decorate --all` · `git show <hash>`

**Save:** `git add <file>` · `git add -p` · `git commit -m "msg"` · `git commit --amend`

**Branch:** `git branch` · `git switch <b>` · `git switch -c <b>` · `git branch -d <b>`

**Combine:** `git merge <b>` · `git rebase <b>` · `git cherry-pick <hash>` · `git merge --abort` · `git rebase --abort`

**Undo:** `git restore <f>` · `git restore --staged <f>` · `git reset --soft HEAD~1` · `git revert <hash>` · `git reflog`

**Stash:** `git stash` · `git stash list` · `git stash pop`

**Remote:** `git remote -v` · `git fetch` · `git pull` · `git push` · `git push -u origin <b>` · `git push origin --delete <b>`

**Tags:** `git tag -a v1.0.0 -m "…"` · `git push origin --tags`

**Vim:** `i` = insert · `Esc` = stop typing · `:wq` + Enter = save & quit · `:q!` + Enter = quit without saving

**Rebase todo words:** `pick` keep · `reword` change message · `squash` merge + combine messages · `fixup` merge, drop message · `drop` delete

**Daily flow:** `git switch main` → `git pull` → `git switch -c feature/x` → edit → `git add` → `git commit` → `git push -u origin feature/x` → PR → merge → `git switch main` → `git pull` → `git branch -d feature/x`

### Safety rules

1. `git status` before and after anything unusual.
2. Commit often, in small logical steps; push at least daily so your work is backed up.
3. Never rewrite (`amend`, `rebase`, `reset`) commits that others may have pulled; use `revert` instead.
4. Never force-push `main`. Use `--force-with-lease`, not `--force`, on your own branches.
5. Never commit secrets, `target/`, `build/`, or `.idea/`.
6. Pull/rebase before you push; run the tests before you open a PR.
7. If something goes wrong: stop, don't panic, run `git status`, `git log --oneline --graph --all`, and `git reflog`. Almost everything committed is recoverable.

---

## 13. Glossary

| Term | Meaning |
|---|---|
| **Repository (repo)** | A project folder tracked by Git, including its full history (in the hidden `.git` folder) |
| **Commit** | A saved snapshot with an author, date, message, and hash |
| **Hash / SHA** | The unique ID of a commit (40 characters; the first 7 are usually enough) |
| **Branch** | A movable pointer to a commit |
| **HEAD** | Your current position (usually the current branch's latest commit) |
| **`HEAD~1`** | The commit before HEAD (`HEAD~3` = three commits back) |
| **Working directory** | The files on disk that you edit |
| **Staging area / index** | The preparation zone for the next commit |
| **Remote** | A version of the repo hosted elsewhere (e.g., GitHub) |
| **origin** | The default name of the main remote |
| **upstream** | (1) the remote branch a local branch tracks; (2) by convention, the original repo you forked from |
| **Clone** | Copy a repo from a remote to your machine |
| **Fork** | Your own copy of someone else's GitHub repo |
| **Pull Request (PR)** | A request to merge a branch, with review and discussion |
| **Merge** | Combine histories |
| **Fast-forward** | A merge that just moves the branch pointer, creating no new commit |
| **Rebase** | Replay commits on top of another base, creating new commits |
| **Squash** | Combine several commits into one |
| **Cherry-pick** | Copy a specific commit to another branch |
| **Stash** | A temporary shelf for uncommitted changes |
| **Tag** | A permanent label on a commit (e.g., `v1.0.0`) |
| **Conflict** | Two changes touch the same lines; you must choose the final result |
| **Detached HEAD** | HEAD points at a commit instead of a branch |
| **Reflog** | A local log of where HEAD has been, used to recover lost commits |
| **`.gitignore`** | A file listing paths Git should ignore |
| **Tracked / untracked** | Whether Git already knows about a file |
| **CI** | Continuous Integration: automatic build and tests (GitHub Actions) |
| **Vim** | The terminal text editor Git often opens; modes: Normal, Insert, Command |

---

*Tip: keep this file in a folder like `~/notes/` and update it with commands you learn. The best way to learn Git is to break things in the sandbox (section 11) and fix them.*
