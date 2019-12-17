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