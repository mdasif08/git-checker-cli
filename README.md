# Git Checker & Audit Tool

This is a small CLI tool I built using PowerShell to simplify how I work with Git.

Normally, before pushing or merging code, I had to run multiple Git commands like `git diff`, `git log`, and `git cherry` to understand what changed. It was repetitive and easy to miss things.

So I created this script to bring everything into one place.

---

## What it does

* Compares current branch with main
  Shows how many commits you are ahead or behind

* Displays file-level changes
  Added, modified, deleted, and renamed files

* Finds missing commits
  Helps identify commits not yet merged into main

* Tracks file history
  Shows all changes related to a specific file

* Lists deleted files
  Useful for debugging removed code

* Generates a full audit report
  Saves all important details into a single file

---

## How to use

Run the script inside any Git repository:

```powershell
.\git-checker.ps1
```

You will see a menu with options like:

* Commit stats
* Compare with main
* File history
* Missing commits
* Full audit

You can also run specific actions directly using parameters.

---

## Why I built this

I didn’t start this as a big project.

I just wanted to reduce the number of Git commands I run daily.
But while building it, I ended up understanding Git much better — especially how commits, branches, and diffs actually work behind the scenes.

---

## Tech used

* PowerShell
* Git CLI

---

## Notes

This tool is mainly built for learning and practical use.
If you find it useful or have ideas to improve it, feel free to modify or extend it.
