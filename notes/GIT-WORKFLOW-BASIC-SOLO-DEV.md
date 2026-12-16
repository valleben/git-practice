# 📌 Git Workflow Reminder (Solo Developer)

This document describes the correct workflow when working with feature branches, merging into `main`, pulling remote changes, and continuing development.

---

## ✅ General Rules

- `main` must always be clean and working
- work only in `feature/*` branches
- merge feature → main when ready
- always update local main from remote
- update feature branch from main before continuing work

Recommended branch naming:

feature/security-issues
feature/ui-update
feature/docker-config
bugfix/login-error


---

## ✅ Standard Flow

```

feature → main → push → actions → pull → update feature → continue

```

---

## ✅ Step-by-Step Workflow

### 1. Work in feature branch

```

git checkout -b feature/security-issues

```

or

```

git switch -c feature/security-issues

```

Work and commit:

```

git add .
git commit -m "add validation"
git push origin feature/security-issues

```

---

### 2. Merge feature into main

```

git checkout main
git pull origin main
git merge feature/security-issues
git push origin main

```

Git may open editor → write merge message → save (`:wq`)

Example merge message:

```

Merge branch 'feature/security-issues' into main

Add security validation
Fix SQL injection
Add tests

```

---

### 3. Remote may add commits (GitHub Actions, badges, version, etc.)

After push, remote main may change.

So you must update local main.

```

git checkout main
git pull origin main

```

Now local main = remote main

---

### 4. Continue working on feature branch

Do NOT delete feature if work is not finished.

Switch back:

```

git checkout feature/security-issues

```

Update feature from main:

```

git merge main

```

Recommended for solo dev.

Alternative (clean history):

```

git rebase main

```

---

### 5. Continue development

```

git add .
git commit -m "continue security fixes"
git push origin feature/security-issues

```

Repeat cycle.

---

## ✅ Perfect Git Flow (Solo Developer)

```

main (stable)
↑
merge
↑
feature branch (work here)

```

Full cycle:

```

1. create feature
2. work
3. commit
4. push feature
5. merge to main
6. push main
7. pull main
8. merge main into feature
9. continue work

```

Commands version:

```

git switch main
git pull origin main

git switch feature/my-feature
git merge main

# work

git add .
git commit -m "update"
git push

# merge again

git switch main
git pull
git merge feature/my-feature
git push

```

---

## ✅ Safe Rules

✔ always pull before merge  
✔ never work directly in main  
✔ do not delete feature until finished  
✔ merge main into feature after remote changes  
✔ write merge messages  

---

## ✅ Optional Useful Commands

Check branches

```

git branch

```

Check history

```

git log --oneline --graph

```

Check remote

```

git status

```

Abort merge

```

git merge --abort

```

Abort rebase

```

git rebase --abort

```

---

## ✅ Recommended for this project

✔ feature branches  
✔ merge (not rebase)  
✔ pull before merge  
✔ push main after merge  
✔ update feature from main  

This keeps history safe and clean.


---

