
### Orphan Branch

```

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