# Git, a deeper look — notes

Practice repo for [The Odin Project: Git — a deeper look](https://www.theodinproject.com/lessons/javascript-a-deeper-look-at-git).

Hands-on drills for the three assignment chapters live in [`exercises/`](exercises/).

## Mental model

A commit = snapshot + parent pointer. A branch = a movable label pointing at one commit. `HEAD` = the label pointing at where you are now.
Three places a change can live: **working directory** → **staging area (index)** → **repository (commits)**.

## Commands

### `git commit --amend`
Replaces the last commit with a new one (new hash) built from what's currently staged.
```bash
touch test5.md && git add test5.md
git commit --amend                       # test5.md now lives inside the previous commit
git commit --amend -m "Better message"   # message-only fix
```
Why: forgot a file, or the message was wrong. Behind the scenes it's not an edit — the old commit is orphaned and a new one takes its place. So **never amend a commit you already pushed** to a shared branch; other people's history no longer matches yours.

### `git rebase -i HEAD~n`
Rewrites the last `n` commits one at a time. You get an editor listing them oldest-first, and you swap `pick` for what you want:
- `reword` — change the message
- `squash` / `fixup` — fold into the commit above (fixup drops its message)
- `edit` — stop there so you can amend
- `drop` / delete the line — remove it

```bash
git rebase -i HEAD~4          # here: the 4 "Create file" commits
```
Behind the scenes git rewinds to the base commit, then replays each commit forward as a *new* commit. Everything from that point on gets new hashes. Same rule: only rewrite history that hasn't been shared.

If a replay hits a conflict: fix the files, `git add`, then `git rebase --continue` (or `git rebase --abort` to bail out entirely).

### `git reset`
Moves the branch label backwards. What happens to the changes depends on the flag:

| Flag | Commits | Staging | Files on disk |
|---|---|---|---|
| `--soft` | undone | kept staged | kept |
| `--mixed` (default) | undone | unstaged | kept |
| `--hard` | undone | discarded | **discarded** |

```bash
git reset --soft HEAD~1       # undo the commit, keep the work ready to re-commit
git reset --hard HEAD~1       # undo the commit and throw the work away
```
Why: the commit itself was a mistake, not just its message. `--hard` is the only genuinely destructive one — uncommitted work is gone.

### `git revert`
```bash
git revert f1c4c23
```
Makes a **new** commit that undoes an old one. History stays intact, so this is the safe undo for anything already pushed. Reset rewrites the past; revert admits it.

### Pushing rewritten history
```bash
git push --force-with-lease
```
After amend/rebase/reset your history diverged from the remote, so a normal push is rejected. `--force-with-lease` refuses if someone else pushed in the meantime — plain `--force` would silently overwrite them.

## The one rule

Rewrite freely on your own local branch. Once it's shared, use `revert`.

## Safety net

```bash
git reflog                    # every position HEAD has held, ~90 days
git reset --hard HEAD@{3}     # jump back to before you broke things
```
Commits aren't deleted immediately, just unreferenced. Reflog is how you find them again.
