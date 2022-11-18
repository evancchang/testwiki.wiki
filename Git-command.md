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

# skip SSL verification
`env GIT_SSL_NO_VERIFY=true git clone <url>`