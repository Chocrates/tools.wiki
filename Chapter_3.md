## 1 - Branches in a Nutshell
* Git stores data as snapshots
* Branches are just pointers to a commit
* `git checkout -b <branch_name>` creates and checkout the new branch
* `git branch <branch_name>` creates the new branch
* `git log --decorate` shows branch pointers
* `git checkout <branch_name>` changes to the branch
* `git log --decorate --graph` shows how history diverged
* Branches are a file with the 41 bytes of the SHA-1 that it points to

## 2 - Branching and Merging
* Create and checkout a new branch
* Add a commit
* `git merge <branch>` Merges the branch to the current branch
    * For instance if you are currently on master and you merge a branch, you will merge those commits on top of master
* `fast-forward` means the commit you are merging has the current commit in its history, so you can simply update the pointer
* `git branch -d <branch name>` deletes the branch locally
* `recursive` merge happens when you can't `fast-forward`
    * Starts at the nearest common ancestor
    * creates a new snapshot with the merge
    * Does a _simple_ three way merge
* Merge conflicts
    * Git pauses the merge process when it can't auto merge
    * `git status` will list the unmerged paths that need to be manually merged
    * Adds standard _conflict-resolution_ markers to the merge conflicts
    * HEAD:<file> means the top of the branch you are merging too
        * Often the HEAD of master
    * <branch>:<file> means the data in the file you are merging from, so the feature branch
    * After the conflict is fixed, remove the conflict-resolution lines, including the ='s
    * `git mergetool` starts a graphical merge tool
        * Need to set the `merge.tool` config option to pick the merge tool you prefer, though it will default to something usually
    * `git commit` finally to merge the fix, no comment is needed

## 3 - Branch Management
* `git branch` lists all current branches
    * `*` points to the current branch
* `git branch -v` shows the last commit on each branch
* `git branch --merged` and `git branch --no-merged` will filter the branches to those that are or are not merged to the current branch
* Deleting branches that have not been merged will result in an error message that you can override with a `-D` command
* `git branch <--merged|--no-merged> <branch name>` will show you the status for branches other than the current one  

## 4 - Branching Workflows
* Three way merging allows long lived branches without overhead
    * IE Master, Develop, Next, etc branches for release management
* Most all work should be in short lived _topic_ branches
* These are only local until you push them to the server

## 5 - Remote Branches
* `git ls-remote <remote>` or `git remote show <remote>` lists all the references in the remote
    * branches
    * tags
    * etc?
* `<remote>/<reference>` refers to the remote reference, go figure
* `git clone -o <remote name>` will clone and name the remote instead of defaulting to _origin_
* `git fetch <remote>` grabs the remote info, not necessarily only the origin
* `git push <remote> <branch>`