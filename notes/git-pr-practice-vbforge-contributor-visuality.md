## pr-practice-contributor (terminal flow)

```bash
admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps
$ git clone https://github.com/vbforge/pr-practice.git pr-practice-contributor
Cloning into 'pr-practice-contributor'...
remote: Enumerating objects: 6, done.
remote: Counting objects: 100% (6/6), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 6 (delta 0), reused 3 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (6/6), done.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps
$ cd pr-practice-contributor/

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git remote add upstream https://github.com/valleben/pr-practice.git

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git config user.name
vbforge

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git config user.email
vladbogdantsev@gmail.com

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git remote -v
origin  https://github.com/vbforge/pr-practice.git (fetch)
origin  https://github.com/vbforge/pr-practice.git (push)
upstream        git@github-valleben:valleben/pr-practice.git (fetch)
upstream        git@github-valleben:valleben/pr-practice.git (push)

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git switch -c add-greeting
echo "hello" > greeting.txt
git add . && git commit -m "add greeting.txt"
git push -u origin add-greeting
Switched to a new branch 'add-greeting'
warning: in the working copy of 'greeting.txt', LF will be replaced by CRLF the next time Git touches it
[add-greeting 5b967b8] add greeting.txt
 1 file changed, 1 insertion(+)
 create mode 100644 greeting.txt
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 319 bytes | 319.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'add-greeting' on GitHub by visiting:
remote:      https://github.com/vbforge/pr-practice/pull/new/add-greeting
remote:
To https://github.com/vbforge/pr-practice.git
 * [new branch]      add-greeting -> add-greeting
branch 'add-greeting' set up to track 'origin/add-greeting'.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (add-greeting)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git fetch upstream
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 887 bytes | 295.00 KiB/s, done.
From github-valleben:valleben/pr-practice
 * [new branch]      main       -> upstream/main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git merge --ff-only upstream/main
Updating a059214..a495605
Fast-forward
 greeting.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 greeting.txt

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git push origin main
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/vbforge/pr-practice.git
   a059214..a495605  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git fetch --prune
From https://github.com/vbforge/pr-practice
 - [deleted]         (none)     -> origin/add-greeting

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git branch -d add-greeting
Deleted branch add-greeting (was 5b967b8).

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git log --oneline --graph
*   a495605 (HEAD -> main, upstream/main, origin/main, origin/HEAD) Merge pull request #1 from vbforge/add-greeting
|\
| * 5b967b8 add greeting.txt
|/
* a059214 add app.txt
* 9cd0de5 Initial commit

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git branch
* main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git switch -c add-footer
echo "Footer: (c) 2026 pr-practce" > footer.txt
git add . && git commit -m "add footer.txt"
git push -u origin add-footer
Switched to a new branch 'add-footer'
warning: in the working copy of 'footer.txt', LF will be replaced by CRLF the next time Git touches it
[add-footer f282095] add footer.txt
 1 file changed, 1 insertion(+)
 create mode 100644 footer.txt
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 368 bytes | 368.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'add-footer' on GitHub by visiting:
remote:      https://github.com/vbforge/pr-practice/pull/new/add-footer
remote:
To https://github.com/vbforge/pr-practice.git
 * [new branch]      add-footer -> add-footer
branch 'add-footer' set up to track 'origin/add-footer'.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (add-footer)
$ echo "Footer: (c) 2026 pr-practice" > footer.txt
git add . && git commit -m "fix typo in footer.txt"
git push
warning: in the working copy of 'footer.txt', LF will be replaced by CRLF the next time Git touches it
[add-footer e07ec7d] fix typo in footer.txt
 1 file changed, 1 insertion(+), 1 deletion(-)
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 295 bytes | 295.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/vbforge/pr-practice.git
   f282095..e07ec7d  add-footer -> add-footer

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (add-footer)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git fetch upstream
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 1 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 1.01 KiB | 346.00 KiB/s, done.
From github-valleben:valleben/pr-practice
   a495605..3cc1928  main       -> upstream/main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git merge --ff-only upstream/main
Updating a495605..3cc1928
Fast-forward
 footer.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 footer.txt

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git push origin main
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/vbforge/pr-practice.git
   a495605..3cc1928  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git fetch --prune

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git baranch
git: 'baranch' is not a git command. See 'git --help'.

The most similar command is
        branch

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git branch
  add-footer
* main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git branch -d add-footer
warning: deleting branch 'add-footer' that has been merged to
         'refs/remotes/origin/add-footer', but not yet merged to HEAD
Deleted branch add-footer (was e07ec7d).

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git branch
* main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git branch -D add-footer
error: branch 'add-footer' not found

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git log --oneline --graph
* 3cc1928 (HEAD -> main, upstream/main, origin/main, origin/HEAD) Add footer (#2)
*   a495605 Merge pull request #1 from vbforge/add-greeting
|\
| * 5b967b8 add greeting.txt
|/
* a059214 add app.txt
* 9cd0de5 Initial commit

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git switch main
git switch -c title-a
sed -i 's/^line 2$/line 2 (from A)/' app.txt
git add . && git commit -m "change line 2 (A)"
git push -u origin title-a
Already on 'main'
Your branch is up to date with 'origin/main'.
Switched to a new branch 'title-a'
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[title-a 686385c] change line 2 (A)
 1 file changed, 1 insertion(+), 1 deletion(-)
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 286 bytes | 286.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'title-a' on GitHub by visiting:
remote:      https://github.com/vbforge/pr-practice/pull/new/title-a
remote:
To https://github.com/vbforge/pr-practice.git
 * [new branch]      title-a -> title-a
branch 'title-a' set up to track 'origin/title-a'.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (title-a)
$ git switch main
git switch -c title-b
sed -i 's/^line 2$/line 2 (from B)/' app.txt
git add . && git commit -m "change line 2 (B)"
git push -u origin title-b
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Switched to a new branch 'title-b'
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[title-b 46c10f3] change line 2 (B)
 1 file changed, 1 insertion(+), 1 deletion(-)
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 287 bytes | 287.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'title-b' on GitHub by visiting:
remote:      https://github.com/vbforge/pr-practice/pull/new/title-b
remote:
To https://github.com/vbforge/pr-practice.git
 * [new branch]      title-b -> title-b
branch 'title-b' set up to track 'origin/title-b'.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (title-b)
$ git switch title-b
Already on 'title-b'
Your branch is up to date with 'origin/title-b'.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (title-b)
$ git fetch upstream
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 888 bytes | 296.00 KiB/s, done.
From github-valleben:valleben/pr-practice
   3cc1928..dc483d3  main       -> upstream/main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (title-b)
$ git rebase upstream/main
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not apply 46c10f3... change line 2 (B)
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config advice.mergeConflict false"
Could not apply 46c10f3... change line 2 (B)

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (title-b|REBASE 1/1)
$ printf "line 1\nline 2 (A + B)\nline 3\n" > app.txt
git add app.txt
git rebase --continue
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[detached HEAD a0ce379] change line 2 (B)
 1 file changed, 1 insertion(+), 1 deletion(-)
Successfully rebased and updated refs/heads/title-b.

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (title-b)
$ git push --force-with-lease origin title-b
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 289 bytes | 289.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/vbforge/pr-practice.git
 + 46c10f3...a0ce379 title-b -> title-b (forced update)

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (title-b)
$ git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
git fetch --prune
git branch -d title-a
git branch -D title-b
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (1/1), done.
remote: Total 3 (delta 1), reused 2 (delta 1), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 278 bytes | 69.00 KiB/s, done.
From github-valleben:valleben/pr-practice
   dc483d3..d344903  main       -> upstream/main
Updating 3cc1928..d344903
Fast-forward
 app.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/vbforge/pr-practice.git
   3cc1928..d344903  main -> main
Deleted branch title-a (was 686385c).
Deleted branch title-b (was a0ce379).

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git fetch upstream

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git diff upstream/main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$ git diff origin/main

admin@Vlad-PC MINGW64 ~/Desktop/GITHUB/individual-apps/pr-practice-contributor (main)
$
```