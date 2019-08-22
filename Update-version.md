Idealy:
```
git remote add upstream https://github.com/DSpace/DSpace.git
git fetch upstream
git rebase dspace-5.10
```

about [rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
[get files](https://stackoverflow.com/questions/31443727/git-how-to-list-all-files-that-have-not-been-changed-since-a-certain-date)
```git checkout --ours```

```
find -maxdepth 1 ! -name zaloha ! -name DSpace ! -name . -exec rm -rfv {} \;
diff -rq -x .git DSpace/ zaloha/

```
