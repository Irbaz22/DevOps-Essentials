# Session 2 Assignment: Git and GitHub Project

**Status:** Complete
**Course:** CloudThat DevOps Essentials (Module 2: Source Control)
**Practice guide:** freeCodeCamp, "What is Git and how to use it"
**Repo:** https://github.com/Irbaz22/Git-demo

## Task
Create a local repository, commit changes, branch and merge, then connect it to GitHub and push.

## What I did

### Part A: Git-demo (first push)
1. Committed `demo.txt` and `NOTES.md` changes.
2. Committed `demo.txt` on a `test` branch, switched to `main`, and merged `test` (fast-forward).
3. Set the remote to `https://github.com/Irbaz22/Git-demo.git`.
4. Pushed `main` with `git push -u origin main` (23 objects, new branch on GitHub).
5. Added a third line to `demo.txt`, committed it, and pushed (`512710a..61fb478`).

### Part B: git-p1 (15-minute project)
1. Ran `git init` and created `notes.txt`.
2. Committed it as "add first notes" (`a3be7f7`).
3. Created a `dev` branch, added `commands.txt`, and committed it as "branch 2" (`802f0cb`).
4. Merged `dev` into `main` (fast-forward).
5. Added the `origin` remote and pushed. GitHub rejected the push, so I ran `git pull --rebase origin main` and pushed again (`61fb478..7f9a605`).

## Commands used
| Purpose | Commands |
| --- | --- |
| Start and check | `git init`, `git status`, `git diff`, `git log`, `git log --oneline`, `git branch -vv` |
| Save work | `git add`, `git commit -m` |
| Branches | `git branch <name>`, `git checkout`, `git switch`, `git merge` |
| Remote | `git remote add origin`, `git remote set-url origin`, `git remote -v`, `git push -u origin main` |
| Sync | `git pull --rebase origin main` |

## Issues I hit and how I fixed them

| # | What happened | Cause | Fix | Lesson |
| --- | --- | --- | --- | --- |
| 1 | `fatal: invalid reference: master`, and `pathspec 'master' did not match` | My branch is `main`, not `master` (I also typed `masterr`) | `git checkout main` | Run `git branch` to see the real name. |
| 2 | A commit opened the message editor, and its instruction text ended up in commit `e6dc4f1` | I ran `git commit` without `-m` and saved the editor text | Used `-m` from then on | Always use `-m`. The old message remains in history. |
| 3 | `error: remote origin already exists.` | I ran `git remote add` twice | `git remote set-url origin <url>`, then `git remote -v` | Use `set-url` to change a remote. |
| 4 | `error: src refspec master does not match any` | I pushed `master`, but my branch is `main` | `git push -u origin main` | Push the branch shown by `git branch`. |
| 5 | `git sta` and `git add stat` failed | Typos | `git status` | Read the command before Enter. |
| 6 | In git-p1, `git commit` said "nothing added to commit but untracked files present" (twice) | I ran `git status git add notes.txt` on one line, so nothing was staged | `git add .`, then `git commit` worked | Untracked files need `git add` before a commit. |
| 7 | `git merge dev` said "Already up to date." | `commands.txt` was created but not committed on `dev` | Committed it on `dev`, then merged (fast-forward) | A merge only moves commits. Commit first. |
| 8 | `error: unknown switch 'm'` on `git add . git commit -m "a"` | Two commands on one line, so `-m` went to `git add` | Ran them on separate lines | One command per line, or join with `&&`. |
| 9 | `git remote addd` gave "unknown subcommand", and `git push` gave `'origin' does not appear to be a git repository` | A typo, and git-p1 had no remote (`git remote -v` was empty) | `git remote add origin <url>` | Run `git remote -v` before a push. |
| 10 | `! [rejected] main -> main (fetch first)` | The remote already had commits (my first push) that git-p1 did not have | `git pull --rebase origin main`, then `git push -u origin main` | Pull before you push to a repo that already has history. |
| 11 | `fatal: couldn't find remote ref master` | I pulled `master`, but the remote branch is `main` | Pulled `main` | Name the branch that exists on the remote. |
| 12 | `bash: $'\302\224git': command not found` | A stray character came in with the pasted command | Retyped the command | Check pasted commands. |
| 13 | First push showed "please complete authentication in your browser" | GitHub does not accept account passwords | Signed in through the browser | Use browser sign-in or a token. |

## What I learned
- `git status` before each commit shows exactly what will be saved.
- Branch and remote names must match exactly (`main` vs `master`, `origin`).
- A rejected push means GitHub has commits I don't have. Pull first, then push.
- Creating a repo inside another repo mixes histories. Start new projects in a clean folder.

## Evidence
- `git log --oneline` in git-p1: `7f9a605 (HEAD -> main, origin/main) branch 2`, then `f006c01 add first notes`.
- `git branch -vv`: `main 7f9a605 [origin/main]`, `dev 802f0cb`.
