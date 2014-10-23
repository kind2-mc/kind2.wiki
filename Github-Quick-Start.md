# Install and Understand Git and Github

Read the [Github Bootcamp](https://help.github.com/categories/54/articles) articles on how to set up Git and how to fork a repository. 

Read [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/) for a basic introduction to the forking workflow. 

The remaining [Github Guides](https://guides.github.com/) are a useful source of more information.

We are using the [Git Flow Model](http://nvie.com/posts/a-successful-git-branching-model/) for releases. You don't need to have a deep understanding of it, since you will not be preparing releases. As explained below, this means you will create pull requests to the `develop` branch.

# Fork, Clone and Branch

Fork the `develop` branch (which is the default branch) of the repository [kind2-mc/kind2](https://github.com/kind2-mc/kind2.git) to get your own snapshot of the repository. You need to use the Github website for this. 

Clone the forked repository on your computer.

```
git clone git@github.com:USERNAME/kind2.git
```

You will want to have your repository configured with the Kind 2 repository as additional remote to update your sources. First do `git remote -v` to see the current configured remote repository for your fork. You should see this output

```
origin  git@github.com:USERNAME/kind2.git
origin  git@github.com:USERNAME/kind2.git
```

Now execute the following command to add the Kind 2 repository as `upstream`:

```
git remote add upstream https://github.com/kind2-mc/kind2.git
```

Finally, execute `git remote -v` again and you should see the following output:

```
origin    git@github.com:USERNAME/kind2.git (fetch)
origin    git@github.com:USERNAME/kind2.git (push)
upstream  https://github.com/kind2-mc/kind2.git (fetch)
upstream  https://github.com/kind2-mc/kind2.git (push)
```

Now create a branch with a sensible name for the feature you are working on, and push that branch to your remote repository on Github.

```
git checkout -b FEATURE
git push -u origin FEATURE
```

Create a branch for each feature, you do not need to fork and clone each time. 

Do frequent commits with meaningful messages and push them to your Github repository for review. 

```
git commit -m "Concise summary of the changes"
```

When your feature is ready to be integrated, update your fork to pull in the changes that have been made meanwhile in the upstream repository. 

```
git fetch upstream
git merge upstream/develop
```

Make sure everything still compiles, and test your changes. 

Open a pull request to the `develop` branch for your feature, you need to use the Github website for that.

Create another branch for the next feature, you may delete the branch once your pull request has been merged to the upstream repository.

# Test and Merge Pull Requests

Checkout pull requests locally to test before merging, see https://help.github.com/articles/checking-out-pull-requests-locally.

## Configure the local repository

Edit `.git/config` and add the last line

```
[remote "upstream"]
  url = git@github.com:kind2-mc/kind2.git
  fetch = +refs/heads/*:refs/remotes/upstream/*
  fetch = +refs/pull/*/head:refs/pull/upstream/*
```

## Checkout pull requests 

Do `git checkout pull/upstream/<n>` to checkout the pull request `<n>`. 

# Releases and Git Flow

In the Git Flow, there are two branches with an infinite lifetime: `master` and `develop`. Each commit to `master` is a new release and has an associated tag. The `develop` branch evolves towards the next release. Developers create branches for new features from the `develop` branch and merge the completed features into it through pull requests. 

When preparing a release, a branch `release-x.y.z` is branched off `develop`, and only bugfixes are merged into it. The `release-x.y.z` branch is ultimately merged into `master` and tagged with `x.y.z`.

It may be useful to note that the Git Flow model uses `hotfix-X` branches that are created from `master` and merged back there to fix critical bugs after a release. 

See the [Git Flow Model Documentation](http://nvie.com/posts/a-successful-git-branching-model/).