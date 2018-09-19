# Branches

## Branch basics
"Check out" a branch to work on it using ```git branch```:
```shell
$ git checkout control
Switched to branch 'control'
Your branch is up-to-date with 'origin/control'.
```

Make sure you're working on a branch that isn't protected (not ```master``` and ```dev```). If you've accidentally worked on one of those branches, ```git commit```, then check out another branch and merge in your local changes:
```shell
git add --all
git commit
git checkout control
git merge master
```

Once you've committed and pushed your changes to your team branch, issue a pull request. Click on the ```Pull requests``` tab of the repository page, and click the ```New Pull Request``` button. Then, select your branch (```control```, ```drive```, etc), and the destination branch (which should usually be ```dev```).

After your pull request is committed, it must be reviewed and approved before it can be merged. While anyone can review or approve a pull request, only repository administrators can make the final merge. Administrators should check that the code has been fully reviewed (preferably in part by themselves) before merging.

## master
- Protected
- Only push working and tested code to this repo
- Only admins can merge pull requests.
- Even admins cannot push directly

## dev
- Protected
- Only push working code to this repo (it's OK if there's non-critical bugs)
- Only admins can merge pull requests.
- Admins can push directly (please don't abuse this).

## scratch
- Not protected
- Do whatever you want
- People will probably hate you if you abuse this, but it's not a big deal
- Memes are allowed

## drive
- Drive team development branch
- Please don't commit to this branch if you're not in the drive team

## control
- Control team development branch
- Please don't commit to this branch if you're not in the control team
