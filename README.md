# git-practice

## this repo constructed for personal practice with git

(the main purpose is to get familiar with local/remote repos, commits, contributing, etc.)

---

```
[WORKING DIR]          [STAGING AREA]         [LOCAL REPO]           [REMOTE REPO]
     │                       │                      │                       │
     │  (1) Edit/Create      │                      │                       │
     ├── git add ───────────►│                      │                       │
     │                       │  (2) Snapshot        │                       │
     │                       ├── git commit -m ────►│                       │
     │                       │                      │  (3) Upload           │
     │                       │                      ├── git push ──────────►│
     │                       │                      │                       │
     │  (4) Sync Remote      │                      │                       │
     │◄──────────────  git pull (fetch + merge) ────┴───────────────────────┤
     │                       │                      │                       │
     │  (5) Compare Changes  │                      │                       │
     ├── git diff ──────────►│ (WD vs Staging)      │                       │
     │                       ├── git diff --staged ►│ (Staging vs HEAD)     │
     │                       │                      │                       │
     │  (6) Branch & Merge   │                      │                       │
     │                       │  git switch -c feat  │                       │
     │                       │  ... commit ...      │                       │
     │                       │  git switch main     │                       │
     │◄──────────── git merge feat ─────────────────┤                       │
     │                       │                      │                       │
```

---

![](notes/git-flow-simple.png)

---

![](notes/git-commands-cheat-sheet.png)

---

