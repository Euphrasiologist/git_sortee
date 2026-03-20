---
title: Git & GitHub
sub_title: Tips, tricks & the terminal
author: Max Carter-Brown
theme:
  path: /Users/mc9148/.config/presenterm/themes/sortee.yaml
---

Code Club and SORTEE Resources
==============================

SORTEE Code Club is an online meeting where people come together to learn, share, and collaborate on coding-related topics in an informal and supportive environment!

- Library of code mistakes (https://docs.google.com/presentation/d/12QN3WUc5v1Df7OArEox2U7l_N_qnHHuwzjCYiI4idC8/edit#slide=id.g2c3d428e31a_0_53)
- Find an ORTEE reviewer (https://docs.google.com/spreadsheets/d/1eHdU8o0psUj6Y4dPxqA-uW8Fc8SQVwzY1BnEbXM5k54/edit?gid=0#gid=0)
- GitHub (https://github.com/SORTEE)

<!-- end_slide -->

What is Git?
============

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

Git is a **version control system** — it tracks every change you make to your files, so you can:

<!-- incremental_lists: true -->

- Go back to any previous state
- See exactly what changed and when
- Collaborate without overwriting each other
- Keep a complete history, forever
- Excellent for reproducibility

<!-- column: 1 -->

> Think of it as a detailed save history for your whole project.
>
> No more `final_v2_REAL.docx`.

<!-- reset_layout -->

<!-- end_slide -->

Git vs GitHub
=============

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Git

- Runs **on your computer**
- A command-line tool
- Tracks changes locally
- Works completely offline

<!-- column: 1 -->

### GitHub

- A **website** that hosts repos
- Backup in the cloud
- Makes sharing & collaboration easy
- Pull requests, issues, Actions

<!-- reset_layout -->

<!-- new_lines: 2 -->

> You can use **Git** without GitHub — but not the other way round.

<!-- end_slide -->

One-time Setup
==============

Before anything else — tell Git who you are.

```bash
# Your identity (appears on every commit)
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"

# Modern default branch name
git config --global init.defaultBranch main
```

<!-- pause -->

Check it all looks right:

```bash
git config --list
```

<!-- pause -->

Confirm Git is installed:

```bash
git --version
# git version 2.43.0
```

<!-- end_slide -->

The Core Workflow
=================

<!-- jump_to_middle -->

<!-- alignment: center -->

```
Working directory  →  Staging area  →  Local repo  →  GitHub
      (edit)             (add)           (commit)       (push)
```

<!-- end_slide -->

Create a Local Repository
=========================

```bash
# Create a project folder and enter it
mkdir my-project
cd my-project

# Initialise Git in this folder
git init
# Initialized empty Git repository in ~/my-project/.git/
```

<!-- pause -->

```bash
# Create your first file
echo "# My Project" > README.md

# Check the state of your repo  ← run this often!
git status
```

<!-- pause -->

```
On branch main

Untracked files:
  README.md
```

<!-- new_lines: 1 -->

> The hidden `.git/` folder is where all history lives. Never delete it.

<!-- end_slide -->

Stage and Commit
================

Saving in Git is a **two-step** process.

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

**Step 1 — Stage**

```bash
# Stage one file
git add README.md

# Or stage everything
git add .

# Check what's staged
git status
```

<!-- column: 1 -->

**Step 2 — Commit**

```bash
# Save a snapshot with a message
git commit -m "Add README"

# [main a3f9c12] Add README
#  1 file changed, 1 insertion(+)
```

<!-- reset_layout -->

<!-- pause -->

> **Why two steps?** Staging lets you bundle exactly the right changes into one meaningful commit — even if you've edited many files.

<!-- end_slide -->

Viewing History
===============

```bash
# Compact one-line history
git log --oneline
```

<!-- pause -->

```
a3f9c12 Add README
```

<!-- pause -->

```bash
# See what changed in each commit
git log --oneline --stat

# Full diff of a specific commit
git show a3f9c12
```

<!-- pause -->

```bash
# See unstaged changes line-by-line
git diff

# See staged (but not yet committed) changes
git diff --staged
```

<!-- end_slide -->

Push to GitHub
==============

**First — create a repo on GitHub.com**

<!-- incremental_lists: true -->

1. Click **New repository**
2. Give it a name
3. **Do not** initialise with a README (you already have one)
4. Copy the URL it gives you

<!-- incremental_lists: false -->

<!-- pause -->

**Then, back in the terminal:**

```bash
# Link your local repo to GitHub
git remote add origin https://github.com/you/my-project.git

# Push commits (the -u sets the default upstream)
git push -u origin main
```

<!-- pause -->

```bash
# Every push after this is just:
git push
```

<!-- end_slide -->

The Everyday Loop
=================

<!-- jump_to_middle -->

<!-- alignment: center -->

Once your repo is set up, most days look like this:

<!-- new_lines: 1 -->

```bash
git pull          # get the latest from GitHub

# ... do your work ...

git add .         # stage your changes
git commit -m ""  # commit with a message
git push          # send to GitHub
```

<!-- end_slide -->

Tips & Tricks
=============

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

**Undo an unstaged change**
```bash
git restore README.md
```

**Stash work in progress**
```bash
git stash
# ... do something else ...
git stash pop
```

**Fix your last commit message**
```bash
git commit --amend
```

<!-- column: 1 -->

**See a pretty branch graph**
```bash
git log --oneline --graph --all
```

**Check what's tracked**
```bash
git ls-files
```

**Show a file at an older commit**
```bash
git show HEAD~2:README.md
```

<!-- reset_layout -->

<!-- end_slide -->

.gitignore
==========

A file that tells Git to **never track** certain files.

```bash
# Create one at the root of your project
touch .gitignore
```

<!-- pause -->

```
# Example .gitignore

# OS clutter
.DS_Store
Thumbs.db

# Secrets — never commit these!
.env
*.key

# Build output
node_modules/
__pycache__/
*.log
dist/
```

<!-- pause -->

> GitHub maintains ready-made `.gitignore` templates for almost every language at **github.com/github/gitignore**

<!-- end_slide -->

Authentication
==============

GitHub no longer accepts plain passwords over HTTPS.

<!-- new_lines: 1 -->

**Option 1 — Personal Access Token (easiest)**

<!-- incremental_lists: true -->

- GitHub → Settings → Developer Settings → Personal access tokens
- Generate a token, copy it
- Use it as your password when Git asks

<!-- incremental_lists: false -->

<!-- pause -->

**Option 2 — SSH keys (recommended)**

```bash
# Generate a key pair
ssh-keygen -t ed25519 -C "you@example.com"

# Copy the public key
cat ~/.ssh/id_ed25519.pub

# Paste it into: GitHub → Settings → SSH and GPG keys
```

<!-- pause -->

```bash
# Test it works
ssh -T git@github.com
# Hi you! You've successfully authenticated.
```

<!-- end_slide -->

Quick Reference
===============

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

| Command | What it does |
|---------|-------------|
| `git init` | Start a new repo |
| `git status` | What's going on? |
| `git add .` | Stage everything |
| `git commit -m` | Save a snapshot |
| `git log --oneline` | View history |
| `git diff` | See changes |

<!-- column: 1 -->

| Command | What it does |
|---------|-------------|
| `git push` | Send to GitHub |
| `git pull` | Get from GitHub |
| `git clone <url>` | Download a repo |
| `git restore <f>` | Discard changes |
| `git stash` | Shelve work |
| `git remote -v` | Show remotes |

<!-- reset_layout -->

<!-- end_slide -->

Collaborating with Branches
===========================

The golden rule: **never work directly on `main`**.

Instead, create a branch — a parallel copy of the code — make your changes there, then propose merging it back.

<!-- pause -->

```bash
# See all branches (current one is starred)
git branch

# Create a new branch and switch to it
git switch -c fix/broken-link-homepage
```

<!-- pause -->

Good branch names are short and descriptive:

```
fix/broken-link-homepage
feature/add-bylaws-page
docs/update-contributing-guide
```

<!-- pause -->

> The `fix/` and `feature/` prefixes are just convention — but they make a busy repo much easier to navigate.

<!-- end_slide -->

Working on a Branch
===================

Once on your branch, the workflow is **identical** to what you already know.

```bash
# Check you're on the right branch first
git branch
#   main
# * fix/broken-link-homepage
```

<!-- pause -->

```bash
# Edit files, then stage and commit as normal
git add .
git commit -m "Fix broken homepage link in nav"
```

<!-- pause -->

```bash
# You can make as many commits as you need
git add .
git commit -m "Also fix link in footer"
```

<!-- pause -->

> All these commits stay **isolated** from `main` until you deliberately merge them. Nothing is broken for anyone else while you work.

<!-- end_slide -->

Opening a Pull Request
======================

When your branch is ready, push it to GitHub and open a PR.

```bash
# Push the branch (GitHub will print a URL to open the PR directly)
git push -u origin fix/broken-link-homepage
```

<!-- pause -->

**On GitHub, fill in:**

<!-- incremental_lists: true -->

- **Title** — what the change does (not why)
- **Description** — why, and anything reviewers should know
- **Reviewers** — tag people whose approval you need
- **Labels** — `bug`, `documentation`, `enhancement`, etc.

<!-- incremental_lists: false -->

<!-- pause -->

> For the SORTEE website: mention in the description whether you've built and previewed the site locally. It saves reviewers a lot of time.

<!-- end_slide -->

The Review Cycle
================

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

**Reviewer leaves feedback**

They can comment on specific lines, request changes, or approve directly on GitHub.

<!-- new_lines: 1 -->

**You respond with more commits**

```bash
# Make the requested change
git add .
git commit -m "Use relative URL as requested"
git push
```

The PR **updates automatically** — no new PR needed.

<!-- column: 1 -->

**Keeping your branch up to date**

If `main` has moved on while your PR is open:

```bash
git fetch origin
git merge origin/main
git push
```

This brings the latest changes into your branch so there are no conflicts at merge time.

<!-- reset_layout -->

<!-- end_slide -->

Merging a Pull Request
======================

Once approved, a maintainer merges on GitHub. There are three strategies:

<!-- new_lines: 1 -->

<!-- column_layout: [1, 2] -->

<!-- column: 0 -->

**Merge commit**
**Squash and merge**
**Rebase and merge**

<!-- column: 1 -->

Preserves all commits + adds a merge commit
Collapses all branch commits into one *(most common)*
Replays commits onto main — linear history

<!-- reset_layout -->

<!-- pause -->

**After the PR is merged, clean up:**

```bash
# Switch back to main and pull the merged result
git switch main
git pull

# Delete your local branch — it's done its job
git branch -d fix/broken-link-homepage

# Delete the remote branch
git push origin --delete fix/broken-link-homepage
```

<!-- end_slide -->

Forking: Contributing Without Write Access
==========================================

If you don't have write access to a repo (e.g. contributing to the SORTEE website as a member), you use a **fork** instead of a branch.

<!-- incremental_lists: true -->

1. Click **Fork** on GitHub — creates your own copy of the repo
2. Clone *your fork* locally
3. Create a branch, make changes, push to your fork
4. Open a PR from your fork → the original repo

<!-- incremental_lists: false -->

<!-- pause -->

```bash
# Clone your fork
git clone https://github.com/YOUR-USERNAME/sortee-website.git
cd sortee-website

# Create a branch and work normally
git switch -c feature/add-blog-post
# ... edit, add, commit ...
git push -u origin feature/add-blog-post
# Then open PR on GitHub as usual
```

<!-- pause -->

> From the maintainer's side, reviewing a PR from a fork looks identical to reviewing one from a branch. The process is the same.

<!-- end_slide -->

The Full PR Workflow
====================

<!-- alignment: center -->

```
main ─────────────────────────────────────────────► main
       │                                     ▲
       │  git switch -c feature/x            │
       ▼                                     │  merge (on GitHub)
    branch ── commit ── commit ── push ── PR ┘
```

<!-- alignment: left -->

<!-- pause -->

In practice, for the SORTEE website:

```bash
git switch main && git pull            # start fresh
git switch -c feature/dec-2025-post   # branch

# ... write your blog post ...

git add content/blog/dec-2025-post.md
git commit -m "Add December 2025 committee meeting post"
git push -u origin feature/dec-2025-post
# open the PR URL GitHub prints, fill in description, request review
```

<!-- pause -->

```bash
# After it's merged:
git switch main && git pull
git branch -d feature/dec-2025-post
```

<!-- end_slide -->

PR Quick Reference
==================

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

| Command | What it does |
|---------|-------------|
| `git switch -c <name>` | New branch |
| `git branch` | List branches |
| `git switch <name>` | Change branch |
| `git push -u origin <name>` | Push branch |
| `git fetch origin` | Get remote updates |
| `git merge origin/main` | Update your branch |

<!-- column: 1 -->

| Command | What it does |
|---------|-------------|
| `git branch -d <name>` | Delete local branch |
| `git push origin --delete <name>` | Delete remote branch |
| `git log --oneline --graph --all` | Visualise branches |
| `git diff main` | Diff vs main |

<!-- reset_layout -->

<!-- new_lines: 1 -->

> The whole PR flow in one line: **branch → commit → push → PR → review → merge → clean up**

<!-- end_slide -->

Where to Go Next
================

<!-- new_lines: 1 -->

<!-- alignment: center -->

**Interactive tutorial (browser)**
`https://learngitbranching.js.org`

<!-- new_lines: 1 -->

**Official Git docs**
`https://git-scm.com/doc`

<!-- new_lines: 1 -->

**GitHub's own guides**
`https://docs.github.com/en/get-started`

<!-- alignment: left -->

<!-- new_lines: 2 -->

> **Stuck?** Run `git status` — it almost always tells you exactly what to do next.

<!-- end_slide -->

<!-- alignment: center -->

<!-- jump_to_middle -->

# Thanks!

<!-- new_lines: 1 -->

*Any questions?*

<!-- new_lines: 2 -->

`presenterm git-session.md`
