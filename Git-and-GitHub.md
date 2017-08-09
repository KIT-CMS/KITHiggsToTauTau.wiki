# Git Tutorial

- [an introduction to git](http://www.ekp.kit.edu/~zeise/git/git.pdf) by Manuel Zeise
- [octocat introduction](https://try.github.io/)

# Useful GitHub documentation

- [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [Markdown Live Preview](http://markdownlivepreview.com/)

# Basics

Replace `<...>` according to your needs. `[...]` indicates optional arguments.

## Clone (check out) an existing repository
```bash
git clone <URL> [<local path>] [-b <branch>]
```

## Pull changes from the remote server
```
git pull [origin <branch>] # does not work in several CMSSW releases after cmsenv
git fetch origin && git merge origin/<branch>
git pull --rebase [origin <branch>]
```

## Commit changes to the remote server
```bash
git add -p # add changes hunk by hunk to the staging area
git status && git add <file> # add files that are not yet known to git or not covered by the command above
git commit -m "<message>" # the message should help to identify the commit and its purpose even after years
git push [origin <branch>]
----
git reset <file> # to undo "git add" before commit
```

## Stashes
```bash
git stash [-p] # put local changes aside on a stash
git stash pop # get back these changes
git stash drop # drop changes without applying them locally
```
## Merge conflicts
```bash
git mergetool --tool meld
(export PATH=/usr/bin/:$PATH && git mergetool --tool meld) # CMSSW version due to problems with meld
```
If a merge conflict appears during `git stash pop` you need to do
```bash
git reset HEAD
git stash drop
```
after resolving them. Use `gitk --all` to make sure that you do not loose uncommitted code.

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

# Get back a dropped stash

In case you dropped a stash (or a commit?) by mistake and want to get it back, first do
```bash```
git fsck --no-reflog | awk '/dangling commit/ {print $3}'
```
This will print you some hashes most probably including the hash of your stash. Look at them with
```bash
git show <hash>
```
and apply the stash with
```bash
git stash apply <hash>
```
Taken from [stackoverflow](http://stackoverflow.com/a/91795).

# Partially revert a commit

```bash
git stash
git revert <commit> --no-commit
git reset HEAD
git add <files/patches to be reverted>
git commit -m <message>
git stash && git stash drop
git stash pop
```

Taken from [stackoverflow](http://stackoverflow.com/a/5669428).

# Tipps

* Avoid GUI asking for username and password for commits/pulls: `git config --global core.askpass ""`
* It can be convenient to let git cache the passwords for you. You can enable this feature via `git config --global credential.helper cache""`
* If you have a local commit and pushing it fails because there have been developments on the remote, pull with the rebase option to avoid unnecessary merge commits:

```bash
git pull --rebase
```
* Windows popping up to ask for username and passwort after git push/pull can be avoided and replaced by a bash prompt. `unset SSH_ASKPASS""`

* If only some of the commits in the development branch are useful, just cherry-pick them to another branch:
```bash
git checkout master
git cherry-pick 1c8ac576fadc49
git push
```
* Make sure to be on the newest commit possible when creating a new branch
* Use gitk or a comparable tool to have a graphical representation
* `git rebase""` can not be used if the branch has already been commited – better do not use it at all but `git pull --rebase""` all the time
* resolve merge conflicts with `git mergetool –tool=meld""`
  * Mind that this only works in a window without CMSSW. The Version in the middle is the result of your merge efforts. Save it and commit the changes, then your merge is successful
* See interactively what you are commiting:  <verbatim>git add -p</verbatim>
* Use local commits in branches you will not push. This is useful e.g. for setting of local paths
* The stashing procedure is very useful. The related commands are.
```bash
git stash
git stash pop
git stash drop
```
to remove uncommited changes, get them back or completely forget them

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
