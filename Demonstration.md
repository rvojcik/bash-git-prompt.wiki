## Basic prompt
![basic](http://www.vojcik.net/images/bash-git/basic.png)

Let's start from left, first is login & hostname combination followed by background processes counter and end with current directory.
Next line start with actual bash history position.

## Working with GIT
![git base](http://www.vojcik.net/images/bash-git/git-base.png)

When you enter some git repository, prompt give you some extra line with GIT information. Line starts with word **GIT** and actual branch name.

There are also some extra chars and numbers. They represent uncommited changes in your repository (like git status).

` M - modified files`

` A - added files`

` D - deleted files`

When you do some changes, prompt show you actual status of your git repository
### Add file to GIT
![git add file](http://www.vojcik.net/images/bash-git/git-add-file.png)

### Modify file managed by GIT
![git modify file](http://www.vojcik.net/images/bash-git/git-mod-file.png)

### Local repository vs remote
When you do some changes and commit them, your state is 1 commit ahead of remote. 
It is very useful to know how many commits you have unpushed.

![git 1 commit ahead master](http://www.vojcik.net/images/bash-git/git-1-ahead.png)

Another situation could be, you are working on your local repository and you do **git fetch** to get files from remote repository. Prompt show you how many commits you are behind of remote.

![git 1 commit behind](http://www.vojcik.net/images/bash-git/git-1-behind.png)

Small arrow show you commits flow and it's followed by number of commits

`->   you are ahead of remote`

`<-   you are behind of remote`

### Stashing 
Prompt support also stash signalization

![git stash](http://www.vojcik.net/images/bash-git/git-1-stash.png)

### Submodules
Simple submodule signalization. When entering some directory and ./.gitmodules file is present, prompt show you how many submodules are initialized.

![git submodule](http://www.vojcik.net/images/bash-git/git-submodule.png)

### Git Log
You should find many aliases configured in ~/.bash_aliases. Here you can see output of '''log''' and '''logd'''

![git log](http://www.vojcik.net/images/bash-git/git-log.png)
![git log2](http://www.vojcik.net/images/bash-git/git-logd.png)
