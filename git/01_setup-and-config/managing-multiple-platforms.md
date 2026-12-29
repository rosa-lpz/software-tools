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
### We can now push to each platform independently:

```bash
git push github main
git push gitlab main
git push bitbucket main
```
### Pull content

```bash
git pull github main
git push gitlab main
git push bitbucket main
```

### Pull other branches

```bash
git pull github test
```



# References

* Medium
  * [Managing Multiple Git Platforms Like a Pro: Automating Pushes to GitHub and Bitbucket](https://medium.com/@Mimma/managing-multiple-git-platforms-like-a-pro-automating-pushes-to-github-and-bitbucket-c98b059d865d)
