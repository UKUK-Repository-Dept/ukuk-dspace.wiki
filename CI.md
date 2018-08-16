## Setup
1) Fork this repo.
2) Clone your fork.
3) Add this repo as remote.
```
git remote add UKUK-Repository-Dept git@github.com:UKUK-Repository-Dept/ukuk-dspace.git
```


## Workflow
Check your status any time possible:
```
git log --abbrev-commit --pretty=oneline
```
[github graph](https://github.com/UKUK-Repository-Dept/ukuk-dspace/network)
1) Developers issues are at [github](https://github.com/UKUK-Repository-Dept/ukuk-dspace/issues). Hi scale issues and helpdesk in [redmine](https://is.cuni.cz/redmine-isuk/projects/dspace-general).
2) Your develop branch should be up to date.
```
git checkout develop
git rebase UKUK-Repository-Dept/develop
git push
```
2) Create branch in your own fork an prepare commits. 
```
git checkout -b feature/[name]
... make the feature and commit
git push --set-upstream origin feature/[name]
```
3) Select `compare & pull request` in your github repo page. Use defalout branch `develop`.
4) Ask for review if change is not trivial.
5) In this repo accept pull request. This in possible only if all travis test pass.
6) DSpace is automaticly build on gull. Test that everything works.
7) Post your changes to `master`. [Detailed instruction](https://github.com/geodynamics/specfem3d/wiki/Merging-Development-Branches-into-Master)
```
git checkout --track UKUK-Repository-Dept/master
git merge UKUK-Repository-Dept/develop
git push UKUK-Repository-Dept master
```
8) DSpace is automaticly build on dodo. Changes are at production.
