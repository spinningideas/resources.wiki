Below are various resources related to gitflow

# High Level Approaches

- https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
- https://support.gitkraken.com/git-workflows-and-extensions/git-flow/
- https://leanpub.com/git-flow/read
- https://dev.to/heratpatel/git-flow-a-successful-git-branching-model-1j6f

# Feature Branches

 - https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow

## Steps

1. Pull down the project with git. then add remote with our repository on github with command git remote add origin <repo_github> where <repo_github> is your project repository on github.

```
git remote add origin git@github.com:klogic/git-release.git
git push origin master
```

2. Create Develop branch
```
git checkout -b develop
```

3. Create feature branch
```
git checkout -b "feature/your-feature"
```

4. After finish feature. we need to push to feature branch
```
git push origin feature/your-feature
```

5. Create pull request (PR) on github which will enable review and merge to development branch. See steps here: https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request

6. After your feature branch is merged to develop branch then you can delete branch on remote repository and local repository once you are sure you no longer need it.

```
git push origin feature/your-feature --delete // delete remote branch
git branch -D feature/your-feature // delete local branch
```