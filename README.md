# Reading List — Git Workflow Lab

A simple reading list tracker built with vanilla HTML, CSS, and JavaScript. You'll use this project to practice a complete Git and GitHub workflow: branching, committing, merging, resolving conflicts, and reverting bad commits.

> **Fork before cloning:** Go to https://github.com/nobledesktop/claude-code-010-git-workflow and click **Fork** to create your own copy before following the steps below.

---

## What You'll Build

By the end of this lab you will have:

- Added new books to the reading list using Claude Code
- Created a feature branch and opened a Pull Request
- Merged an existing `feature/dark-mode` branch and resolved a merge conflict
- Identified and reverted a bad commit that broke the dark mode feature

---

## Part 1 — Fork and Clone

1. Go to the GitHub repository link provided by your instructor
2. Click **Fork** (top-right) to create your own copy under your GitHub account
3. Clone **your fork** — not the original repo:

```bash
git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
cd REPO-NAME
```

4. Open the project in your editor and preview `index.html` in a browser to confirm it works

---

## Part 2 — Add Books on a Feature Branch

Create a new branch for your additions:

```bash
git checkout -b feature/my-books
```

Open `app.js` and add at least three books to the `books` array. Each book needs:

```js
{ id: 9, title: "Your Book Title", author: "Author Name", status: "to-read", category: "Category" }
```

Make sure each `id` is unique and higher than the existing ones.

> **Claude prompt idea:** "I have a reading list app with a `books` array in `app.js`. Add three books I might enjoy given the existing list. Keep the same object shape."

After adding your books, commit your changes:

```bash
git add app.js
git commit -m "Add personal book recommendations"
```

Push your branch and open a Pull Request to your fork's `main` branch:

```bash
git push origin feature/my-books
```

Then on GitHub: **Pull requests → New pull request → Create pull request**

Merge the PR once it looks good.

---

## Part 3 — Merge the Dark Mode Branch

Your instructor has already pushed a `feature/dark-mode` branch to the original repository. You need to get that branch into your local copy. How you do this depends on whether you copied all branches when you forked.

### Option A — You unchecked "Copy the main branch only" when forking

If you unchecked that checkbox during the fork step, the `feature/dark-mode` branch is already in your fork. Pull it down from your own `origin`:

```bash
git fetch origin
git checkout -b feature/dark-mode origin/feature/dark-mode
```

### Option B — You only copied `main` when forking (the default)

If you used the default fork settings, your fork only has `main`. You'll need to add the original repository as a second remote called `upstream` and fetch the branch from there:

```bash
git remote add upstream https://github.com/nobledesktop/claude-code-010-git-workflow.git
git fetch upstream
git checkout -b feature/dark-mode upstream/feature/dark-mode
```

> This is the standard open source workflow — your fork is `origin`, the shared source repository is `upstream`. Most contributors work this way day-to-day.

---

Once you have the branch locally, switch back to `main` and merge:

```bash
git checkout main
git merge feature/dark-mode
```

**You will get a merge conflict.** Both branches modified the same areas of code. Git will mark the conflicts like this:

```
<<<<<<< HEAD
  // your version
=======
  // dark-mode branch version
=======
>>>>>>> feature/dark-mode
```

Open the conflicting files and resolve each conflict — keep the code from both branches where appropriate. After resolving:

```bash
git add .
git commit -m "Merge feature/dark-mode into main"
```

Test in your browser: the dark mode toggle button should appear and work correctly.

---

## Part 4 — Find and Revert the Bad Commit

Something is wrong. When you switch to dark mode, all the text disappears.

Use `git log` to inspect the commit history on the dark mode branch:

```bash
git log --oneline feature/dark-mode
```

Look for a commit with a suspicious message. Use `git show` to inspect what it changed:

```bash
git show <commit-hash>
```

Once you find the bad commit, revert it:

```bash
git revert <commit-hash>
```

This creates a new commit that undoes the bad one — **it does not rewrite history**, which makes it safe to use on shared branches.

Test again: dark mode text should now be visible.

> **Claude prompt idea:** "My dark mode CSS has a bug — text becomes invisible when I switch to dark mode. Look at my `style.css` and explain what's wrong."

---

## Part 5 — Push and Clean Up

Push your updated `main` branch:

```bash
git push origin main
```

If you want to delete the feature branch now that it's merged:

```bash
git branch -d feature/dark-mode
```

---

## Stretch Goals

- Add a fifth filter button (e.g., "Engineering") that filters by category instead of status — use Claude Code to help implement it
- Write a `CLAUDE.md` file for this project describing its structure and what kinds of changes are acceptable
- Try `git bisect` to practice a more systematic way of finding which commit introduced a bug
