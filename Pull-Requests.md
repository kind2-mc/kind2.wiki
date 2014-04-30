

Checkout pull requests locally to test before merging, see https://help.github.com/articles/checking-out-pull-requests-locally.

### Configure the local repository

Edit `.git/config` and add the last line

```
[remote "origin"]
  url = git@github.com:<USERNAME>/<REPO_NAME>.git
  fetch = +refs/heads/*:refs/remotes/origin/*
  fetch = +refs/pull/*/head:refs/pull/origin/*
```

### Checkout pull requests 

Do `git checkout pull/origin/<n>` to checkout the pull request `<n>`. 

