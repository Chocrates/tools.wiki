# 10 - Git Internals
## 1 - Plumbing and Porcelain
* Files and folders we care about:  
    * `HEAD`   
    * `index`  
    * `objects`  
    * `refs`  
## 2 - Git Objects  
### 1 - Objects
* Git is a content-addressable filesystem 
* Key-value store  
* Any type of file can be inserted  
* `git hash-object` can add the file to the db  
* `git cat-file` can display the data  

### 2 - Tree Objects  
* Tree objects contain a list of sub objects and their names  
* Can be used to store commit info as well as directory structure and file name  
* Even be used for just a single file  
* `git cat-file -p master^{tree}`  shows the master tree for the HEAD commit 

### 3 - Commit Objects 
* `git commit-tree` adds your tree to the index  
* Commit objects specify the top level tree for the snapshot, the parent commits, the author and commiter information, a blank line, finally the commit message  

### 4 - Object Storage
* Objects have a header with the size of the content and then the content  
* And SHA1 is deterministically generated from the data and the header 
* Finally the blob is compressed with zlib  

## 3 - Git References  
### References  
* Git stores references to SHA1's in the refs folder  
* `git update-ref` can change references  
* A branch is a simple reference  

### The HEAD  
* Head is a symbolic link to a branch  
* If you are in a the "detached head" state then it will actually have data in it  

### Tags 
* Simple tags are a dumb ref to a tree 
* Annotated tags contain commit like data and a reference to the commit object that is tagged
* Technically you can tag any object
    * Public keys for instance can be stored and tagged  

### Remotes 
* Stored in the refs subdirectory 
* refer to the remote you have saved  

## 4 - Packfiles  
### 1 - Packfiles  
* `git gc` will force packing files  
* Git can look at blobs that have similar patterns and store one copy and the deltas  

## 5 - The Refspec
### 1 - Refspec 
* Tells git how to track the remote  
* Format is `(+?)<source location>:<destination location>`  
    * `+refs/heads/*:refs/remotes/origin/*` as a default example for origin  
* You can use the refspec to delete stuff on origin if you want, by leaving off the source

## 6 - Transfer Protocols  
### 1 - Dumb Protocol 
* Used by a clone without auth 
* Uses the `info/refs` file which is created with the `post-receive` hook  
* 