# Git Tutorial

- [an introduction to git](http://www.ekp.kit.edu/~zeise/git/git.pdf) by Manuel Zeise
- [octocat introduction](https://try.github.io/)

# Useful GitHub documentation

- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)
- [Markdown Live Preview](http://markdownlivepreview.com/)

# Fork Repositories and Create Pull Requests

- [Pull changes from a forked repository](https://help.github.com/articles/fork-a-repo/):
```bash
git remote add upstream <https://github.com/...> # only once
git pull upstream <branch>
git push [origin <branch>]
```

# Tipps

Avoid GUI asking for username and password for commits/pulls: `git config --global core.askpass ""`