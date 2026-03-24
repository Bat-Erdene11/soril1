# Soril
Git PR туршилт
User@216-16 MINGW64 ~
$ cd ~/desktop/

User@216-16 MINGW64 ~/desktop
$ mkdir my-git-work

User@216-16 MINGW64 ~/desktop
$ cd my-git-work

User@216-16 MINGW64 ~/desktop/my-git-work
$ git clone https://github.com/Bat-Erdene11/soril1.git
Cloning into 'soril1'...
remote: Enumerating objects: 7, done.
remote: Counting objects: 100% (7/7), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 7 (delta 0), reused 6 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (7/7), done.

User@216-16 MINGW64 ~/desktop/my-git-work
$ git init
Initialized empty Git repository in C:/Users/User/Desktop/my-git-work/.git/

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ ls
soril1/

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ echo "# Soriliin dasgal"> README.md

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ git add README.md
warning: in the working copy of 'README.md', LF will be replaced by CRLF the nex

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ git commit -m "soriliin commit: README"
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'User@216-16.(none)')

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ git config user.email "www.baagii2020@gmail.com"

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ git config user.name "Bat-Erdene"

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ git add README.md

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ git commit -m "soriliin commit: README"
[master (root-commit) 8abf17b] soriliin commit: README
 1 file changed, 1 insertion(+)
 create mode 100644 README.md

User@216-16 MINGW64 ~/desktop/my-git-work (master)
$ git branch -M main

User@216-16 MINGW64 ~/desktop/my-git-work (main)
$ git remote add origin https://github.com/Bat-Erdene11/soril1.git

User@216-16 MINGW64 ~/desktop/my-git-work (main)
$ git push -u origin main
To https://github.com/Bat-Erdene11/soril1.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/Bat-Erdene11/soril1.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

User@216-16 MINGW64 ~/desktop/my-git-work (main)
$ git checkout -b feature-test
Switched to a new branch 'feature-test'

User@216-16 MINGW64 ~/desktop/my-git-work (feature-test)
$ echo "git PR туршилт">> README.md

User@216-16 MINGW64 ~/desktop/my-git-work (feature-test)
$ git add README.md
warning: in the working copy of 'README.md', LF will be replaced by CRLF the nex

User@216-16 MINGW64 ~/desktop/my-git-work (feature-test)
$ git commit -m "README файлд текст нэмэв"
[feature-test f80b630] README файлд текст нэмэв
 1 file changed, 1 insertion(+)

User@216-16 MINGW64 ~/desktop/my-git-work (feature-test)
$ git push origin feature-test
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (6/6), 545 bytes | 545.00 KiB/s, done.
Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'feature-test' on GitHub by visiting:
remote:      https://github.com/Bat-Erdene11/soril1/pull/new/feature-test
remote:
To https://github.com/Bat-Erdene11/soril1.git
 * [new branch]      feature-test -> feature-test

User@216-16 MINGW64 ~/desktop/my-git-work (feature-test)
$ git checkout main
Switched to branch 'main'

User@216-16 MINGW64 ~/desktop/my-git-work (main)
$ git pull origin main
remote: Enumerating objects: 7, done.
remote: Counting objects: 100% (7/7), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 7 (delta 0), reused 6 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (7/7), 1.35 KiB | 138.00 KiB/s, done.
From https://github.com/Bat-Erdene11/soril1
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> origin/main
fatal: refusing to merge unrelated histories

User@216-16 MINGW64 ~/desktop/my-git-work (main)
$ git log --oneline --graph --all
* f80b630 (origin/feature-test, feature-test) README файлд текст нэмэв
* 8abf17b (HEAD -> main) soriliin commit: README
*   eff4b38 (origin/main) Merge pull request #1 from Bat-Erdene11/fueture-test
|\
| * b5818c3 README файлд текст оруулав
|/
* ac18dea Soriliin README

User@216-16 MINGW64 ~/desktop/my-git-work (main)
$ git log --oneline --graph --all
* f80b630 (origin/feature-test, feature-test) README файлд текст нэмэв
* 8abf17b (HEAD -> main) soriliin commit: README
*   eff4b38 (origin/main) Merge pull request #1 from Bat-Erdene11/fueture-test
|\
| * b5818c3 README файлд текст оруулав
|/
* ac18dea Soriliin README

User@216-16 MINGW64 ~/desktop/my-git-work (main)
$
