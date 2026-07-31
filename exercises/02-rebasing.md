# Exercise 2 — Rebasing

Assignment: <https://git-scm.com/book/en/v2/Git-Branching-Rebasing>

Every git command below appears in that chapter. Deviations, stated up front:
the chapter uses `master` (this repo uses `main`), and section 2.3 needs a
remote to exist before you can reproduce it — creating one is scaffolding the
chapter doesn't spell out, and it's marked as such.

---

## 2.1 — The Basic Rebase

Build the chapter's C1–C4 shape: two commits on `main`, then a branch
`experiment` with one commit on it, then another commit on `main` after the
branch point. So the two branches have diverged.

The chapter shows both ways of integrating. Do the rebase one:

```
git checkout experiment
git rebase main
```

Read git's output — it says it's *replaying* your work.

```
git checkout main
git merge experiment
```

**Predict before you run that merge:** fast-forward, or merge commit? Why?

```
git log --oneline
```

> The chapter's key sentence: rebase produces the same *end result* as merging,
> but a different history. Note that `experiment`'s commit has a different hash
> than before the rebase. The chapter explains why in the paragraph about
> replaying patches — it's a new commit, not a moved one.

---

## 2.2 — More Interesting Rebases

The chapter's `server` / `client` case. Build it: from `main`, branch `server`
and add two commits; from `server`, branch `client` and add two commits; then
go back to `main` and add one commit.

You want to ship `client`'s work without `server`'s.

```
git rebase --onto main server client
git checkout main
git merge client
git log --oneline
```

The chapter reads those three arguments as one sentence: *check out the `client`
branch, figure out the patches from the common ancestor of `client` and `server`,
then replay them onto `main`.*

Now ship `server` too, using the shorthand form:

```
git rebase main server
git checkout main
git merge server
git branch -d client
git branch -d server
```

> `git rebase <basebranch> <topicbranch>` checks out the topic branch for you.
> The chapter states this explicitly — note that it saves you a `checkout`.

---

## 2.3 — The Perils of Rebasing

The rule from the chapter, memorise it:

> **Do not rebase commits that exist outside your repository and that people
> may have based work on.**

The chapter tells this as a story with figures rather than commands, so to feel
it you need a remote. **Scaffolding — not from the chapter:** make a bare repo
and two clones of it, so one clone can play "you" and the other "your
collaborator".

Then reproduce the story:

1. In clone A, commit and push. In clone B, `git pull` so it has that work.
2. In clone B, commit on top of it — B's work is now *based on* A's commit.
3. In clone A, rewrite that already-pushed commit (`git commit --amend`) and
   force-push it.
4. In clone B:

```
git pull
git log --oneline
```

**Look at B's log.** The same change is in there twice under two different
hashes. That's the duplicate commit the chapter's final figure shows, and the
reason for the rule.

Now the chapter's escape hatch — *Rebase When You Rebase*:

```
git pull --rebase
```

or equivalently:

```
git fetch
git rebase <remote>/<branch>
```

> The chapter explains why this cleans up the duplicate: git computes a
> **patch-id** — a checksum of the change itself, not the commit — so it can
> recognise that your commit and the rewritten one are the same work, and skip it.

If you want that behaviour always:

```
git config --global pull.rebase true
```

---

## 2.4 — Rebase vs. Merge

No commands. Read the final section and write down, in your own words, the two
opposing views of what history *is* — a record of what happened, versus a story
of how the project was made. Then state the chapter's practical compromise in
one sentence.

---

## Done when you can answer, from the chapter alone

1. What does rebase actually do to your commits, and why do the hashes change?
2. What do the three arguments of `git rebase --onto A B C` mean?
3. What goes wrong for your collaborator when you rebase pushed commits?
4. What is a patch-id, and how does it let `git pull --rebase` fix the mess?
