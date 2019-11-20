## 1 - Branches in a Nutshell
* Git stores data as snapshots
* Branches are just pointers to a commit
* `git checkout -b <branch_name>` creates and checkout the new branch
* `git branch <branch_name>` creates the new branch
* `git log --decorate` shows branch pointers
* `git checkout <branch_name>` changes to the branch
* `git log --decorate --graph` shows how history diverged
* Branches are a file with the 41 bytes of the SHA-1 that it points to

## 2 - 