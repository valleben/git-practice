# Practice Task: `git rebase`

## 1. Goal

I want to practice `git rebase` on a small repository, in three parts:

- **Part 1:** rebase a feature branch onto an updated `main` (no conflicts).
- **Part 2:** rebase with a **conflict** and resolve it.
- **Part 3:** **interactive rebase**: squash several messy commits into one clean commit.

At the end, `main` must have a **fully linear history** (no merge commits), identical locally and on the remote.

> **Important:** rebase **rewrites history**. It replays commits on a new base, so they get **new hashes**. That is safe here, because all rebased commits live on local branches that were **never pushed**. Golden rule: never rebase commits that others already use.

**Merge vs. rebase in one line:** merge ties two histories together with a merge commit, while rebase moves your commits to the tip of another branch, so history looks like it happened in a straight line.

---

## 2. Setup

### 2.1 Create the remote repository

On GitHub, create a new repository named **`rebase-practice`**:

- Do **not** add a README, `.gitignore` or license, so the repository stays empty.

### 2.2 Clone it into the `valleben` root folder

```bash
cd ~/Desktop/valleben
git clone git@github.com:valleben/rebase-practice.git rebase-practice
cd rebase-practice
```

### 2.3 Create the base history on `main` (2 commits)

```bash
echo "# rebase-practice" > README.md && git add . && git commit -m "add README.md"
printf "line 1\nline 2\nline 3\n" > app.txt && git add . && git commit -m "add app.txt"
git push -u origin main
```

Check:

```bash
git log --oneline
```

Expected: 2 commits.

---

## 3. Part 1: Rebase a branch onto updated `main` (no conflicts)

### 3.1 Create a feature branch with 2 commits

```bash
git switch -c login
echo "login" > login.txt && git add . && git commit -m "add login.txt"
echo "login ui" > login-ui.txt && git add . && git commit -m "add login-ui.txt"
```

### 3.2 Meanwhile, `main` moves forward

```bash
git switch main
echo "main 3" > main3.txt && git add . && git commit -m "add main3.txt"
git push
```

### 3.3 Look at the divergence

```bash
git log --oneline --graph --all
```

Expected: history forked after `add app.txt`. `main` has `add main3.txt`, and `login` has two commits of its own.

```
* add main3.txt          (main)
| * add login-ui.txt     (login)
| * add login.txt
|/
* add app.txt
* add README.md
```

### 3.4 Rebase `login` onto `main`

```bash
git switch login
git rebase main
git log --oneline --graph --all
```

Expected: the graph is now a **straight line**, with the two login commits sitting after `add main3.txt`. Their **hashes changed**. Compare with the earlier output.

### 3.5 Fast-forward `main` and publish

```bash
git switch main
git merge login        # fast-forward, no merge commit
git push
git branch -d login
```

---

## 4. Part 2: Rebase with a conflict

### 4.1 Branch edits line 2 of `app.txt`

```bash
git switch -c title
sed -i 's/^line 2$/line 2 (feature)/' app.txt
git add . && git commit -m "change line 2 (feature)"
```

### 4.2 `main` edits **the same line**

```bash
git switch main
sed -i 's/^line 2$/line 2 (main)/' app.txt
git add . && git commit -m "change line 2 (main)"
git push
```

### 4.3 Rebase and hit the conflict

```bash
git switch title
git rebase main
```

Expected: Git stops with `CONFLICT (content): Merge conflict in app.txt`, and `git status` shows `rebase in progress`.

*(Optional warm-up: run `git rebase --abort` to see everything return to the pre-rebase state, then start the rebase again.)*

Open `app.txt`. It looks like this:

```
line 1
<<<<<<< HEAD
line 2 (main)
=======
line 2 (feature)
>>>>>>> <hash> (change line 2 (feature))
line 3
```

During a rebase, `HEAD` side = the branch you rebase **onto** (`main`), and the lower side = **your** commit being replayed.

### 4.4 Resolve it

Replace the whole file with the combined result:

```bash
printf "line 1\nline 2 (main + feature)\nline 3\n" > app.txt
git add app.txt
git rebase --continue
```

(Git may open an editor for the commit message. Just save and close it.)

### 4.5 Fast-forward `main` and publish

```bash
git switch main
git merge title
git push
git branch -d title
```

---

## 5. Part 3: Interactive rebase (squash)

### 5.1 Create a branch with messy commits

```bash
git switch -c cleanup
echo "step 1" >> cleanup.txt && git add . && git commit -m "wip"
echo "step 2" >> cleanup.txt && git add . && git commit -m "fix typo"
echo "step 3" >> cleanup.txt && git add . && git commit -m "wip again"
```

### 5.2 Squash the 3 commits into 1

```bash
git rebase -i main
```

The editor lists commits **oldest first**:

```
pick 1111111 wip
pick 2222222 fix typo
pick 3333333 wip again
```

Change the 2nd and 3rd lines from `pick` to `squash` (or `s`):

```
pick 1111111 wip
squash 2222222 fix typo
squash 3333333 wip again
```

Save and close. A second editor opens for the combined message. Replace everything with:

```
add cleanup feature
```

Save and close.

> **Vim tips (default Git Bash editor):** press `i` to edit, `Esc` when done, then type `:wq` and press Enter to save and quit.

Check:

```bash
git log --oneline
```

Expected: **one** commit `add cleanup feature` on top of `change line 2 (feature)`.

### 5.3 Fast-forward `main` and publish

```bash
git switch main
git merge cleanup
git push
git branch -d cleanup
```

---

## 6. Verification

```bash
# 1. Working tree clean and in sync with the remote
git status

# 2. History is a straight line, with no "Merge" commits
git log --oneline --graph

# 3. Local and remote are identical (must print nothing)
git fetch
git diff origin/main

# 4. Files and content
ls
cat app.txt
```

Expected final history (newest first):

```
* add cleanup feature
* change line 2 (feature)
* change line 2 (main)
* add login-ui.txt
* add login.txt
* add main3.txt
* add app.txt
* add README.md
```

Expected files: `README.md`, `app.txt`, `main3.txt`, `login.txt`, `login-ui.txt`, `cleanup.txt`.
Expected `app.txt`:

```
line 1
line 2 (main + feature)
line 3
```

Success criteria:

- [ ] `git status` is clean and up to date with `origin/main`.
- [ ] `git log --graph` shows one straight line with **no merge commits**.
- [ ] `git diff origin/main` prints nothing.
- [ ] `cleanup.txt` is in a single commit (the 3 messy commits are gone from history).
- [ ] No force-push was needed at any point.

---

## 7. Takeaways

- `git rebase <base>` **replays** your commits on top of `<base>`, which gives them new hashes.
- Rebasing a branch and then fast-forwarding `main` gives a **linear history** without merge commits.
- During a conflict: edit the file, then `git add`, then `git rebase --continue` (or `git rebase --abort` to bail out).
- `git rebase -i` lets you `squash`, `reword`, `drop`, `edit` and reorder **local** commits before sharing them.
- **Golden rule:** only rebase commits that have not been pushed or shared.

## 8. Ideas for a follow-up task

- Rebase a branch that **was already pushed**, then update it with `git push --force-with-lease`.
- Use `reword`, `drop` and reordering in `git rebase -i`.
- Use `git pull --rebase` with two clones, as in the earlier collaboration task.
- Compare `git rebase` with `git merge` on identical history and look at both graphs.
