# Exercise 3 — Reset Demystified

Assignment: <https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified>

Every command here appears in that chapter — including the inspection ones.
This is the chapter that teaches you `cat-file`, `ls-tree` and `ls-files`
specifically so you can watch the three trees move.

Uses `file.txt` exactly as the chapter does.

---

## Setup

This exercise runs `git reset --hard` a lot, so do it on a throwaway branch —
never on `main`:

```
git checkout main
git checkout -b ex3
```

`ex3` is what you'll be resetting. `main` is never touched.

At the repo root, create `file.txt` containing exactly one line:

```
v1
```

```
git add file.txt
git commit -m "v1"
```

Change `file.txt` to `v2`, then:

```
git add file.txt
git commit -m "v2"
```

Change `file.txt` to `v3`, then:

```
git add file.txt
git commit -m "v3"
git log --oneline
```

**Write down all three hashes now.** You'll reset back to the `v3` one
repeatedly, and to the `v1` one in part 3.3.

---

## 3.1 — Look at the three trees

| Tree | What it holds | How to see it |
|---|---|---|
| HEAD | last commit snapshot | `git cat-file -p HEAD` and `git ls-tree -r HEAD` |
| Index | the proposed next commit | `git ls-files -s` |
| Working directory | your editable files | open the file |

Run all four right now:

```
git cat-file -p HEAD
git ls-tree -r HEAD
git ls-files -s
git status
```

The repo already has other files (`README.md`, the exercises, the `test*.md`
files), so both listings are long. Add the filename to cut the noise —
`git ls-tree -r HEAD file.txt` and `git ls-files -s file.txt` — and do that
everywhere below.

`cat-file -p HEAD` prints the commit object — note the `tree` line at the top;
that hash is what `ls-tree -r HEAD` expands. Compare the blob hash in the
`ls-tree` output with the one in `ls-files -s`: **identical**. And `file.txt`
says `v3`. All three trees agree, which is why `git status` reports nothing.

Now watch them diverge one at a time. Change `file.txt` to `v4` and run:

```
git ls-tree -r HEAD
git ls-files -s
git status
```

HEAD and index still show the `v3` blob; only the working directory moved.
`git status` calls this "not staged for commit".

```
git add file.txt
git ls-tree -r HEAD
git ls-files -s
git status
```

The index blob hash just changed and now differs from HEAD's. `git status`
calls this "to be committed".

```
git commit -m "v4"
git ls-tree -r HEAD
git ls-files -s
git status
```

HEAD caught up. All three agree again. That's the chapter's whole workflow —
work moves left to right, one tree at a time.

Go back to a clean three-commit state before continuing:

```
git reset --hard <v3-hash>
```

---

## 3.2 — The role of reset, one step at a time

The chapter's model — reset does up to three steps, in this order:

1. **Move HEAD** (really: move the branch HEAD points at) — `--soft` stops here
2. **Make the index look like HEAD** — `--mixed`, the default, stops here
3. **Make the working directory look like the index** — `--hard` does this too

### `--soft` — step 1 only

```
git reset --soft HEAD~
git log --oneline
git ls-files -s
git status
```

`git log` lost the `v3` commit. But `ls-files -s` still holds `v3`'s blob and
`file.txt` still says `v3` — steps 2 and 3 never ran. `git status` shows
`v3`'s content staged and ready.

The commit is undone; the work is untouched. Re-commit it:

```
git commit -m "v3"
```

> The chapter's aside: `git reset --soft HEAD~` followed by `git commit` is
> exactly what `git commit --amend` does under the hood. You just did it by hand.

### `--mixed` — steps 1 and 2

```
git reset HEAD~
git log --oneline
git ls-files -s
git status
```

No flag means `--mixed`. The `v3` commit is gone from the log **and** the index
has been reset to HEAD's `v2` blob — but `file.txt` on disk still says `v3`.
`git status` now reports it as a modification *not staged*.

Restore:

```
git add file.txt
git commit -m "v3"
```

### `--hard` — all three steps

```
git reset --hard HEAD~
git log --oneline
git ls-files -s
```

Open `file.txt`: it says **`v2`**. Your `v3` content is gone from disk.

This is the chapter's warning made concrete: `--hard` is the only form of reset
that overwrites the working directory, so it's the only one that can destroy
work you hadn't committed.

Get `v3` back (it's still a commit, just unreferenced):

```
git reset --hard <v3-hash>
```

---

## 3.3 — Reset with a path

Change `file.txt` to `v5` and stage it:

```
git add file.txt
git ls-files -s
git status
```

Index holds `v5`, HEAD holds `v3`. Now:

```
git reset file.txt
git log --oneline
git ls-files -s
```

**HEAD did not move** — the log is unchanged. The index went back to `v3`'s
blob, and `file.txt` on disk still says `v5`. You unstaged it.

The chapter's explanation: a path makes reset **skip step 1 entirely**. It can't
move HEAD, because HEAD has to point at a whole snapshot, not one file. So all
it can do is copy that one file from a commit into the index. That is the entire
reason `git reset <file>` is the unstage command — it's shorthand for:

```
git reset --mixed HEAD file.txt
```

Now aim it at a different commit:

```
git reset <v1-hash> file.txt
git ls-files -s
git status
```

The index now holds `v1`'s blob while HEAD still holds `v3`'s, so `git status`
shows a *staged change that reverts the file to v1*. HEAD never moved.

Also try the interactive form the chapter mentions:

```
git reset --patch
```

Then clean up:

```
git checkout file.txt
git reset --hard <v3-hash>
```

---

## 3.4 — Squashing with reset

Reset's other use — not undoing, but combining. Make two commits that should
have been one:

Change `file.txt` to `v3 plus a bit`, then:

```
git commit -a -m "wip"
```

Change it to `v3 plus a bit more`, then:

```
git commit -a -m "wip 2"
git log --oneline
```

Now collapse both into one:

```
git reset --soft HEAD~2
git status
git commit -m "Add the bit"
git log --oneline
```

Two commits became one. And because `--soft` never ran steps 2 or 3, **no file
content changed at any point** — `file.txt` held its final content throughout.

---

## 3.5 — Reset vs. checkout

Make a second branch to aim at:

```
git checkout -b other
```

Change `file.txt` to `other branch content`, then:

```
git commit -a -m "other work"
git checkout ex3
git log --oneline --all
```

### What moves

```
git checkout other
git log --oneline
git branch
```

`git branch` shows the `*` moved to `other`. **HEAD** moved; both branch labels
still point where they did.

```
git checkout ex3
git reset --hard other
git branch
git log --oneline
```

The `*` is still on `ex3` — but `ex3` now points at `other`'s commit.
**The branch label moved**, not HEAD. That's the chapter's core distinction, and
it's why reset can strand commits and checkout can't.

Undo that:

```
git reset --hard <the hash ex3 was on>
```

### Which one is safe

Change `file.txt` to `uncommitted work` and **do not commit it**.

```
git checkout other
```

Git refuses, with `Your local changes to the following files would be
overwritten by checkout`. Checkout is **working-directory safe** — it checks
first.

```
git reset --hard other
```

No complaint. Open `file.txt`: your uncommitted line is gone. `reset --hard`
does not check.

### With paths

```
git checkout ex3
git checkout <v1-hash> file.txt
git ls-files -s
git status
```

Unlike `git reset <commit> file.txt`, this wrote `v1`'s content into the index
**and** onto disk. And unlike checkout-without-paths, it is **not**
working-directory safe — it overwrote the file without asking.

## Cleanup

```
git checkout main
git branch -D ex3 other
```

---

## Self-reflection

1. Name the three trees and the command that shows you each.
2. Which of the three steps does each of `--soft`, `--mixed`, `--hard` perform?
3. Why can reset not move HEAD when you give it a file path?
4. `git reset --hard <branch>` vs `git checkout <branch>` — what moves in each,
   and which one can lose uncommitted work?
