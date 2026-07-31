# Exercise 1 — Basic Branching and Merging

Assignment: <https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging>

Every command below appears in that chapter. Two deviations, both stated where
they occur: the chapter's branch is `master` (this repo uses `main`), and the
chapter says `vim index.html` where you should just use your own editor.

Setup — the chapter assumes a repo with some commits on `main` already:

```
git init
```
Create `index.html`, then `git add index.html`, then `git commit -m "..."`.
Do that a couple of times so you have history to branch from.

---

## 1.1 — Branch, then get interrupted

Follow the chapter's story exactly, in order.

```
git checkout -b iss53
```

Edit `index.html`, then:

```
git commit -a -m 'Create new footer [issue 53]'
```

Now the emergency call comes in. Before you type anything:

**Predict:** you have uncommitted-to-`main` work on `iss53`. What does
`git checkout main` do to `index.html` in your working directory?

```
git checkout main
git checkout -b hotfix
```

Edit `index.html`, then:

```
git commit -a -m 'Fix broken email address'
git checkout main
git merge hotfix
```

**Read git's output on that merge.** It says `Fast-forward`. Write down why —
the chapter explains it in one sentence about the commit `main` pointed to.

```
git branch -d hotfix
```

---

## 1.2 — Finish the issue, then merge

```
git checkout iss53
```

Edit `index.html`, then:

```
git commit -a -m 'Finish the new footer [issue 53]'
git checkout main
git merge iss53
```

**Predict before running it:** will this one say `Fast-forward` too?

Git's output is different — it mentions a *recursive* (or *ort*) strategy and
creates a merge commit. The chapter names the three commits involved: the two
branch tips and their common ancestor.

```
git log --oneline
git branch -d iss53
```

> Question to answer from the chapter: why was the hotfix merge a fast-forward
> and this one wasn't? Both were `git merge <branch>` from `main`.

---

## 1.3 — Basic merge conflicts

The chapter's conflict case: both branches change **the same part of the same
file**. Set that up — branch off `main`, change one line in `index.html`,
commit; go back to `main`, change *that same line* differently, commit.

```
git merge iss53
```

Git reports `Automatic merge failed; fix conflicts and then commit the result.`

```
git status
```

Read the `Unmerged paths` section. Then open `index.html` — the chapter shows
exactly what the `<<<<<<<`, `=======`, `>>>>>>>` markers mean: everything above
`=======` is the version in `HEAD`, everything below is the version from the
branch you're merging in.

Resolve it by editing the file and **deleting all three marker lines**. Then:

```
git add index.html
git status
```

`git status` now shows the paths as resolved. Finish:

```
git commit
```

Read the default merge commit message git offers you in the editor — it lists
the conflicted files in the commented section.

> Optional, also in the chapter: `git mergetool` launches a graphical resolver
> instead of hand-editing. Run it once to see what it offers.

---

## Done when you can answer, from the chapter alone

1. What condition makes a merge a fast-forward?
2. Which three commits does git use for a non-fast-forward merge?
3. What is the difference between the two halves of a conflict marker block?
4. What does `git add` mean during a conflict?
