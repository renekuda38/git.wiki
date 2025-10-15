## Initial and status commands - create git repo and push / pull files
### `git init`
- initializing your folder / project with git
- make a git repo from your local directory
- it creates a hidden directory `.git`, where all configurations and data are saved
### `git add <file>` (opposite - `git reset <file>`)
- what you want to save (add to branch, stage the file)
- most of the time command `git add .` is used - **dot (`.`)** means all files inside the directory
- stores info about what will go into commit -> the files are staged (saved in staging area)
- same can be done with + and - symbols on left panel -> source control -> changes in VS Code
### `git reset <file>` (opposite - `git add <file>`)
- remove files from staging area and move it to working area
### Visual representation of data flow between local and remote repo
<img src="https://github.com/user-attachments/assets/01c19d4b-882e-4ab7-9363-6b2eb6527055" alt="Popis obrázku" width="500" height="400">

### `git commit -m <message>`
- actually commits (saves) the changes
- switch `-m` used to type descriptive message about what have happened since last commit
### `git commit -am "<message>"`
- add and commit in one command, BUT - the files have to be already tracked -> via `git add`
- so it did not work with completely new files
### `git commit --amend`
- the changes will go to previous commit - editing commit (after commit do -> `git push origin main -f`)
### `git push --set-upstream origin feature` or `git push -u origin feature`
- set upstream for branch you switched to (working on _feature_ instead of _main_)
- [or when you initially creating the repo and want to push it for the first time to GitHub](https://github.com/renekuda38/git/wiki/Git-and-GitHub#creating-git-repo-locally-and-pushing-it-to-github)
- tracking relationship is set between local and remote branch (upstream) branch
- **if you set the upstream (`-u`), you can use only `git push / pull`**
   - if you don't set the upstream, you need to specify it always `git push origin main`
### `git push origin <branch-name>` 
- push changes to GitHub for the desired branch
### `git pull origin <branch-name>` 
- pull changes from GitHub from desired change
### `origin`
- it's alias for remote repositary **(if you use GitHub, then origin is GitHub)**
- you can name it how you want, but it's convention to name it _origin_
### `git status` 
- check status of changes
### `git pull` / `git push`
- once you have upstream set, you can use these to pull / push the data 
### `git pull` = `git fetch` + `git merge`
- [check it visually](https://github.com/renekuda38/git/wiki/Basic-Usage-of-Git#visual-representation-of-data-flow-between-local-and-remote-repo)
- `git fetch` downloads latest changes to `.git` folder, they're not visible on current branch
### `git clone <repo>`
- create a NEW FOLDER within local folder
  - LOCAL_FOLDER -> REMOTE_FOLDER -> FILE_1, FILE_2, FILE_3, FILE_4
- use `git clone <repo> .` - dot in the end to copy all files to local folder
  - LOCAL_FOLDER -> FILE_1, FILE_2, FILE_3, FILE_4
### `git log --all --graph`
- log of all your saved changes
- `--all` - shows all branches, not only one you are currently on
- `--graph` - shows branches visually
### `git rm -rf .git`
- remove git / uninitialised git
## Switching branches
### `git checkout -b <branch>` or `git switch -c <branch>`
- create a new branch and switch to it immediately
### `git checkout <branch>` or `git switch <branch>`
- switch to the desired branch
- [the difference between branch, switch and checkout](https://github.com/renekuda38/git/wiki/branch-vs-switch-vs-checkout)
## Merging branches
### `git merge feature`
- if working on feature branch and then you want to save the changes you made to main
- once you merge and you do not need feature branch anymore, you can deleted it:
  - locally: `git branch -d feature`
  - GitHub: `git push origin --delete feature`
## Revert to older branch
### `git revert <commit hash>`
- it create the new commit that will revert / undo the changes made in provided commit
- you did the thing, and then you will undo the thing by `git revert`
- if you have commits A B C D on your branch, and you `git revert B` (eg. you add line "Hello World" in B):
  - it means the state of the repo will be as it would be without B (line "Hello World" will be deleted)
  - new commits: A <del>B</del> C D E -> E is automatically created after `git revert`
### `git reset --hard <commit hash>` - locally
- it will make exactly that chosen commit hash the latest commit in git branch (only this and older will be visible, newer are deleted)
- it will not create any new commits - same older commit become active again
- `git reset --hard`
  - deletes everything
  - changes and commits created after chosen commit are lost
- `git reset --soft`
  - puts the changes to the staging area (`git add` zone)
- `git reset --mixed` = `git reset` 
  - puts the changes to working directory (unstaged)
- you need to run `git push --force origin master` to push the new state of branch to GitHub
### `git checkout <hash of branch from git log cmd>`
- go back to desired commit
- you get to detached HEAD mode
  - you are not on any branch, you are only looking to that commit
  - it does not edit the history or add new commit
- you can create a new branch after you go back to older commit - that branch will be starting from that commit
  ``` bash
  A -- B -- B1       (new-branch)
       \
        C -- D    
  ```
## HEAD and main (master)
### HEAD
- pointer to current commit or branch
- if you change the branch the HEAD goes with you
- if you are in **detached HEAD** mode - HEAD is pointing directly on that commit not on branch
``` bash
commit 735548fae66bf9471e6cdcf898f0a45c7e924a39 (HEAD -> master, new-feature)
Merge: 9be23ea 6bd4d22
Author: Simon Bao <simon@supersimple.dev>
Date:   Sat Jun 5 10:57:05 2021 +0800

    Merge conflict resolved
```
  - in code above, we're on `master` branch, if we're on `new-feature` then: `(HEAD -> new-feature, master)`
### main (master) - local
- name of branch
- it points to the latest commit - when you do new, it will move to new
### origin/main - remote
- name of remote repo / branch (github)
## Other
### `git stash`
- it stashes what you have currently saved locally:
  - in working directory (before `git add`)
  - in staging area (after `git add`)
  - it DOES NOT save what is committed already
- you can do `stash` and then `reset --hard` and `stash pop`
- it's same cmd as `git stash push`
  - this command allows adding options to it -> `git stash push -m "log form fix in progress"`
- **`git stash apply`** - apply last or chosen stash from the list but **does not remove** it from stash list
- **`git stash pop`** - apply last or chosen stash from the list and **remove** it from stash list
### `git config --global credential.helper store`
- save credentials
- you type this command and after it when you will be prompted for credentials to eg. GitHub only for that one time
### `git config --global credential.username "renekuda38"`
- specify username
### `git config --global alias.cm "commit -m"` -> `git cm`
- creates alias
### Naming conventions while creating branch
- `feature/login`
- `bug/order_form`
### `git checkout -- .`
- undo changes that was done in working area
- it will put the modified files in working area in a state that they were in last commit
### `git remote -v`
- remote repos list
``` bash
renemartin@Renes-Mac-mini ~/test/test  $ git remote -v
origin	https://github.com/renekuda38/test.git (fetch)
origin	https://github.com/renekuda38/test.git (push)
```
- `(fetch)`: where changes are downloaded from (`git pull`, `git fetch`).
- `(push)`: where changes are uploaded to (`git push`).
### `git remote remove <repo>`
- to remove a remote repo, eg. origin

