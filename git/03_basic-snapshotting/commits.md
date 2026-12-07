# Git Commits

## Create a commit

```bash
# add file/folder
git commit -m "insert_comment"
```

## Remove a git commit that has not been pushed

### Remove a git commit that has not been pushed

I did a `git commit` but I have not pushed it to the repository yet. So when I do `git status`, I get '# Your branch is ahead of 'master' by 1 commit.

So if I want to roll back my top commit, can I just do:

```bash
 git reset --hard 6f1bfa856866809287a95d28a5f6f1a36d8a0201
 git reset --hard HEAD~1
```


### Reference

* https://stackoverflow.com/questions/1611215/remove-a-git-commit-which-has-not-been-pushed


## Changing a commit message

### Changing the most recent commit message (not pushed yet)

If the commit is local and not pushed, you can update its message using the following command. 

```bash
git commit --amend
git commit --amend -m "Your new commit message" # Example
```

- Opens the default text editor (e.g., Nano, Vim, VS Code) with the current commit message.
- Edit the message as required.
- Save the file and close the editor to apply the changes.

> ***\*Note:\**** Ensure that you don’t have any uncommitted changes staged, as they will also be included in the amended commit.





### Changing the most recent commit message that has already been pushed

If the commit is already pushed, you must force-push the amended commit, which rewrites remote history-use with caution.

- Amend the commit message locally as described above.
- Force push the amended commit to the remote branch using:

```bash
   git push <remote> <branch> --force
   git push <remote> <branch-name> --force-with-lease
```

> ***\*Note:\**** 
>
> - Replace '<remote>' with the remote repository name (e.g., 'origin') and '<branch>' with the branch name
> - Force-pushing rewrites the remote branch with your local state, which can cause data loss for collaborators who have already pulled the previous version of the commit.

#### Edit in Vim

Vim is a terminal-based text editor that comes preinstalled on macOS and almost all Linux distributions. Unlike other editors, Vim has several modes of operation, which can make saving and quitting unintuitive for new users.

To save a file and exit Vim, press `Esc`, type `:wq`, and press Enter. To quit without saving, use `:q!` instead. This guide explains how to save a file in Vim, quit the editor, and handle common situations like read-only files.



### References

* https://www.geeksforgeeks.org/git/how-to-change-commit-message-in-git/
* https://www.geeksforgeeks.org/git/how-to-change-a-git-commit-message-after-a-push/
* https://linuxize.com/post/how-to-save-file-in-vim-quit-editor/
* https://www.howtogeek.com/411210/how-to-exit-the-vi-or-vim-editor/
* https://gist.github.com/leskojanos/ca347fe7627bcd18c4bc4cb8719e70ec



## Display last git commit comment

```bash
git show
```

is fast and simple.

```bash
git log -1 --pretty=%B
```

https://stackoverflow.com/questions/7293008/display-last-git-commit-comment

## Commit History

### Viewing the commit history

#### Command line

```bash
git log
```


```bash
git log --pretty="%h - %s" --author='Junio C Hamano' --since="2008-10-01" \
   --before="2008-11-01" --no-merges -- t/
5610e3b - Fix testcase failure when extended attributes are in use
acd3b9e - Enhance hold_lock_file_for_{update,append}() API
f563754 - demonstrate breakage of detached checkout with symbolic link HEAD
d1a43f2 - reset --hard/read-tree --reset -u: remove unmerged new paths
51a94af - Fix "checkout --track -b newbranch" on detached HEAD
b0ad11e - pull: allow "git pull origin $something:$current_branch" into an unborn branch
```

#### GitHub

In your GitHub repository:

1. Open the repository.
2. Click on commits (above the file list).
3. Find the specific commit.
4. Copy its commit SHA (hash).

### Fetch an previous commit

**Fetch commit locally**

```bash
git fetch origin
```

**Checkout the old commit**

```bash
git checkout <commit-hash>
git switch - # to undo this operation
```

This puts your repository in a detached HEAD state. You're viewing the code exactly as it was at that commit.

If you want to create a new branch to retain commits you create, you may 
do so (now or later) by using -c with the switch command. Example: 

* git switch main
* git switch -c <new-branch-name> 

Or undo this operation with: 

* git switch -

**To restore that old version as a branch (optional)**

```bash
git checkout -b old-version <commit-hash>
git switch -c old-version <commit-hash>git/commits.md - Commit history - undo checkout

```

**To make the current branch match that old commit (optional)**

Warning: This changes the branch history.

```bash
git reset --hard <commit-hash>
```

GitHub to match (optinal):

```bash
git push --force-with-lease origin main
```



# References

* https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History
* https://www.ivanontiveros.com/git-cheat-sheet/
* https://stackoverflow.com/questions/1611215/remove-a-git-commit-which-has-not-been-pushed
* https://www.geeksforgeeks.org/git/how-to-change-commit-message-in-git/
* https://stackoverflow.com/questions/7293008/display-last-git-commit-comment