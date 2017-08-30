# GIT
## when getting the error: Permission denied (publickey)
    eval $(ssh-agent -s)
    ssh-add ~/.ssh/github_rsa
    ssh git@github.com