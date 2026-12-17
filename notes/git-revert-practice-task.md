# Practice Task: `git revert`

## 1. Goal

I want to practice `git revert` on a small repository with a short history, in two parts:

- **Part 1:** revert a single commit.
- **Part 2:** revert several commits (two) in one go.

At the end, the **content (tree) of the project must be identical to the state after commit 2**, both locally and on the remote.

> **Important:** `git revert` never deletes history. It adds *new* commits that undo older ones. So at the end `HEAD` will **not** point at commit 2. The project will just **look exactly like** commit 2. (Making `HEAD` literally point at commit 2 would be `git reset`, which is a different exercise.)

**Why revert?** It is the safe way to undo changes that are already pushed. No force-push is needed, and teammates simply pull the new commits.

---

## 2. Setup

### 2.1 Create the remote repository

On GitHub, create a new repository named **`revert-practice`**:

- Do **not** add a README, `.gitignore` or license, so the repository stays empty.

### 2.2 Clone it into the `valleben` root folder

```bash
cd ~/Desktop/valleben
git clone git@github.com:valleben/revert-practice.git revert-practice
cd revert-practice
```

Git will warn that you cloned an empty repository. That is expected.

### 2.3 Build the history (5 commits)

Each commit adds exactly one file, so reverting never causes conflicts.

```bash
echo "file 1" > file1.txt && git add . && git commit -m "commit 1: add file1.txt"
echo "file 2" > file2.txt && git add . && git commit -m "commit 2: add file2.txt"
echo "file 3" > file3.txt && git add . && git commit -m "commit 3: add file3.txt"
echo "file 4" > file4.txt && git add . && git commit -m "commit 4: add file4.txt"
echo "file 5" > file5.txt && git add . && git commit -m "commit 5: add file5.txt"
git push -u origin main
```

Check the result:

```bash
git log --oneline
ls
```

Expected: 5 commits, files `file1.txt` … `file5.txt`.

**Write down the hashes** of commits 2, 3 and 4. They are needed later. In this document they appear as `<c2>`, `<c3>`, `<c4>`.

---

## 3. Part 1: Revert a single commit

Undo the **latest** commit (commit 5).

```bash
git revert HEAD --no-edit
```

(`--no-edit` accepts the default message instead of opening an editor.)

Check:

```bash
git log --oneline
ls
```

Expected:

- 6 commits; the newest is `Revert "commit 5: add file5.txt"`.
- `file5.txt` is gone; `file1.txt` … `file4.txt` remain.

Publish:

```bash
git push
```

A normal push is enough. No force is needed, because history was only extended.

---

## 4. Part 2: Revert several commits

Now undo commits 4 and 3, so only commits 1 and 2 remain in effect. Revert **from newest to oldest**:

```bash
git revert --no-edit <c4> <c3>
```

Git creates one revert commit per reverted commit, in the order given.

Check:

```bash
git log --oneline
ls
```

Expected:

- 8 commits in total (5 original + 3 reverts).
- Only `file1.txt` and `file2.txt` exist.

Publish:

```bash
git push
```

### Optional variant: one combined revert commit

If you want a single commit instead of two, you can do this instead of the command above:

```bash
git revert --no-commit <c4> <c3>
git commit -m "Revert commits 3 and 4"
```

### Optional variant: revert a range

```bash
git revert --no-edit <c3>^..<c4>
```

This reverts everything from commit 3 up to commit 4 (inclusive), newest first.

---

## 5. Verification

The project must match commit 2, locally and remotely.

```bash
# 1. Working tree is clean and in sync with the remote
git status

# 2. Local tree vs. commit 2: must print nothing
git diff <c2> HEAD

# 3. Remote tree vs. commit 2: must print nothing
git fetch
git diff <c2> origin/main

# 4. Only the expected files exist
ls
```

Expected final history (newest first):

```
Revert "commit 3: add file3.txt"
Revert "commit 4: add file4.txt"
Revert "commit 5: add file5.txt"
commit 5: add file5.txt
commit 4: add file4.txt
commit 3: add file3.txt
commit 2: add file2.txt
commit 1: add file1.txt
```

Success criteria:

- [ ] `git status` says the branch is up to date with `origin/main`, and the working tree is clean.
- [ ] `git diff <c2> HEAD` and `git diff <c2> origin/main` print nothing.
- [ ] Only `file1.txt` and `file2.txt` are present.
- [ ] Original commits 1 to 5 are still in the history (nothing was rewritten).

---

## 6. Takeaways

- `git revert` creates **new commits** that invert old ones, so it is safe for already-pushed history.
- It can revert **one or many** commits. Give them newest-first to avoid conflicts.
- Reverting to "the state of commit N" is not the same as moving `HEAD` to commit N (`git reset`).
- Compare states with `git diff <commit> HEAD`. Empty output means identical content.

## 7. Ideas for a follow-up task

- Revert a commit from the **middle** of the history and handle a **conflict** (`git revert --continue` / `--abort`).
- **Revert a revert** to bring a change back.
- Revert a **merge commit** (`git revert -m 1 <merge>`).
