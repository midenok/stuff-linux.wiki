```basic
git config --global credential.helper cache
git config --global credential.helper "cache --timeout=3600"
```

When HTTPS asks for password replace it with SSH:  
`git remote set-url origin git@github.com:username/repo.git` (from [here](http://stackoverflow.com/questions/6565357/git-push-requires-username-and-password))

Create branch tracking remote:  
`git checkout -b local_branch remotes/origin/remote_branch`

[Cheat sheet](http://byte.kde.org/~zrusin/git/git-cheat-sheet-medium.png)  
[Tour](http://cworth.org/hgbook-git/tour/)  
[Git doesn't store file timestamps](http://stackoverflow.com/questions/1964470/whats-the-equivalent-of-use-commit-times-for-git/5531813#5531813)