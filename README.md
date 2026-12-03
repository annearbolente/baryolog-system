## Challenge Task: Undo a Mistake

I committed `about_me.py` with a typo ("progamming") in the first commit, then fixed it in a second commit.

### `git log --oneline`

```
aad8a87 Fix typo in about_me.py
ec941aa Add about_me.py
```

This shows my commit history in short form, newest first. Each line has a short commit ID and the commit message. `ec941aa` is the commit that contains the typo, and `aad8a87` is the commit that fixed it.

### `git diff HEAD~1`

```
-I love progamming in Python.
+I love programming in Python.
```

This compares the current version of the files with the commit before it (`HEAD~1`). The line starting with `-` (red) was removed, and the line starting with `+` (green) was added. So the diff shows that the misspelled word "progamming" was replaced with "programming".