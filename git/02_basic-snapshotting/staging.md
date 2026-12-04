# Git Staging

## Staging files

### Staging a specific file

Snapshots the file in preparation for versioning

```bash
git add <filename>
```

### Staging all changes to files

```bash
git add -A #or
git add .
```

## Unstaging files

### Unstaging a specific file

```bash
git reset <file>
```

That will remove the file from the current index (the "about to be committed" list) without changing anything else.

### To unstage all files from the current change set:

```
git reset
```

