# Git Tutorial

- [an introduction to git](http://www.ekp.kit.edu/~zeise/git/git.pdf) by Manuel Zeise
- [octocat introduction](https://try.github.io/)

# Useful GitHub documentation

- [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [Markdown Live Preview](http://markdownlivepreview.com/)

# Forked Repositories

- [Pull/push changes from a forked repository](https://help.github.com/articles/fork-a-repo/):
```bash
git remote add upstream <https://github.com/...> # only once
git pull upstream <branch>
git push [origin <branch>]
```

- Pull/push tags from a forked repository:
```bash
git fetch --tags upstream <branch>
git push origin <tag>
```
# Tipps

Avoid GUI asking for username and password for commits/pulls: `git config --global core.askpass ""`
