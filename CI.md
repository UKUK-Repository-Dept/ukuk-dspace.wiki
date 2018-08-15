## Setup
1) Fork this repo.
2) Clone your fork.
3) Add this repo as remote.
```
git remote add UKUK-Repository-Dept https://github.com/UKUK-Repository-Dept/ukuk-dspace
```


## Workflow
1) Developers issues are at [github](https://github.com/UKUK-Repository-Dept/ukuk-dspace/issues). Hi scale issues and helpdesk in [redmine](https://is.cuni.cz/redmine-isuk/projects/dspace-general).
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
7) Post your changes to `master`.
```
TODO THIS & ORIGIN UP TO DATE
git checkout master
git merge develop
```
8) DSpace is automaticly build on dodo. Changes are at production.
