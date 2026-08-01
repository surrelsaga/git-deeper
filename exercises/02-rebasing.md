# Exercise 2 — Rebasing

Assignment: <https://git-scm.com/book/en/v2/Git-Branching-Rebasing>

Every git command here appears in that chapter. Deviations: the chapter's
`master` is a scratch branch here, and part 2.3 needs a remote you can
force-push to — see the note there.

Commit messages are named `C1`…`C9` to match the chapter's figures, and each
commit adds its own file so nothing ever conflicts. The **shape of the history**
is the thing to watch.

---

## 2.1 — The Basic Rebase

The chapter's first figure: the base branch has C1, C2, C3; `experiment`
branched at C2 and has C4.

```
git checkout main
git checkout -b ex2a
```

`ex2a` plays the chapter's `master`.

Create `c1.txt` containing `C1`:

```
git add c1.txt
git commit -m "C1"
```

Create `c2.txt` containing `C2`:

```
git add c2.txt
git commit -m "C2"
```

Branch off here — this is the fork point:

```
git checkout -b experiment
```

Create `c4.txt` containing `C4`:

```
git add c4.txt
git commit -m "C4"
```

Back to `ex2a` and move it forward, so the two diverge:

```
git checkout ex2a
```

Create `c3.txt` containing `C3`:

```
git add c3.txt
git commit -m "C3"
git log --graph --oneline ex2a experiment
```

You'll see the fork: C4 on one line of descent, C3 on the other, both from C2.
**Note C4's hash — you'll want it in a moment.**

Now rebase:

```
git checkout experiment
git rebase ex2a
git log --graph --oneline ex2a experiment
```

The fork is gone — `experiment` is now C1–C2–C3–C4 in a straight line, and
**C4 has a different hash than the one you noted.** It is not the same commit
moved. As the chapter explains, git took the *diff* C4 introduced, replayed it
on top of C3, and made a brand new commit. The old C4 still exists, unreferenced.

Finish the way the chapter does:

```
git checkout ex2a
git merge experiment
```

This says **`Fast-forward`** — after the rebase, `ex2a`'s commit is a direct
ancestor of `experiment`'s. That's the payoff: a linear history.

```
git log --graph --oneline ex2a
```

Clean up:

```
git checkout main
git branch -D ex2a experiment
```

---

## 2.2 — More Interesting Rebases (`--onto`)

The chapter's `server` / `client` case: `client` is built on top of `server`,
but only `client`'s work is ready to ship.

Target shape: base branch has C1, C2, then later C5, C6. `server` branched at C2
and has C3, C4. `client` branched off `server` at C3 and has C8, C9.

```
git checkout main
git checkout -b ex2b
```

Create `c1.txt` (`C1`) → `git add c1.txt` → `git commit -m "C1"`
Create `c2.txt` (`C2`) → `git add c2.txt` → `git commit -m "C2"`

```
git checkout -b server
```

Create `c3.txt` (`C3`) → `git add c3.txt` → `git commit -m "C3"`

Branch `client` off **now**, while `server` is still at C3:

```
git checkout -b client
```

Create `c8.txt` (`C8`) → `git add c8.txt` → `git commit -m "C8"`
Create `c9.txt` (`C9`) → `git add c9.txt` → `git commit -m "C9"`

Back to `server` and continue it:

```
git checkout server
```

Create `c4.txt` (`C4`) → `git add c4.txt` → `git commit -m "C4"`

And move the base branch forward:

```
git checkout ex2b
```

Create `c5.txt` (`C5`) → `git add c5.txt` → `git commit -m "C5"`
Create `c6.txt` (`C6`) → `git add c6.txt` → `git commit -m "C6"`

```
git log --graph --oneline ex2b server client
```

Three lines of descent — the same shape as the chapter's figure.

Ship `client` only:

```
git rebase --onto ex2b server client
git log --graph --oneline ex2b server client
```

C8 and C9 now sit on top of C6, and **C4 did not come along**. Read the three
arguments as the chapter does: *check out `client`, take the commits that are in
it but not in `server`, and replay them onto `ex2b`.*

```
git checkout ex2b
git merge client
```

Fast-forward again. Now bring `server` over too, with the shorthand form:

```
git rebase ex2b server
```

Note you did **not** need `git checkout server` first — given two arguments,
rebase checks out the topic branch for you.

```
git checkout ex2b
git merge server
git log --graph --oneline ex2b
git branch -d client
git branch -d server
```

One straight line, and those two branch labels are gone. The commits remain.

Clean up:

```
git checkout main
git branch -D ex2b
```

---

## 2.3 — The Perils of Rebasing

The rule from the chapter:

> **Do not rebase commits that exist outside your repository and that people
> may have based work on.**

Now cause the damage yourself so you know what it looks like.

**This one can't use a branch in this repo.** The whole point is force-pushing
over history a *second* person already pulled, so you need a remote and two
working copies — and you must not aim that at your real GitHub repo. So: one
throwaway directory, a bare repo standing in for GitHub, and two clones.

```
mkdir -p ~/git-lab/perils
cd ~/git-lab/perils
git init --bare central.git
git clone central.git you
cd you
```

The clone prints `warning: You appear to have cloned an empty repository` —
expected, there's nothing in it yet.

Create `c1.txt` containing `C1`:

```
git add c1.txt
git commit -m "C1"
git branch -M main
git push -u origin main
```

Create the teammate's clone, which now has C1:

```
cd ~/git-lab/perils
git clone central.git teammate
```

You push a second commit:

```
cd ~/git-lab/perils/you
```

Create `c2.txt` containing `C2`:

```
git add c2.txt
git commit -m "C2"
git push
```

The teammate pulls it and **builds on top of it**:

```
cd ~/git-lab/perils/teammate
git pull
```

Create `c3.txt` containing `C3`:

```
git add c3.txt
git commit -m "C3"
git log --oneline
```

Their C3's parent is your C2. That is the "based work on" in the rule.

Now break the rule — rewrite C2 after it has been pushed:

```
cd ~/git-lab/perils/you
git commit --amend -m "C2 (rewritten)"
git push --force
git log --oneline
```

Your history looks fine. The teammate pulls:

```
cd ~/git-lab/perils/teammate
git pull
git log --oneline --graph
```

(If git stops and says the branches have diverged and you must say how to
reconcile them, use `git pull --no-rebase` — you want the merge here, that's the
mess you're trying to see.)

**Look carefully.** Their history now contains **both** `C2` and
`C2 (rewritten)` — the same change, twice, under two hashes, joined by a merge
commit. That's the chapter's final figure, in a real repo you can poke at.
`git show` each of the two and confirm the diffs are identical.

### The fix — *Rebase When You Rebase*

Undo the teammate's bad merge and redo the integration with rebase instead:

```
git reset --hard HEAD~1
git log --oneline
```

They're back to C1–C2(old)–C3, before the pull.

```
git pull --rebase
git log --oneline --graph
```

Clean: `C1`, `C2 (rewritten)`, `C3`. The duplicate is gone.

Why, per the chapter: rebase had to replay both of the teammate's local commits
(old C2 and C3) onto the new remote history. It computes a **patch-id** for each
— a checksum of the change itself, not of the commit — sees that old C2's
patch-id matches `C2 (rewritten)`'s, and silently skips it. Only genuinely new
work gets replayed.

To make that the default for every pull:

```
git config --global pull.rebase true
```

Clean up when done: delete `~/git-lab/perils`.

---

## 2.4 — Rebase vs. Merge

No commands. Read the chapter's closing section and write two or three sentences
in your own words: history as a **record of what actually happened** versus
history as a **story of how the project was made**, and the practical rule the
chapter lands on.

---

## Self-reflection

1. Why did C4's hash change in 2.1, when its content didn't?
2. What do the three arguments of `git rebase --onto A B C` select?
3. What exactly did the teammate's log look like after the force-push, and why?
4. What is a patch-id, and how did it let `git pull --rebase` clean up the mess?
