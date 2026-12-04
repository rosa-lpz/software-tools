# Git Init

git-init - Create an empty Git repository or reinitialize an existing one

## **Syntax**

```bash
# Initialize a new repo in the current folder
git init [-q | --quiet] [--bare] [--template=<template-directory>]
	 [--separate-git-dir <git-dir>] [--object-format=<format>]
	 [--ref-format=<format>]
	 [-b <branch-name> | --initial-branch=<branch-name>]
	 [--shared[=<permissions>]] [<directory>]
```



## **Description**

This command creates an empty Git repository - basically a `.git` directory with subdirectories for `objects`, `refs/heads`, `refs/tags`, and template files.  An initial branch without any commits will be created (see the `--initial-branch` option below for its name).

If the `GIT_DIR` environment variable is set then it specifies a path to use instead of `./.git` for the base of the repository.

If the object storage directory is specified via the `GIT_OBJECT_DIRECTORY` environment variable then the sha1 directories are created underneath; otherwise, the default `$GIT_DIR/objects` directory is used.

Running `git` `init` in an existing repository is safe. It will not overwrite things that are already there. The primary reason for rerunning `git` `init` is to pick up newly added templates (or to move the repository to another place if `--separate-git-dir` is given).

## Options

### -b < branch-name >

```bash
-b <branch-name>
`--initial-branch=`*<branch-name>* 
```

Use *< branch-name >* for the initial branch in the newly created repository.  If not specified, fall back to the default name (currently `master`, but this will change to `main` when Git 3.0 is released). The default name can be customized via the `init.defaultBranch` configuration variable.

### Change default branch to "main"

```bash
git config --global init.defaultBranch main
```



# Adding remote repository

To add a new remote, use the `git remote add` command on the terminal, in the directory your repository is stored at.

The `git remote add` command takes two arguments:

- A remote name, for example, `origin`
- A remote URL, for example, `https://github.com/OWNER/REPOSITORY.git`

For example:

```bash
$ git remote add origin https://github.com/OWNER/REPOSITORY.git
# Set a new remote

$ git remote -v
# Verify new remote
> origin  https://github.com/OWNER/REPOSITORY.git (fetch)
> origin  https://github.com/OWNER/REPOSITORY.git (push)
```

https://docs.github.com/en/get-started/git-basics/managing-remote-repositories

# References

* https://git-scm.com/docs/git-init
* https://git-scm.com/docs/git-init.html#_configuration
* https://docs.github.com/en/get-started/git-basics/managing-remote-repositories