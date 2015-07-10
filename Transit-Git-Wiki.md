This wiki contains some basic steps to follow if you want to make contributions to the Transit Git repository.

### Table of Contents:
* [Work in branches](#work-in-branches)
* [Editing code](#editing-code)
* [Rebase](#rebase)
* [Commit history](#commit-history)
* [Diff](#diff)

### Work in branches: 
When editing the code, do not directly work in the Default branch (master).  Rather create a new branch with the checkout git command.  For example, create a branch named 'develop':

```shell
git clone --recursive https://github.com/exosports/transit transit/
cd transit
git checkout -b develop
```
Edit the code, and commit your changes (See [Editing code](editing-code)).  
Now push your edits back into Github:
```shell
git push origin develop
```
Once you are ready to merge your branch into the master, browse into the repo's [webpage](https://github.com/exosports/transit), click the [branches](https://github.com/exosports/transit/branches) button, and then click the 'New pull request' button.  Do not merge unless you are [Patricio](https://github.com/pcubillos/), [Jasmina](https://github.com/dzesmin), or [Joe](https://github.com/joeharr4); or unless you have explicit approval from them to merge.

### Editing code:
Once you are done with you changes and you checked that Transit runs, use the status git command to see the edited files:
```shell
git status
```
or with the -uno argument to see just the files that belong to the repo:
```shell
git status -uno
```
Add the files that you want to update in the branch:
```shell
git add README.md
```
Please, never do:
```shell
git add -a
```
Because the chances are that you will add a bunch of files that you didn't want to add to the repo.  Then when another user finds out, which will make him somewhat mad.  If you need to add a large number of files, you can add all of them in a single step, e.g,:
```shell
git add README.md transit/src/transit.c transit/src/tau.c 
```
Run status again, just to make sure you are adding the files you really want to add:
```shell
git status -uno
```
Now you are ready to commit, use the -m argument to include a descriptive message of your changes, e.g.:
```shell
git commit -m"Added John Doe to the Team Members list in the README.md."
```
You can include hyperlinks to specific commits by specifying the commit checksum ID:
```shell
git commit -m"Fixed the bug that John Doe introduced in 62db43d."
```
or even, you can close issues by including the issue ID, e.g.:
```shell
git commit -m"Added John Doe to the Team Members list in the README.md. Resolves #1."
```

### Rebase:
What if the Default branch added new commits while you were working on your branch?  No problems, remase let's you incorporate those changes into you branch, so you can keep developing.  First make sure that you pulled the most current master code to your working directory:
```shell
git checkout master
git pull origin master
```
Then you can rebase master into your develop branch:
```shell
git checkout develop
git rebase master develop
git push origin develop -f
```
Now, keep working.

### Commit history:
To display the commit history, run the log command:
```shell
git log
```

### Diff:
Show the files changed between two commits (e.g. between commits 8bf81be1 and 2f911e6f):
```shell
git diff --name-only 8bf81be1 2f911e6f
```
