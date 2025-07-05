## Issue: Accidentally rename the branch
### What happened? 
I've accidentally renamed the _feature_ branch to _main_ (master).
``` bash
$ git checkout -b feature # created new branch
$ git branch 
* feature
  main
$ git branch -M main # rename of feature branch to main
$ git branch        
* main # only this renamed branch will last, old main is deleted

```
## Fix
### Rebuild repos manually or fix via this solution:
``` bash
$ git branch state-now
$ git reflog
ab3f9a8 (HEAD -> main, origin/main, origin/HEAD, feature-temp) HEAD@{0}: Branch: renamed refs/heads/feature to refs/heads/main
ab3f9a8 (HEAD -> main, origin/main, origin/HEAD, feature-temp) HEAD@{2}: checkout: moving from main to feature
ab3f9a8 (HEAD -> main, origin/main, origin/HEAD, feature-temp) HEAD@{3}: commit: edited anakin
3a636aa HEAD@{4}: reset: moving to HEAD
3a636aa HEAD@{5}: clone: from https://github.com/renekuda38/test.git
$ git checkout HEAD@{3}
```