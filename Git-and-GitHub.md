## Creating git repo locally and pushing it to GitHub
``` bash
mkdir testDir; cd testDir
touch queries.sql
git init
git add queries.sql
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/renekuda38/<repository-name>.git
git push -u origin main
```
### Github Login Prompt after `git push -u origin main`
Username for 'https://github.com': renekuda38
Password for 'https://renekuda38@github.com': <generate a token from https://github.com/settings/tokens>
## Having repository on GitHub and want to pull it locally
