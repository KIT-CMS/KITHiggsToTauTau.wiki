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

If you have a local commit and pushing it fails because there have been developments on the remote, pull with the rebase option to avoid unnecessary merge commits:

```bash
git pull --rebase
```

# Collaboration Guidelines

The following points summarizes everything that concerns the collaboration on the analysis framework itself as well as the derived analyses.

Every analysis group member is reachable on the mailing list kit-higgs@lists.kit.edu.

## Shared Ressources

All shared resources (configurations, weight files, etc) should be uploaded in the corresponding repositories.

## Git branching model
The principle is, that each development should be finished with care and if possible checked by someone else. Each commit on the master branch should be compiling and bugs are fixed as soon as they pop up.

## Advantages
* Overview: A feature branch provides a better overview since developments are compact in one place compared to a svn-like structure
* Collaboration: In feature branches, you can do commits of things that do not yet work or even compile. That way, you can ask someone for help
* Encapsulation: While working on a feature branch, you have stable conditions and are not effected by changes from others – on the other hand, you can not break anything in the master

## Workflow
### Workflow for new features:
* Create a feature branch and push your commits there
* Merge the master branch in your feature branch frequently to avoid severe merge conflicts
* If you think the feature is ready, write a mail to the kit-higgs list (and eventually Artus if it is involved) with a short explanation what the feature does and how to use it
* Either anyone on the mailing list will pick this up and get in contact with you within 24 hours or you can feel free to merge the feature on your own
* Present the new feature in the Wednesday meeting, including a quick tutorial

### Workflow for bugfixes:
* Just commit them to the master branch
* If the bug has caused bad results, inform the mailing list

### Workflow for fundamental changes is like the workflow for new features, but:
* inform the mailinglist before you start working on it and ask for feedback
* inform the mailinglist once you are ready and merge the master in your branch to solve merge conflicts. Ask the other who has been working on the master for help.
* Present in the Wednesday meeting
* If no one complains after an adequate time, merge your feature into the master
