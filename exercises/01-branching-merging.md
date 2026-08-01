# Exercise 1 — Basic Branching and Merging

Assignment: <https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging>

Every git command here appears in that chapter. Two deviations: the chapter's
branch is `master` (we use a scratch branch, `ex1`), and where it says
`vim index.html` you use whatever editor you like.

---

## Setup

You're already in a repo — just work on a throwaway branch so `main` is never
touched:

```
git checkout main
git checkout -b ex1
```

`ex1` plays the role of the chapter's `master`. Everything below happens on it.
Delete it when you're done and the repo is back to normal.

At the repo root, create `index.html` with exactly this:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Site</title>
  </head>
  <body>
    <h1>My Site</h1>
    <p>Welcome to my site.</p>
  </body>
</html>
```

```
git add index.html
git commit -m "Add homepage"
```

Now add a Contact section and a Links section, so `index.html` reads exactly:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Site</title>
  </head>
  <body>
    <h1>My Site</h1>
    <p>Welcome to my site.</p>

    <h2>Contact</h2>
    <p>Email: contact@exmaple.com</p>

    <h2>Links</h2>
    <ul>
      <li><a href="/about">About</a></li>
      <li><a href="/blog">Blog</a></li>
      <li><a href="/projects">Projects</a></li>
    </ul>
  </body>
</html>
```

The `exmaple.com` typo is deliberate — it's the bug the hotfix fixes later.

```
git add index.html
git commit -m "Add contact and links sections"
```

You now have two commits on `ex1`, which is where the chapter's story starts.

---

## 1.1 — Branch off to work on issue 53

```
git checkout -b iss53
```

In `index.html`, add this line directly **above** the `</body>` line:

```html
    <footer>Footer goes here</footer>
```

```
git commit -a -m 'Create new footer [issue 53]'
```

`ex1` still points at "Add contact and links sections"; `iss53` points at your
new commit. Confirm:

```
git log --oneline
git log --oneline ex1
```

---

## 1.2 — The interruption, and a fast-forward merge

The urgent call comes in: that email address is broken in production.

```
git checkout ex1
```

**Open `index.html` now.** The `<footer>` line is gone. It hasn't been deleted —
`ex1` has no commit containing it, so git swapped your working directory to
match. That's the chapter's point about a branch being a pointer, and you just
watched it happen.

```
git checkout -b hotfix
```

Fix the typo — change line 11 to:

```html
    <p>Email: contact@example.com</p>
```

```
git commit -a -m 'Fix broken email address'
git checkout ex1
git merge hotfix
```

Git prints **`Fast-forward`**. Reason, in the chapter's words: the commit
`ex1` pointed to was a direct ancestor of the commit `hotfix` pointed to, so
git had nothing to combine — it just moved the `ex1` pointer forward.

```
git log --oneline
git branch -d hotfix
```

---

## 1.3 — Finish the issue, and a three-way merge

```
git checkout iss53
```

Your footer is back in `index.html` — but the email typo is back too, because
`iss53` branched before the hotfix existed.

Replace the footer line with the finished version:

```html
    <footer>&copy; 2026 My Site &mdash; <a href="/about">About</a></footer>
```

```
git commit -a -m 'Finish the new footer [issue 53]'
git checkout ex1
git merge iss53
```

This time git does **not** say `Fast-forward`. It names a merge strategy
(`ort` or `recursive`) and opens an editor for a merge commit message. Save and
close it.

The difference: `ex1` moved on (the hotfix) after `iss53` branched off, so
neither branch is an ancestor of the other. Git had to do the chapter's
three-way merge using **three** commits — the two branch tips plus their common
ancestor, "Add contact and links sections".

Look at the result:

```
git log --oneline
git log --graph --oneline
```

Open `index.html`: it has **both** the fixed email and the finished footer,
and you never merged those by hand.

```
git branch -d iss53
```

---

## 1.4 — Basic merge conflicts

A conflict needs both branches to change **the same lines of the same file**.

```
git checkout -b iss54
```

Change the welcome line (line 8) to:

```html
    <p>Welcome to my personal site.</p>
```

```
git commit -a -m 'Reword welcome line [issue 54]'
git checkout ex1
```

Now change that **same** line on `ex1`, differently:

```html
    <p>Welcome! Have a look around.</p>
```

```
git commit -a -m 'Reword welcome line on ex1'
git merge iss54
```

Git reports:

```
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

The merge has stopped, half-done.

```
git status
```

Read the `Unmerged paths` section — `index.html` is listed as `both modified`.

Open `index.html`. Line 8 has been replaced by:

```
<<<<<<< HEAD
    <p>Welcome! Have a look around.</p>
=======
    <p>Welcome to my personal site.</p>
>>>>>>> iss54
```

Everything above `=======` is the version in `HEAD` (your `ex1`), everything
below is the version from `iss54`. Git couldn't choose, so it handed you both.

Resolve it: replace that whole block — **all five lines, markers included** —
with the single line you want, for example:

```html
    <p>Welcome! Have a look around my personal site.</p>
```

```
git add index.html
git status
```

`index.html` has moved out of `Unmerged paths` and into `Changes to be
committed`. That is what `git add` means during a conflict: *this one is
settled*.

```
git commit
```

Git offers a prepared merge message listing the conflicted file in the
commented-out section. Save and close.

```
git log --graph --oneline
```

> Also in the chapter: `git mergetool` opens a graphical resolver instead of
> hand-editing. Worth running once to see what it offers.

## Cleanup

```
git checkout main
git branch -D ex1
```

---

## Self-reflection

1. What condition makes a merge a fast-forward, and which merge above met it?
fast-forward happens when the commit you're on is a direct ancestor of the commit you're merging in. In other words, the branch starts from the `HEAD` (head got no commit), we only do some stuffs with the branch then merge, the ancestor of those branch commits is where the branch starts => fast-forward
2. Which three commits did git use for the `iss53` merge, and where did the
   common ancestor come from?
- common ancestors, 2 latest snapshots of each branch
3. In a conflict block, which side is `HEAD` and which is the incoming branch?
HEAD is the branch currently in, incoming branch is the branch that changes the same line (conflict) with the `HEAD` branch
4. What does `git add` signify during a conflict?
- signal that the conflict is resolved
