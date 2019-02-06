## Developer setup
1) Fork this repo.
2) Clone your fork.
3) Add this repo as remote.
```
git remote add UKUK-Repository-Dept git@github.com:UKUK-Repository-Dept/ukuk-dspace.git
```


## Developer workflow

Check your git graph at [github](https://github.com/UKUK-Repository-Dept/ukuk-dspace/network) or localy:
```
git log --abbrev-commit --pretty=oneline
```


1) Developers issues are at [github](https://github.com/UKUK-Repository-Dept/ukuk-dspace/issues). Hi-scale issues and helpdesk in [redmine](https://is.cuni.cz/redmine-isuk/projects/dspace-general).
2) Your develop branch should be up to date.
```
git checkout develop
git fetch UKUK-Repository-Dept
git rebase UKUK-Repository-Dept/develop
git push
```
3) [optional] Create branch.
```
git checkout -b feature/[name]
```
4) Create branch in your own fork an prepare commits. 
5) Push `git push` commit. 
5) Select "compare & pull request" in your github repo page.
6) [Optional] Ask for review.
7) In `UKUK-Repository-Dept/ukuk-dspace` repo accept pull request. This is possible only if all travis tests pass.
8) Gull server automaticaly run `build.sh`. Test that everything works.

## Maintainer workflow

1) Create separate dir for main repo. eg. `mkdir maintainer && cd maintainer`
2) Clone this repo
```
git clone git@github.com:UKUK-Repository-Dept/ukuk-dspace.git
cd ukuk-dspace/
``` 

## Maintainer workflow

[Detailed instruction](https://github.com/geodynamics/specfem3d/wiki/Merging-Development-Branches-into-Master)

1) Check that ewerything is commited and ready:
```
git status 
git checkout master
git pull
```
2) Merge develop to master
```
git merge develop
git push
```
3) Run `./build.sh` on dodo.
