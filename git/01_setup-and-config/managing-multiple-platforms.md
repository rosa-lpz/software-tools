# Managing Multiple Git Platforms
* [Configure multiple Git remotes - Option 1](#configure-multiple-git-remotes-option-1)
* [Configure multiple Git remotes - Option 2](#configure-multiple-git-remotes-option-2)

## Configure multiple Git remotes Option 1

### Clone Github repository

```bash
git clone <repository-http-url>
git clone https://github.com/rosa-lpz/chemistry.git # example
```

### Configure multiple Git remotes

```bash
git init

# Add GitHub
git remote add github https://github.com/user/project.git
git remote add github https://github.com/rosa-lpz/chemistry.git # example
# Add GitLab
git remote add gitlab https://gitlab.com/user/project.git
git remote add gitlab https://gitlab.com/rosa-lpz/chemistry.git # example

# Add Bitbucket
git remote add bitbucket https://bitbucket.org/user/project.git
git remote add bitbucket https://github.com/rosa-lpz/chemistry.git # example
```



### Check your remotes

```bash
git remote -v
```

### We can now push to each platform independently:

```bash
git push github main
git push gitlab main
git push bitbucket main
```

### Change branches

```bash
git checkout github/main
git checkout gitlab/main
```


## Configure multiple Git remotes Option 2

### Create a new project

* Create a new folder
* Create a new project inside the folder

```bash
git init
```

###  Change default branch to "main"

```bash
git config --global init.defaultBranch main
```

### Configure multiple Git remotes

```bash
# Add GitHub
git remote add github https://github.com/user/project.git

# Add GitLab
git remote add gitlab https://gitlab.com/user/project.git

# Add Bitbucket
git remote add bitbucket https://bitbucket.org/user/project.git
```

### Check your remotes

```bash
git remote -v
```

### Pull content 
If there is content in the principal repository, pull it and then push it to the secondary repository.
#### main branch
```bash
git pull github main
git pull gitlab main
git pull bitbucket main
```

####  Other branches

```bash
git pull github test
```

### Fetch other branches
```bash
git fetch github
git fetch gitlab
git fetch bitbucket
```

### Push to each platform independently

```bash
git push github main
git push gitlab main
git push bitbucket main
```

### Set local branches (main, test) to track main repository
```bash
git branch --set-upstream-to=github/main main
```
### Workflow
```bash
git add .
git commit -m "Update project"

# Push to primary
git push github main

# Synchronize mirrors
git push gitlab main
git push bitbucket main
```

### Workflow - simplify with one command
```bash
git config --global alias.pushall '!git push github main && git push gitlab main'
```

### Important: Protect your repositories

| Setting          | GitHub    | GitLab    | BitBucket |
| ---------------- | --------- | --------- | --------- |
| Main branch      | Protected | Protected | Protected |
| Direct web edits | Avoid     | Avoid     | Avoid     |
| Development      | Yes       | No        | No        |
| Source of truth  | Yes       | No        | No        |
| Synchronization  | Push      | Push      | Push      |

One important detail: Don't use `git push --mirror` for this workflow unless you explicitly want to synchronize all refs and delete remote refs that don't exist locally. For a normal project mirror, pushing `main` is safer.

My recommendation is to maintain this simple rule:

Develop locally → Push to GitHub → Push to GitLab.

### Working with `test` branch  

To create a new branch based on `main` that tracks its changes, use:

#### Update your local main

```bash
git switch main
git pull github main
```

#### Create the new branch

For example, create a branch named `development`:

```bash
git switch -c test
```

#### Push it to GitHub and configure tracking

```bash
git push -u github test
```

#### Push the same branch to GitLab

```bash
git push -u gitlab test
```

#### Important: How tracking works

Your new `development` branch starts from `main`, but it does not automatically track future changes in `main`.

To incorporate future changes from `main`:

```bash
git switch test
git fetch github
git merge github/main
```

Or, if you prefer a linear history:

```bash
git rebase github/main
```

#### Your branch structure

```text
main
  |
  ├── commit A
  ├── commit B
  |
  └── test
        ├── commit C
        └── commit D
```

Recommendation: Use `test` for ongoing work and `main` as your stable branch. Regularly merge or rebase `github/main` into `test` to keep it updated.

#### Set local branches (test) to track main repository
```bash
git branch --set-upstream-to=github/test test
```

### Workflow - simplify with one command
```bash
git config --global alias.pushalltest '!git push github test && git push gitlab test'
```

## Errors
### You have divergent branches and need to specify how to reconcile them.
```bash
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint:
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint:
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
```
#### Option 1. Rebase (recommended for a clean history)
```bash
git pull --rebase
```
This replays your local commits on top of the remote branch.

#### Option 2. Merge (preserves both histories)
```bash
git pull --no-rebase
```
This combines the branches and may create a merge commit.

#### Option 3. Fast-forward only
```bash
git pull --ff-only
```
This only works if your local branch has no commits that aren't already on the remote.

# References

* Medium
  * [Managing Multiple Git Platforms Like a Pro: Automating Pushes to GitHub and Bitbucket](https://medium.com/@Mimma/managing-multiple-git-platforms-like-a-pro-automating-pushes-to-github-and-bitbucket-c98b059d865d)
 
* Git Documentation
  * https://git-scm.com/docs/git-rebase
  * https://git-scm.com/docs/git-push
 
* Videos
  * [Merge conflicts]: (https://youtu.be/DloR0BOGNU0)
  * [Git Rebase Interactive :: A Practical Example](https://youtu.be/tukOm3Afd8s)
