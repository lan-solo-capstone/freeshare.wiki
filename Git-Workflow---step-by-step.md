Proper Git Hygiene/Git Workflow to Follow:

0) Before you create a branch, make sure you have the latest changes

    "git checkout main"

    "git pull"

1) Create local branch to start working on -> "git checkout -b newBranchName"

2) Stage changes, commit, and push to LOCAL branch -> "git add . , git commit -m ‘ ', git push origin newBranchName"

**THEN, EITHER:**

3) Switch to existing local branch and merge -> "git checkout newBranchName"
4) Merge -> "git merge main newBranchName"

**OR, IF YOU HAVE NO OLD CHANGES:**

3) Create and switch to brand new branch -> "git checkout -b newerThanNewBranchName"
4) No merging necessary for new branch
DONE!
5) Happy coding! :)