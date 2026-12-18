# Practice Task: Pull Requests (two GitHub accounts)

### see both terminals flow:
 - [git-pr-practice-valleben-owner-visuality](git-pr-practice-valleben-owner-visuality.md)
 - [git-pr-practice-vbforge-contributor-visuality](git-pr-practice-vbforge-contributor-visuality.md)
 - [git-pr-sync-fork-note](git-pr-sync-fork-note.md)

## 1. Goal

I want to simulate the real open-source **fork and pull request** workflow on my own, using two GitHub accounts:

| Account | Role | Protocol | Local folder |
|---------|------|----------|--------------|
| `valleben` | **Maintainer.** Owns the repo, reviews and merges PRs | SSH | `~/Desktop/valleben/pr-practice-owner` |
| `vbforge` | **Contributor.** Forks the repo, opens PRs from the fork | HTTPS | `C:\Users\admin\Desktop\GITHUB\individual-apps\pr-practice-contributor` |

The task has three parts:

- **Part 1:** a basic PR, merged with a **merge commit**.
- **Part 2:** a **review cycle** (changes requested, fix pushed, approved), merged with **squash**.
- **Part 3:** a **stale PR with a conflict**. It is resolved with **rebase and `--force-with-lease`**, then merged with **rebase and merge**.

At the end I compare how the three merge strategies look in the history, and check that both accounts' local copies match GitHub.

> **Why two accounts?** GitHub does not let you approve or merge-review your own PR as a contributor. With two accounts I can practice **both sides** of the process.

**Vocabulary**

- **origin:** my own copy of the repo (for the contributor, the fork).
- **upstream:** the original repo owned by the maintainer.
- **base:** the branch the PR wants to merge **into** (`valleben/pr-practice:main`).
- **head:** the branch with the changes (`vbforge/pr-practice:<branch>`).

---

## 2. Setup

> **Tip:** use two browser sessions (for example a normal window logged in as `valleben` and an incognito window logged in as `vbforge`), so switching accounts is painless.

### 2.1 Create the repo (as `valleben`, in the browser)

Create a new repository **`pr-practice`**:

- Visibility: **Public** (forking is simplest this way).
- Tick **Add a README file** (a fork needs a non-empty repo).

Then check **Settings → General → Pull Requests** and make sure all three are enabled: *Allow merge commits*, *Allow squash merging*, *Allow rebase merging*.

### 2.2 Clone as the maintainer (SSH)

```bash
cd ~/Desktop/valleben
git clone git@github.com:valleben/pr-practice.git pr-practice-owner
cd pr-practice-owner
```

Add the base file used in Part 3 and push it directly to `main`:

```bash
printf "line 1\nline 2\nline 3\n" > app.txt
git add . && git commit -m "add app.txt"
git push
```

### 2.3 Fork (as `vbforge`, in the browser)

Open `https://github.com/valleben/pr-practice` while logged in as **`vbforge`** and click **Fork → Create fork**. The fork appears at `https://github.com/vbforge/pr-practice`.

### 2.4 Clone the fork as the contributor (HTTPS)

This clone lives **outside** the `valleben` folder, so it uses my normal global Git config instead of the special `valleben` config.

```bash
cd /c/Users/admin/Desktop/GITHUB/individual-apps
git clone https://github.com/vbforge/pr-practice.git pr-practice-contributor
cd pr-practice-contributor
```

Add the original repo as `upstream` (HTTPS, because `vbforge` uses HTTPS only):

```bash
git remote add upstream https://github.com/valleben/pr-practice.git
```

### 2.5 Verify who I am (contributor clone)

Set the identity **locally in this repo only**, so commits are attributed to `vbforge`:

```bash
git config user.name "vbforge"
git config user.email "<vbforge-email>"
```

Check:

```bash
git config user.name
git config user.email
git remote -v
```

Expected `git remote -v`:

```
origin    https://github.com/vbforge/pr-practice.git (fetch)
origin    https://github.com/vbforge/pr-practice.git (push)
upstream  https://github.com/valleben/pr-practice.git (fetch)
upstream  https://github.com/valleben/pr-practice.git (push)
```

**HTTPS login notes:**

- On the first `git push`, Git Credential Manager opens a browser login. Sign in as **`vbforge`**.
- If a push fails with a 403 or "permission denied to valleben", the wrong account is cached. Open **Windows Credential Manager → Windows Credentials**, remove the `git:https://github.com` entry and push again.
- If a password prompt appears, use a **personal access token** (with `repo` or contents write access), not the account password.

The starting state is now: `valleben/pr-practice` has 2 commits (`Initial commit`, `add app.txt`), and both local clones are in sync with it. (If the contributor clone doesn't have `add app.txt` yet, run `git pull upstream main` there, then `git push origin main`.)

---

## 3. Part 1: Basic PR (merge commit)

### 3.1 Contributor makes a change (`vbforge`, terminal)

```bash
git switch -c add-greeting
echo "hello" > greeting.txt
git add . && git commit -m "add greeting.txt"
git push -u origin add-greeting
```

### 3.2 Contributor opens the PR (`vbforge`, browser)

On `https://github.com/vbforge/pr-practice` click **Compare & pull request**. Check the direction:

- **base repository:** `valleben/pr-practice`, **base:** `main`
- **head repository:** `vbforge/pr-practice`, **compare:** `add-greeting`

Title: `Add greeting`. Add a short description, then **Create pull request**.

### 3.3 Maintainer reviews and merges (`valleben`, browser)

Open the PR. Look at the **Files changed** tab, then go back to **Conversation** and click **Merge pull request → Confirm merge** (the default *Create a merge commit*).

### 3.4 Sync everything

Maintainer:

```bash
cd ~/Desktop/valleben/pr-practice-owner
git pull
git log --oneline --graph
```

Contributor (sync the fork's `main` with upstream):

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

Clean up the contributor's branch. First delete the remote branch with the **Delete branch** button on the merged PR page, then:

```bash
git fetch --prune
git branch -d add-greeting
```

**Expected:** `main` now has a merge commit `Merge pull request #1 from vbforge/add-greeting` plus the original commit `add greeting.txt`.

---

## 4. Part 2: Review cycle (squash and merge)

### 4.1 Contributor opens a PR with a typo (`vbforge`)

```bash
git switch -c add-footer
echo "Footer: (c) 2026 pr-practce" > footer.txt
git add . && git commit -m "add footer.txt"
git push -u origin add-footer
```

Open a PR in the browser, as in step 3.2, with the title `Add footer`.

### 4.2 Maintainer requests changes (`valleben`, browser)

1. Open the PR → **Files changed**.
2. Hover over the line number in `footer.txt` and click the blue **+**.
3. Comment: `Typo: "practce" should be "practice"`, then click **Start a review**.
4. Click **Review changes → Request changes → Submit review**.

### 4.3 Contributor fixes it (`vbforge`)

Commit on the **same branch** and push. The PR updates itself:

```bash
echo "Footer: (c) 2026 pr-practice" > footer.txt
git add . && git commit -m "fix typo in footer.txt"
git push
```

Refresh the PR page. It now shows **2 commits**.

### 4.4 Maintainer approves and squashes (`valleben`, browser)

1. **Files changed → Review changes → Approve → Submit review.**
2. On the **Conversation** tab, open the merge button dropdown and choose **Squash and merge**.
3. Keep the default message (`Add footer (#2)`) and confirm.

### 4.5 Sync everything

Maintainer: `git pull`.

Contributor:

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
git fetch --prune
git branch -D add-footer
```

Note the capital `-D`. After a squash merge, Git does not recognize the branch as merged, because the original commits are not in `main`. Git refuses `-d`, and `-D` is the correct choice here.

**Expected:** `main` has **one** new commit, `Add footer (#2)`, even though the branch had two commits.

---

## 5. Part 3: Conflicting PRs (rebase, force-with-lease, rebase and merge)

### 5.1 Contributor creates two branches editing the **same line** (`vbforge`)

Both branches start from the same `main`:

```bash
git switch main
git switch -c title-a
sed -i 's/^line 2$/line 2 (from A)/' app.txt
git add . && git commit -m "change line 2 (A)"
git push -u origin title-a

git switch main
git switch -c title-b
sed -i 's/^line 2$/line 2 (from B)/' app.txt
git add . && git commit -m "change line 2 (B)"
git push -u origin title-b
```

Open **two PRs** in the browser: `Change line 2 (A)` from `title-a` and `Change line 2 (B)` from `title-b`.

### 5.2 Maintainer merges PR A (`valleben`, browser)

Merge `Change line 2 (A)` with the default **Create a merge commit**.

Now open PR B. GitHub shows **"This branch has conflicts that must be resolved"** and disables merging. Do **not** use the web conflict editor. The contributor will fix it properly from the terminal.

### 5.3 Contributor rebases onto upstream and resolves the conflict (`vbforge`)

```bash
git switch title-b
git fetch upstream
git rebase upstream/main
```

Expected: `CONFLICT (content): Merge conflict in app.txt`. Resolve it:

```bash
printf "line 1\nline 2 (A + B)\nline 3\n" > app.txt
git add app.txt
git rebase --continue
```

### 5.4 Update the PR with `--force-with-lease`

`title-b` was already pushed, but the rebase rewrote its commit (new hash), so a normal push is rejected. This is the accepted exception to the "never rewrite pushed history" rule, because it is **my own PR branch** that nobody else builds on:

```bash
git push --force-with-lease origin title-b
```

`--force-with-lease` refuses to overwrite the remote branch if someone else pushed to it in the meantime. That makes it safer than plain `--force`.

Refresh PR B. The conflict warning is gone.

### 5.5 Maintainer merges PR B with rebase and merge (`valleben`, browser)

Open the merge button dropdown, choose **Rebase and merge** and confirm. The commit is replayed on top of `main` **without a merge commit**.

### 5.6 Sync everything

Maintainer: `git pull`.

Contributor:

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
git fetch --prune
git branch -d title-a
git branch -D title-b
```

(`title-b` needs `-D` because rebase-and-merge also creates new commit hashes on `main`.)

---

## 6. Verification

Maintainer (`~/Desktop/valleben/pr-practice-owner`):

```bash
git status
git log --oneline --graph
git diff origin/main        # must print nothing
ls
cat app.txt
```

Contributor (`pr-practice-contributor`):

```bash
git fetch upstream
git status
git diff upstream/main      # must print nothing
git diff origin/main        # must print nothing
```

Expected final history on `main` (newest first; PR numbers may differ if I created other PRs or issues):

```
* change line 2 (B)
*   Merge pull request #3 from vbforge/title-a
|\
| * change line 2 (A)
|/
* Add footer (#2)
*   Merge pull request #1 from vbforge/add-greeting
|\
| * add greeting.txt
|/
* add app.txt
* Initial commit
```

Expected files: `README.md`, `app.txt`, `greeting.txt`, `footer.txt`.
Expected `app.txt`:

```
line 1
line 2 (A + B)
line 3
```

Success criteria:

- [ ] All 4 PRs show as **Merged** on GitHub.
- [ ] The history matches the graph above (merge commit, squash commit, rebased commit).
- [ ] Both local clones and the fork's `main` are identical to `valleben/pr-practice:main`.
- [ ] Commits from the contributor show **`vbforge`** as the author; the merges and the initial commits show **`valleben`**.
- [ ] No leftover feature branches on the fork or locally.

---

## 7. Takeaways

| Strategy | Used in | Result on `main` |
|----------|---------|------------------|
| **Merge commit** | Part 1 and PR A | Branch history is kept, plus an extra merge commit |
| **Squash and merge** | Part 2 | Many commits collapse into **one** commit |
| **Rebase and merge** | PR B | Commits are replayed linearly, with **no** merge commit |

- A PR is just a request to merge a **head** branch into a **base** branch. Pushing more commits to the head branch updates the PR automatically.
- Keep a fork in sync with `upstream` (`fetch upstream`, then `merge --ff-only`, then push to `origin`).
- When a PR becomes stale and conflicts, **rebase onto `upstream/main`** locally, resolve the conflict, and update the PR with `git push --force-with-lease`.
- Squash and rebase merges create new hashes, so Git can't see the original branch as merged. Delete such branches with `git branch -D`.
- Commit identity and credentials are per account. Check `git config user.name` and `git remote -v` before pushing.

## 8. Ideas for a follow-up task

- Revert a merged PR with GitHub's **Revert** button, then pull the result locally.
- Add **branch protection** on `main` (require a PR and an approval) and see what it blocks.
- Practice **PR templates**, **CODEOWNERS** and **required reviews**.
- Contribute to a PR from the maintainer's side by pushing a commit to the contributor's branch (with "Allow edits from maintainers" enabled).
