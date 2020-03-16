```
git clone git@github.com:golang/go.git
cd go
git checkout -b merge 8bbfc51d9ac9ce9472e126cc3654c9a45eceb236
git filter-branch -f --prune-empty --subdirectory-filter src/archive/zip master
git filter-branch -f --prune-empty --subdirectory-filter src/archive/zip merge
curl -s https://gist.githubusercontent.com/jccr/e908d99e82731f29b748afec6f12132e/raw/84e23dc89fb8d9474c4a95e5e9b8f3cc8627de4e/0001-archive-zip-experimental-append-feature.patch 2>/dev/null | git am
git rebase master
git remote add jccr git@github.com:jccr/zipa.git
git push -u jccr merge:master
```

Patch Gist: https://gist.github.com/jccr/e908d99e82731f29b748afec6f12132e

Reference: https://github.com/rsc/zipmerge