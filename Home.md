# Welcome to the gitflow-graph-2 wiki!

## Init git flow
```sh
git flow init --showcommands
```
donne
```sh
Which branch should be used for bringing forth production releases?
   - master
Branch name for production releases: [master]
git config gitflow.branch.master master
Branch name for "next release" development: [develop]
git config gitflow.branch.develop develop
git branch --no-track develop master
git checkout -q develop

How to name your supporting branch prefixes?
Feature branches? [feature/]
git config gitflow.prefix.feature feature/
Bugfix branches? [bugfix/]
git config gitflow.prefix.bugfix bugfix/
Release branches? [release/]
git config gitflow.prefix.release release/
Hotfix branches? [hotfix/]
git config gitflow.prefix.hotfix hotfix/
Support branches? [support/]
git config gitflow.prefix.support support/
Version tag prefix? []
git config gitflow.prefix.versiontag
Hooks and filters directory? [D:/1010 - Developpement/Git/gitflow-graph-2/.git/hooks]
git config gitflow.path.hooks D:/1010 - Developpement/Git/gitflow-graph-2/.git/hooks
```
et on a la config locale suivante :
```ini
[core]
	repositoryformatversion = 0
	filemode = false
	bare = false
	logallrefupdates = true
	symlinks = false
	ignorecase = true
[remote "origin"]
	url = https://github.com/bdelion/gitflow-graph-2.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
	remote = origin
	merge = refs/heads/master
[gitflow "branch"]
	master = master
	develop = develop
[gitflow "prefix"]
	feature = feature/
	bugfix = bugfix/
	release = release/
	hotfix = hotfix/
	support = support/
	versiontag = 
[gitflow "path"]
	hooks = D:/1010 - Developpement/Git/gitflow-graph-2/.git/hooks
```

## issue-001
### start
```sh
git flow feature start issue-001 --showcommands
```
donne :
```sh 
git config --local gitflow.branch.feature/issue-001.base develop
git checkout -b feature/issue-001 develop
Switched to a new branch 'feature/issue-001'

Summary of actions:
- A new branch 'feature/issue-001' was created, based on 'develop'
- You are now on branch 'feature/issue-001'

Now, start committing on your feature. When done, use:

     git flow feature finish issue-001
```
### publish
```sh
git flow feature publish --showcommands
```
donne :
```sh
git fetch -q origin
git push -u origin feature/issue-001:feature/issue-001
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (3/3), 312 bytes | 312.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
remote:
remote: Create a pull request for 'feature/issue-001' on GitHub by visiting:
remote:      https://github.com/bdelion/gitflow-graph-2/pull/new/feature/issue-001
remote:
To https://github.com/bdelion/gitflow-graph-2.git
 * [new branch]      feature/issue-001 -> feature/issue-001
Branch 'feature/issue-001' set up to track remote branch 'feature/issue-001' from 'origin'.
git fetch -q origin feature/issue-001
git checkout feature/issue-001
Already on 'feature/issue-001'
Your branch is up to date with 'origin/feature/issue-001'.

Summary of actions:
- The remote branch 'feature/issue-001' was created or updated
- The local branch 'feature/issue-001' was configured to track the remote branch
- You are now on branch 'feature/issue-001'
```
### finish
```sh
git flow feature finish --showcommands
```
donne :
```sh
git fetch -q origin feature/issue-001
git checkout develop
Switched to branch 'develop'
git merge --no-ff feature/issue-001
Merge made by the 'recursive' strategy.
 README.md | 4 ++++
 1 file changed, 4 insertions(+)
git push origin :feature/issue-001
To https://github.com/bdelion/gitflow-graph-2.git
 - [deleted]         feature/issue-001
git branch -d feature/issue-001
Deleted branch feature/issue-001 (was a4511fd).

Summary of actions:
- The feature branch 'feature/issue-001' was merged into 'develop'
- Feature branch 'feature/issue-001' has been locally deleted; it has been remotely deleted from 'origin'
- You are now on branch 'develop'
```
puis publication :
```sh
git push origin develop
```

## release 1.0.0
### start
```sh
git flow release start 1.0.0 --showcommands
```
donne
```sh
git config --local gitflow.branch.release/1.0.0.base develop
git checkout -b release/1.0.0 develop
Switched to a new branch 'release/1.0.0'

Summary of actions:
- A new branch 'release/1.0.0' was created, based on 'develop'
- You are now on branch 'release/1.0.0'

Follow-up actions:
- Bump the version number now!
- Start committing last-minute fixes in preparing your release
- When done, run:

     git flow release finish '1.0.0'
```
### publish
```sh
git flow release publish --showcommands
```
donne
```sh
git fetch -q origin
git push -u origin release/1.0.0:release/1.0.0
Total 0 (delta 0), reused 0 (delta 0)
remote:
remote: Create a pull request for 'release/1.0.0' on GitHub by visiting:
remote:      https://github.com/bdelion/gitflow-graph-2/pull/new/release/1.0.0
remote:
To https://github.com/bdelion/gitflow-graph-2.git
 * [new branch]      release/1.0.0 -> release/1.0.0
Branch 'release/1.0.0' set up to track remote branch 'release/1.0.0' from 'origin'.
git fetch -q origin release/1.0.0
git checkout release/1.0.0
Already on 'release/1.0.0'
Your branch is up to date with 'origin/release/1.0.0'.

Summary of actions:
- The remote branch 'release/1.0.0' was created or updated
- The local branch 'release/1.0.0' was configured to track the remote branch
- You are now on branch 'release/1.0.0'
```
### finish
```sh
git flow release finish 1.0.0
```
donne
```sh
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
Merge made by the 'recursive' strategy.
 README.md | 6 ++++++
 1 file changed, 6 insertions(+)
Already on 'master'
Your branch is ahead of 'origin/master' by 7 commits.
  (use "git push" to publish your local commits)
hint: Waiting for your editor to close the file...
Switched to branch 'develop'
Already up to date!
Merge made by the 'recursive' strategy.
To https://github.com/bdelion/gitflow-graph-2.git
 - [deleted]         release/1.0.0
Deleted branch release/1.0.0 (was a2d9668).

Summary of actions:
- Release branch 'release/1.0.0' has been merged into 'master'
- The release was tagged '1.0.0'
- Release tag '1.0.0' has been back-merged into 'develop'
- Release branch 'release/1.0.0' has been locally deleted; it has been remotely deleted from 'origin'
- You are now on branch 'develop'
```
puis publication :
```sh
git push origin develop
git checkout master
git push origin master
git push --tags
```