# Sync local repo with upstream
1. git checkout <branch name>
2. git fetch upstream
3. git rebase upstream/<branch name>

# Cherry-pick
1. git remote add upstream <upstream url>
2. git remote set-url --push upstream no_push
3. git fetch upstream
4. git checkout -b <branch name> upstream/master
5. git cherry-pick <full SHA code>
6. git push --set-upstream origin <branch name>

# submit PR workflow
1. git pull
2. git checkout -b evan_dev
3. git add .
4. git commit
5. git push origin $(git branch --show-current)
6. Create PR
7. After PR merged, switch back to main
$ git checkout main
8. git branch -D evan_dev

# skip SSL verification
`env GIT_SSL_NO_VERIFY=true git clone <url>`

# git config setup
1. check user name
$ git config --global user.name

2. set user name to user123
$ git config --global user.name "user123"

3. check email
$ git config --global user.email

4. set email to example@email.com
$ git config --global user.email "example@email.com"