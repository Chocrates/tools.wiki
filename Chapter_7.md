# 7 - Git Tools
## 1 - Revision Selection
* You can specify revisions by a partial SHA-1
    * At least 4 characters long and unique
    * `git log --abbrev-commit --pretty=oneline`
* Branch references
    * use the branch name instead of the commit if it is at the tip of the branch
    * `git rev-parse <branch>` shows the commit a branch points to
* Reflog
    * `git reflog` shows what HEAD has pointed to for the last few months
    * `git show HEAD@{n}` refers to the reflog number
    * `git show master@{yseterday}` would show you yesterday, but only works for what is in the reflog
    * `git log -g` shows the reflog
    * reflog is strictly local
* `<commit>^<n>` means the nth parent of the commit
* `<commit>~<n>` means the nth parent of the parent, so HEAD~2 would be the grandparent
* `<branch>..<branch>` shows you the range of commits in one branch but not the other
* `^<branch>` and `--not <branch>`  allow you to specify multiple branches and trim out any you don't want  
* `<branch>...<branch>` indicates all commits that are in either branch but not in both  

## 2 - Interactive Staging  
* `git add -i` enters interactive staging 
    * Allows you to unstage changes
    * `p` allows you to stage or unstage parts of a file   

## 3 - Stashing and Cleaning
* Stashing allows you to save dirty workspaces when context switching  
* `git stash --keep-index`  stashes and leaves the changes locally I guess?  
* `git stash -u` saves untracked files into the stash as well  
* `git stash --patch` lets you interactively decide what to stash   
* `git stash branch <branch name>` creates a new branch from the stashed changes  
* `git clean` removes EVERYTHING from your working directory that isn't tracked  
* `git stash --all` moves everything in your working directory into the stash, safer than clean usually 

## 4 - Signing your work  
*  