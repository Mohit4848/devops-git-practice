468  git
  469  git --version
  470  sudo apt-get update
  471  sudo apt-get update git
  472  sudo apt-get install git
  473  git --version
  474  cat function.sh
  475  Scat disk_check.sh
  476  cat disk_check.sh
  477  cat strict_demo.sh
  478  cat local_demo.sh
  479  cat system_info.sh
  480  git --version
  481  git config --global user.name "Mohit Chander"
  482  git config --global user.email "your-email@example.com"
  483  git config --global user.email "mohitchander888@gmail.com"
  484  git config --list
  485  mkdir devops-git-practice
  486  cd devops-git-practice
  487  git init
  488  ls
  489  git status
  490  ls -la
  491  touch git-commands.md
  494  git add git-commands.md
  495  git status
  496  git commit -m "Add git commands reference"
  497  git log
  498  git log --oneline
  499  git diff
git diff
git restore
git rm
git branch

git merge <branch>
git merge --no-ff <branch>
git merge --squash <branch>

## Rebase

git rebase main
git rebase -i HEAD~3

## Stash

git stash
git stash list
git stash apply
git stash pop

## Cherry Pick

git cherry-pick <hash>

## Reset

git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1

## Revert

git revert <commit>

## Reflog (Recovery)

git reflog

## GitHub CLI

gh auth login
gh auth status
gh repo create
gh repo list
gh repo view --web
gh issue create
gh issue list
gh pr create
gh pr list
gh pr merge
gh run list
gh api
