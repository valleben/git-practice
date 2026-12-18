# Note: Syncing a Contributor Fork After the Maintainer Updates the Repo

## 1. Situation

After the PR practice, the maintainer (`valleben`) added a new folder `notes-task/` directly to `main` of `valleben/pr-practice` (commit `5beabf4`, pushed over SSH).

The contributor clone (`vbforge`, HTTPS) doesn't have that commit yet. Its `main` tracks **`origin`** (the fork), and the new commit exists only on **`upstream`** (the maintainer repo).

```
valleben/pr-practice   (upstream)   ── ... ── 87b9c11 ── 5beabf4   ← new
                                                  │
vbforge/pr-practice    (origin)     ── ... ── 87b9c11              ← fork is behind
                                                  │
local contributor clone             ── ... ── 87b9c11              ← local is behind
```

## 2. Key discovery

**A plain `git pull` in the contributor clone does not help.** It pulls from `origin` (the fork), and the fork itself is behind, so Git reports `Already up to date`.

The change has to travel through **two hops**:

```
upstream (maintainer)  →  fork (origin on GitHub)  →  local clone
```

## 3. How to sync

### Option A: Terminal only

```bash
cd /c/Users/admin/Desktop/GITHUB/individual-apps/pr-practice-contributor
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

| Command | What it does |
|---------|--------------|
| `git fetch upstream` | Downloads the maintainer's new commits and moves `upstream/main`. Working files stay untouched |
| `git merge --ff-only upstream/main` | Moves local `main` forward. It aborts instead of creating a merge commit if `main` has diverged |
| `git push origin main` | Updates the fork on GitHub, so the fork matches the maintainer repo |

Shorter equivalent: `git pull --ff-only upstream main`, then `git push origin main`.

To preview the incoming changes before applying them:

```bash
git log --oneline main..upstream/main
git diff main upstream/main --stat
```

### Option B: GitHub UI, then terminal

1. Open the fork `https://github.com/vbforge/pr-practice`.
2. Click **Sync fork → Update branch**. This is the first hop (upstream → fork).
3. In the local clone, run:

```bash
git switch main
git pull
```

This is the second hop (fork → local), and plain `git pull` works now because `origin` already has the commit.

## 4. Verification

```bash
git log --oneline -3          # newest commit is 5beabf4
ls                            # notes-task/ is present
git diff upstream/main        # must print nothing
git status                    # up to date with origin/main
```

## 5. Rules of thumb

- **Who has the new commits?** Check `git fetch upstream` and `git log main..upstream/main`. If commits are listed, the contributor is behind.
- **Always sync `main` before starting a new feature branch.** Then the PR starts from the current state and is less likely to conflict.
- **Keep `main` of the fork clean.** Work only on feature branches, and `main` can always fast-forward (`--ff-only`).
- **If a feature branch is already open and behind**, rebase it onto upstream:

  ```bash
  git switch my-branch
  git fetch upstream
  git rebase upstream/main
  git push --force-with-lease origin my-branch
  ```

- **Line-ending warning** (`LF will be replaced by CRLF`) on Windows is harmless. It is only Git's line-ending conversion.

## 6. Summary

| Who changed `main` | Where the contributor must pull from | Steps |
|--------------------|--------------------------------------|-------|
| The contributor's own fork (e.g. merged own PR via the fork) | `origin` | `git pull` |
| The maintainer (`upstream`) | `upstream`, then push to `origin` | `fetch upstream`, `merge --ff-only upstream/main`, `push origin main` (or **Sync fork** in the UI, then `git pull`) |
