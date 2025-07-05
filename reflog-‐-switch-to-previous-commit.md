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
