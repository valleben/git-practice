## pr-practice-owner (terminal flow)

```bash
admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ git clone git@github.com:valleben/pr-practice.git pr-practice-owner
Cloning into 'pr-practice-owner'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd pr-practice-owner/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ printf "line 1\nline 2\nline 3\n" > app.txt
git add . && git commit -m "add app.txt"
git push
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[main a059214] add app.txt
1 file changed, 3 insertions(+)
create mode 100644 app.txt
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 284 bytes | 284.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github-valleben:valleben/pr-practice.git
9cd0de5..a059214  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git pull
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 0), reused 3 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (4/4), 1.15 KiB | 130.00 KiB/s, done.
From github-valleben:valleben/pr-practice
a059214..a495605  main       -> origin/main
Updating a059214..a495605
Fast-forward
greeting.txt | 1 +
1 file changed, 1 insertion(+)
create mode 100644 greeting.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git log --oneline --graph
*   a495605 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from vbforge/add-greeting
    |\
    | * 5b967b8 add greeting.txt
    |/
* a059214 add app.txt
* 9cd0de5 Initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git log --oneline --graph
*   a495605 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from vbforge/add-greeting
    |\
    | * 5b967b8 add greeting.txt
    |/
* a059214 add app.txt
* 9cd0de5 Initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git branch
* main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git pull
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 1 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 1.01 KiB | 129.00 KiB/s, done.
From github-valleben:valleben/pr-practice
a495605..3cc1928  main       -> origin/main
Updating a495605..3cc1928
Fast-forward
footer.txt | 1 +
1 file changed, 1 insertion(+)
create mode 100644 footer.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git log --oneline --graph
* 3cc1928 (HEAD -> main, origin/main, origin/HEAD) Add footer (#2)
*   a495605 Merge pull request #1 from vbforge/add-greeting
    |\
    | * 5b967b8 add greeting.txt
    |/
* a059214 add app.txt
* 9cd0de5 Initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git pull
remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 7 (delta 2), reused 4 (delta 1), pack-reused 0 (from 0)
Unpacking objects: 100% (7/7), 1.36 KiB | 55.00 KiB/s, done.
From github-valleben:valleben/pr-practice
3cc1928..d344903  main       -> origin/main
Updating 3cc1928..d344903
Fast-forward
app.txt | 2 +-
1 file changed, 1 insertion(+), 1 deletion(-)

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$ git status
git log --oneline --graph
git diff origin/main        # must print nothing
ls
cat app.txt
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
* d344903 (HEAD -> main, origin/main, origin/HEAD) change line 2 (B)
*   dc483d3 Merge pull request #3 from vbforge/title-a
    |\
    | * 686385c change line 2 (A)
    |/
* 3cc1928 Add footer (#2)
*   a495605 Merge pull request #1 from vbforge/add-greeting
    |\
    | * 5b967b8 add greeting.txt
    |/
* a059214 add app.txt
* 9cd0de5 Initial commit
  README.md  app.txt  footer.txt  greeting.txt
  line 1
  line 2 (A + B)
  line 3

admin@Vlad-PC MINGW64 ~/Desktop/valleben/pr-practice-owner (main)
$
```