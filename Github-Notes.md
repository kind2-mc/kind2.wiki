# Github Quick Start

## Install and Understand Git and Github

Read the [Github Bootcamp](https://help.github.com/categories/54/articles) articles on how to set up Git and how to fork a repository. 

Read [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/).

The remaining [Github Guides](https://guides.github.com/) are a useful source of more information.

## Fork, Clone and Branch

Fork the `master` branch of the repository [kind-mc/kind2](https://github.com/kind-mc/kind2.git) to get your own snapshot of the repository. You need to use the Github website for this. 

Clone the forked repository on your computer.

```
git clone git@github.com:<USERNAME>/kind2.git
```

Now create a branch with a sensible name for the feature you are working on. 

```
git checkout -b <feature>
```

Create a branch for each feature, you do not need to fork and clone each time. 

Do frequent commits with meaningful messages and push them to your Github repository for review. 

```
git commit -m "Concise summary of the changes"
```

When your feature is ready to be integrated, update your fork to pull in the changes that have been made meanwhile in the upstream repository. 

```
git fetch upstream
git merge upstream/master
```

Make sure everything still compiles, and test your changes. 

Open a pull request for your feature, you need to use the Github website for that.

Create another branch for the next feature, you may delete the branch once your pull request has been merged to the upstream repository.

# Testing and Merging Pull Requests

Checkout pull requests locally to test before merging, see https://help.github.com/articles/checking-out-pull-requests-locally.

## Configure the local repository

Edit `.git/config` and add the last line

```
[remote "origin"]
  url = git@github.com:<USERNAME>/<REPO_NAME>.git
  fetch = +refs/heads/*:refs/remotes/origin/*
  fetch = +refs/pull/*/head:refs/pull/origin/*
```

## Checkout pull requests 

Do `git checkout pull/origin/<n>` to checkout the pull request `<n>`. 