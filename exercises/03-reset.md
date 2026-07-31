# Exercise 3 — Reset Demystified

Assignment: <https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified>

Every command below appears in that chapter, including the inspection ones —
this chapter is the one that teaches you `cat-file`, `ls-tree` and `ls-files`
precisely so you can watch the three trees change.

---

## 3.1 — See the three trees

The chapter's three trees:

| Tree | What it is |
|---|---|
| HEAD | last commit snapshot, parent of the next commit |
| Index | proposed next commit |
| Working Directory | sandbox |

Learn to read all three. In a fresh directory:

```
git init
```

Create `file.txt` containing `v1`, then:

```
git add file.txt
git commit -m "v1"
```

Now inspect each tree with the chapter's own commands:

```
git cat-file -p HEAD
git ls-tree -r HEAD
git ls-files -s
git status
```

> `cat-file -p HEAD` shows the commit object and the tree it points at.
> `ls-tree -r HEAD` expands that tree — that's the HEAD tree.
> `ls-files -s` is the index. `git status` compares all three for you.

Change `file.txt` to `v2` and run those four commands again **after each** of:
editing the file, `git add file.txt`, `git commit -m "v2"`. Watch which tree
changes at each step. Then do it once more with `v3` so you have three commits.

---

## 3.2 — The Role of Reset

The chapter's model: reset does up to three steps in order.

1. Move HEAD (the branch HEAD points to) — `--soft` stops here
2. Make the index look like HEAD — `--mixed`, the default, stops here
3. Make the working directory look like the index — `--hard` does this too

Test each stopping point. Before running each one, **predict** what
`git ls-files -s`, `git ls-tree -r HEAD` and the contents of `file.txt` will be.
Return to `v3` between runs.

```
git reset --soft HEAD~
```
Check all three trees. Then, still with the change staged:
```
git commit
```
> The chapter points out this pair is what `git commit --amend` does. Confirm
> that `git reset --soft HEAD~` followed by `git commit` gives you the same
> thing as amending.

```
git reset HEAD~
```
(no flag — this is `--mixed`.) Check all three trees. Which one differs from
the `--soft` result?

```
git reset --hard HEAD~
```
Check all three. The chapter flags this as **the only form of reset that can
lose work** — it overwrites the working directory without checking.

---

## 3.3 — Reset With a Path

Change `file.txt` and stage it. Then:

```
git reset file.txt
```

**Predict first:** did HEAD move? Did the working directory change?

The chapter states this is shorthand for:

```
git reset --mixed HEAD file.txt
```

A path makes reset **skip step 1 entirely** — it can't move HEAD, because HEAD
has to point at a whole tree, not one file. So it only copies that file from the
given commit into the index. That's the entire reason `git reset <file>` is the
unstage command.

Now with a different commit:

```
git reset <hash-of-v1> file.txt
```

Check `git ls-files -s` and `git status`. The index now holds `v1`'s version
while HEAD still holds `v3`'s — so `git status` shows it as staged.

Also try the chapter's interactive form:

```
git reset --patch
```

---

## 3.4 — Squashing

The chapter's use of reset that isn't about undoing. Make two commits that
should really have been one, then:

```
git reset --soft HEAD~2
git commit
```

Check `git log --oneline`. Two commits became one, and — because `--soft` never
touched the index or working directory — no file content changed at all.

---

## 3.5 — Check It Out

The chapter's comparison. With a second branch existing:

```
git checkout <branch>
git reset --hard <branch>
```

**Two differences, both in the chapter:**

- `checkout` moves **HEAD itself** to point at a different branch.
  `reset --hard` moves **the branch that HEAD points to**.
- `checkout` is **working-directory safe** — it checks for unmerged changes and
  refuses rather than clobbering. `reset --hard` doesn't check.

Prove the second one: make an uncommitted change to a file, then try
`git checkout <branch>` and read the refusal. Then try `git reset --hard <branch>`
and watch the change vanish.

And with paths:

```
git checkout <commit> file.txt
```

The chapter's note: like `git reset <commit> file.txt` but it updates the
working directory too, and *unlike* checkout-without-paths it is **not**
working-directory safe.

---

## Done when you can answer, from the chapter alone

1. Name the three trees, and which command shows you each one.
2. Which steps does each of `--soft`, `--mixed`, `--hard` perform?
3. Why can't reset move HEAD when you give it a path?
4. `reset --hard <branch>` vs `checkout <branch>` — what moves, and which is safe?
