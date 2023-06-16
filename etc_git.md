

### Clone Single Branch

```
git clone <origin-repo> --branch <origin-branch> --single-branch <sandbox-name>
```

### Orphan Branch

Note that using git switch --orphan <branch name> automatically removes ALL files from the working tree.

```
git switch --orphan
```

### Setup Upstream

- auto setup remote origin
- git config --global push.autoSetupRemote true
- git push --set-upstream origin nlp_gensim


# Routines

### Remove pycache

- https://stackoverflow.com/questions/28991015/python3-project-remove-pycache-folders-and-pyc-files
```
find . | grep -E "(/__pycache__$|\.pyc$|\.pyo$)" | xargs rm -rf
```