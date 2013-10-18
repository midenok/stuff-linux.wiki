```basic
git config --global credential.helper cache
git config --global credential.helper "cache --timeout=3600"
```

When HTTPS asks for password replace it with SSH:  
`git remote set-url origin git@github.com:username/repo.git` (from [here](http://stackoverflow.com/questions/6565357/git-push-requires-username-and-password))

[Cheat sheet](http://byte.kde.org/~zrusin/git/git-cheat-sheet-medium.png)  
[Tour](http://cworth.org/hgbook-git/tour/)
