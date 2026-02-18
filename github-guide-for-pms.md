# GitHub Guide for Product Managers

A practical, end-to-end guide covering every GitHub concept a PM needs to collaborate effectively with engineering teams.

---

## Table of Contents

1. [What is Git and GitHub?](#1-what-is-git-and-github)
2. [Core Concepts Glossary](#2-core-concepts-glossary)
3. [Setting Up Git Locally](#3-setting-up-git-locally)
4. [Repositories](#4-repositories)
5. [Branching](#5-branching)
6. [Making Changes and Committing](#6-making-changes-and-committing)
7. [Push and Pull](#7-push-and-pull)
8. [Pull Requests (PRs)](#8-pull-requests-prs)
9. [Merging and Conflicts](#9-merging-and-conflicts)
10. [Issues and Project Tracking](#10-issues-and-project-tracking)
11. [GitHub Projects and Milestones](#11-github-projects-and-milestones)
12. [GitHub Actions (CI/CD Overview)](#12-github-actions-cicd-overview)
13. [Permissions and Teams](#13-permissions-and-teams)
14. [Everyday PM Workflows](#14-everyday-pm-workflows)
15. [Common Commands Cheat Sheet](#15-common-commands-cheat-sheet)
16. [Best Practices](#16-best-practices)

---

## 1. What is Git and GitHub?

### Git
Git is a **version control system** — a tool that tracks every change made to files over time. It allows multiple people to work on the same codebase simultaneously without overwriting each other's work.

Think of it like "Track Changes" in Microsoft Word, but far more powerful and built for software development.

### GitHub
GitHub is a **cloud platform** that hosts Git repositories. It adds a web interface, collaboration tools, issue tracking, code review workflows, and integrations on top of Git.

```
Git  = the underlying technology (runs on your computer)
GitHub = the online platform that hosts and shares that work
```

### Why PMs Should Care
- You can read code, specs, and documentation stored alongside the codebase
- You can open, triage, and comment on Issues (bugs, features, tasks)
- You can review and comment on Pull Requests before they go live
- You get a real-time view of what the team is building and shipping

---

## 2. Core Concepts Glossary

| Term | Plain English Definition |
|------|--------------------------|
| **Repository (Repo)** | The project folder — contains all code, history, branches, and files |
| **Branch** | A separate copy of the codebase to work on without affecting the main version |
| **Commit** | A saved snapshot of changes, with a message describing what changed |
| **Push** | Upload your local commits to GitHub so others can see them |
| **Pull** | Download the latest changes from GitHub to your local machine |
| **Pull Request (PR)** | A request to merge changes from one branch into another, with built-in review |
| **Merge** | Combining one branch's changes into another |
| **Clone** | Download a full copy of a repo to your local machine |
| **Fork** | Create your own personal copy of someone else's repo on GitHub |
| **Issue** | A ticket for a bug, feature request, or task tracked in GitHub |
| **Main / Master** | The primary branch — usually what is deployed to production |
| **HEAD** | A pointer to the current position you're working at in the branch |
| **Remote** | The GitHub-hosted version of the repository (as opposed to local) |
| **Conflict** | When two branches change the same part of the same file and Git can't auto-merge |
| **Tag** | A label on a specific commit, usually used to mark releases (e.g., `v1.0.0`) |
| **Revert** | Undo a specific commit by creating a new commit that reverses it |

---

## 3. Setting Up Git Locally

### Install Git

**Mac:**
```bash
brew install git
```

**Windows:**
Download from https://git-scm.com/download/win

**Linux:**
```bash
sudo apt install git
```

### Verify Installation
```bash
git --version
# Output: git version 2.x.x
```

### Configure Your Identity
Git attaches your name and email to every commit you make.

```bash
git config --global user.name "Jane Smith"
git config --global user.email "jane@yourcompany.com"
```

### Set Default Branch Name
```bash
git config --global init.defaultBranch main
```

### Authenticate with GitHub
The easiest method is using the GitHub CLI:

```bash
# Install GitHub CLI
brew install gh     # Mac
# or download from https://cli.github.com

# Log in
gh auth login
# Follow the prompts — choose GitHub.com, HTTPS, and authenticate via browser
```

---

## 4. Repositories

### What Is a Repository?
A repository (repo) is the home for an entire project. It contains:
- All source code files
- Full history of every change ever made
- Branches for different versions/features
- Issues, PRs, and project boards

### Cloning a Repository
"Cloning" downloads a full copy of a repo to your local machine so you can work on it.

```bash
# Clone via HTTPS
git clone https://github.com/your-org/your-repo.git

# Clone via SSH (recommended for frequent use)
git clone git@github.com:your-org/your-repo.git

# Clone into a specific folder name
git clone https://github.com/your-org/your-repo.git my-project-folder
```

After cloning, navigate into the folder:
```bash
cd your-repo
```

### Check Repo Status
```bash
git status
```
This tells you:
- Which branch you're on
- What files have been changed
- What is staged (ready to commit) vs. unstaged

### View Commit History
```bash
git log

# Compact one-line view
git log --oneline

# Visual graph of branches
git log --oneline --graph --all
```

---

## 5. Branching

Branching is the most important concept for day-to-day collaboration. It lets developers (and PMs) work on features, fixes, or experiments in isolation without breaking the main codebase.

### Visual Diagram

```
main ──●──────────────────────────────●── (production-ready)
        \                            /
feature  ●──●──●──●  (isolated work, then merged back)
```

### The Golden Rule
**Never work directly on `main`.** Always create a new branch for any change.

### Common Branch Naming Conventions

| Prefix | Use Case | Example |
|--------|----------|---------|
| `feature/` | New features | `feature/user-onboarding` |
| `fix/` | Bug fixes | `fix/login-error` |
| `hotfix/` | Urgent production fixes | `hotfix/payment-crash` |
| `docs/` | Documentation updates | `docs/api-guide` |
| `chore/` | Maintenance, configs | `chore/update-dependencies` |
| `release/` | Release preparation | `release/v2.3.0` |

### Create a New Branch

```bash
# Create a branch and switch to it
git checkout -b feature/my-new-feature

# Modern equivalent (Git 2.23+)
git switch -c feature/my-new-feature
```

### List All Branches

```bash
# Local branches only
git branch

# Local + remote branches
git branch -a
```

### Switch Between Branches

```bash
# Classic way
git checkout main

# Modern way
git switch main
```

### Delete a Branch

```bash
# Delete local branch (safe — won't delete unmerged work)
git branch -d feature/my-new-feature

# Force delete local branch
git branch -D feature/my-new-feature

# Delete remote branch
git push origin --delete feature/my-new-feature
```

### Rename a Branch

```bash
# Rename current branch
git branch -m new-branch-name
```

---

## 6. Making Changes and Committing

### The Three Stages of a Change

```
Working Directory  →  Staging Area  →  Repository (Commit History)
 (you edit files)     (git add)         (git commit)
```

1. **Working Directory** — You edit files here. Git sees changes but they're not tracked yet.
2. **Staging Area** — You decide which changes to include in the next snapshot.
3. **Committed** — The snapshot is permanently saved to history.

### Step-by-Step: Saving Your Work

**Step 1 — Check what changed**
```bash
git status
```

**Step 2 — See the actual differences**
```bash
# Changes not yet staged
git diff

# Changes already staged
git diff --staged
```

**Step 3 — Stage your changes**
```bash
# Stage a specific file
git add filename.md

# Stage all changed files in the current directory
git add .

# Stage parts of a file interactively
git add -p filename.md
```

**Step 4 — Commit with a message**
```bash
git commit -m "Add user onboarding flow documentation"
```

### Writing Good Commit Messages
A good commit message tells the story of *why* something changed, not just *what* changed.

**Format:**
```
<type>: <short summary> (50 chars max)

<optional longer description explaining the why>
```

**Examples:**
```bash
# Good
git commit -m "feat: add CSV export to reports dashboard"
git commit -m "fix: resolve null pointer on empty cart checkout"
git commit -m "docs: update API authentication guide"

# Bad
git commit -m "fix"
git commit -m "stuff"
git commit -m "WIP"
```

**Commit Types:**
| Type | When to Use |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no logic change |
| `refactor` | Code restructuring, no feature/fix |
| `test` | Adding or fixing tests |
| `chore` | Build process, tooling |

### Undo and Fix Commits

```bash
# Undo last commit but keep the changes staged
git reset --soft HEAD~1

# Undo last commit and unstage changes (files still modified)
git reset HEAD~1

# Amend the most recent commit message (before pushing)
git commit --amend -m "Corrected commit message"

# Revert a commit (safe — creates a new undo commit, doesn't rewrite history)
git revert <commit-hash>
```

---

## 7. Push and Pull

### Push — Uploading Your Work to GitHub

After committing locally, push your branch to GitHub so others can see it and you can open a PR.

```bash
# Push current branch to remote (first time)
git push -u origin feature/my-new-feature

# Push on subsequent commits (after -u is set)
git push
```

The `-u` flag sets the "upstream" so future `git push` and `git pull` know which remote branch to target.

### Pull — Downloading the Latest Changes

Before starting new work, always pull to make sure you have the latest code.

```bash
# Pull latest changes on current branch
git pull

# Pull from a specific branch
git pull origin main
```

### Fetch — Preview Before Merging

`git fetch` downloads changes without applying them. Useful to see what's changed before merging.

```bash
# Fetch all remote changes
git fetch origin

# After fetching, compare your branch to remote
git diff main origin/main
```

### Keeping Your Branch Up to Date

When `main` has new commits that your branch doesn't have yet, you need to update your branch. There are two approaches:

**Option 1: Merge (simpler, creates a merge commit)**
```bash
git checkout feature/my-feature
git merge main
```

**Option 2: Rebase (cleaner history)**
```bash
git checkout feature/my-feature
git rebase main
```

```
Before rebase:              After rebase:
main:    A──B──C            main:    A──B──C
              \                               \
feature:  D──E             feature:       D'──E'
```

Rebase replays your feature commits on top of the latest `main`, creating a linear history.

---

## 8. Pull Requests (PRs)

A Pull Request is a formal request to merge changes from one branch into another. It's the primary collaboration mechanism in GitHub — where code review, discussion, and approval happen.

### Creating a PR

**Via GitHub Web UI:**
1. Push your branch to GitHub
2. Go to the repository on GitHub
3. Click **"Compare & pull request"** (appears after pushing)
4. Fill in the PR title and description
5. Assign reviewers, labels, and milestone
6. Click **"Create pull request"**

**Via GitHub CLI:**
```bash
gh pr create --title "Add user onboarding flow" \
             --body "Implements the onboarding screens per spec in #42" \
             --reviewer engineering-lead \
             --label "feature"
```

### Anatomy of a Good PR Description

```markdown
## What does this PR do?
Adds a 3-step onboarding flow for new users after signup.

## Why?
Part of Q1 OKR to improve D1 retention. Spec: [link]

## Changes Made
- Added OnboardingModal component
- Integrated with user profile API
- Updated routes to redirect new users

## How to Test
1. Create a new account
2. You should see the onboarding modal on first login
3. Complete all 3 steps and verify the modal doesn't reappear

## Screenshots
[Before] / [After]

## Related Issues
Closes #42
```

### PR Review Process

```
Author opens PR
      ↓
Reviewers assigned (auto or manual)
      ↓
Reviewers comment, request changes, or approve
      ↓
Author addresses feedback, pushes new commits
      ↓
All reviewers approve + checks pass
      ↓
PR is merged into target branch
```

### PR Review Actions (as a Reviewer)
- **Comment** — Leave feedback without blocking merge
- **Request changes** — Block merge until issues are addressed
- **Approve** — Signal the PR is ready to merge

### Linking PRs to Issues
Use keywords in the PR description to automatically close issues when merged:

```
Closes #42
Fixes #18
Resolves #99
```

### Draft PRs
Open a PR as a Draft to share work-in-progress without triggering review:

```bash
gh pr create --draft --title "WIP: Onboarding flow"
```

---

## 9. Merging and Conflicts

### Merge Strategies

**1. Merge Commit (default)**
```
main:    A──B──────────M  ← merge commit
               \      /
feature:    C──D──E──/
```
Preserves full history. Good for feature branches.

**2. Squash and Merge**
```
main:    A──B──F  ← all feature commits squashed into one
```
Keeps `main` history clean. Good for small features or lots of noisy commits.

**3. Rebase and Merge**
```
main:    A──B──C──D──E  ← feature commits replayed linearly
```
Linear history, no merge commit. Good for clean audit trails.

### Resolving Merge Conflicts

A conflict occurs when two branches edit the same line of a file differently.

**How conflicts look in a file:**
```
<<<<<<< HEAD (your branch)
The button color should be blue.
=======
The button color should be green.
>>>>>>> feature/redesign (incoming branch)
```

**Resolution Steps:**
1. Open the conflicted file
2. Decide which version to keep (or combine both)
3. Remove all conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
4. Stage the resolved file: `git add filename`
5. Complete the merge: `git commit`

**Using a visual merge tool:**
```bash
git mergetool
```

**Abort a merge in progress:**
```bash
git merge --abort
```

---

## 10. Issues and Project Tracking

### Creating an Issue
Issues are used to track bugs, feature requests, tasks, and discussions.

**Via GitHub UI:**
1. Go to the repo → **Issues** tab → **New issue**
2. Fill in title, description, labels, assignee, and milestone

**Via GitHub CLI:**
```bash
gh issue create --title "Bug: Login fails on Safari" \
                --body "Steps to reproduce: ..." \
                --label "bug" \
                --assignee "@me"
```

### Issue Templates
Repos can have templates (`.github/ISSUE_TEMPLATE/`) so contributors fill out structured forms — great for PM-defined bug report or feature request formats.

### Labels
Labels categorize and filter issues:

| Label | Use |
|-------|-----|
| `bug` | Something is broken |
| `feature` | New functionality |
| `enhancement` | Improvement to existing feature |
| `documentation` | Docs needed |
| `good first issue` | Good for newcomers |
| `priority: high` | Needs immediate attention |
| `blocked` | Waiting on something else |

**Create a custom label:**
```bash
gh label create "priority: high" --color "FF0000" --description "Urgent issues"
```

### Closing Issues
Issues close automatically when a linked PR merges. Or close manually:
```bash
gh issue close 42 --comment "Fixed in PR #57"
```

---

## 11. GitHub Projects and Milestones

### Milestones
Milestones group issues and PRs into a deliverable (like a sprint or release).

**Create a milestone:**
1. Issues tab → Milestones → New Milestone
2. Set a title (e.g., "Q1 Release"), due date, and description

**Track milestone progress:**
GitHub shows a progress bar showing how many issues/PRs are closed vs. open.

### GitHub Projects (Kanban Boards)
GitHub Projects is a built-in project management tool with kanban and table views.

**Create a Project:**
1. Go to your org or repo → **Projects** tab → **New project**
2. Choose a template: Table, Board, or Roadmap
3. Add issues and PRs as cards

**Automate project columns:**
Set automation so issues move columns automatically:
- Newly opened issue → "To Do"
- PR opened → "In Progress"
- PR merged → "Done"

---

## 12. GitHub Actions (CI/CD Overview)

### What is CI/CD?
- **CI (Continuous Integration):** Automatically runs tests when code is pushed or a PR is opened
- **CD (Continuous Deployment):** Automatically deploys code when it passes all checks

### What PMs Need to Know
When you see status checks on a PR, those come from GitHub Actions workflows.

```
✅ Tests passed
✅ Linting passed
✅ Build successful
❌ Coverage check failed
```

A PR cannot be merged until required checks pass. This protects `main` from broken code.

### Where Workflows Live
```
.github/
  workflows/
    ci.yml         ← runs tests on every PR
    deploy.yml     ← deploys on merge to main
```

### Viewing Action Runs
- Go to repo → **Actions** tab to see all workflow runs
- Click a run to see logs, what passed/failed, and deployment status

---

## 13. Permissions and Teams

### Repository Roles

| Role | Permissions |
|------|-------------|
| **Read** | View and clone the repo |
| **Triage** | Manage issues and PRs (no code push) |
| **Write** | Push code, manage issues and PRs |
| **Maintain** | Manage repo settings (no destructive actions) |
| **Admin** | Full control including repo deletion |

**PMs are typically given:** `Triage` or `Write` access.

### Branch Protection Rules
Admins can set rules on `main` to prevent accidental changes:

- Require PR reviews before merging
- Require status checks to pass
- Prevent force pushes
- Restrict who can push directly

**Where to configure:** Settings → Branches → Branch protection rules

### Teams
GitHub Organizations use Teams to manage access at scale:
- Create a team (e.g., "Product", "Engineering-Frontend")
- Assign the team to repos with a specific role
- Add/remove users from the team

---

## 14. Everyday PM Workflows

### Workflow 1: Reviewing a PR

```bash
# 1. Fetch the PR branch
gh pr checkout 57

# 2. View the PR details
gh pr view 57

# 3. Read through the diff on GitHub UI
# 4. Leave comments on specific lines
# 5. Approve or request changes
gh pr review 57 --approve --body "Looks great, matches spec!"
gh pr review 57 --request-changes --body "Please add error state for empty results"
```

### Workflow 2: Editing Documentation in a Repo

```bash
# 1. Clone the repo (first time only)
git clone https://github.com/your-org/your-repo.git
cd your-repo

# 2. Get latest main
git checkout main
git pull

# 3. Create a new branch for your doc change
git checkout -b docs/update-onboarding-spec

# 4. Make your edits (use any text editor)
# Edit: docs/onboarding.md

# 5. Stage and commit
git add docs/onboarding.md
git commit -m "docs: update onboarding spec with new flow diagrams"

# 6. Push to GitHub
git push -u origin docs/update-onboarding-spec

# 7. Open a PR
gh pr create --title "Update onboarding spec" --body "Updates spec per design review on 2026-02-18"
```

### Workflow 3: Triaging Issues

```bash
# List open issues
gh issue list

# Filter by label
gh issue list --label "bug"

# View a specific issue
gh issue view 42

# Add a label to an issue
gh issue edit 42 --add-label "priority: high"

# Assign an issue
gh issue edit 42 --assignee "dev-username"

# Close an issue with a comment
gh issue close 42 --comment "Fixed in v2.3.1"
```

### Workflow 4: Checking Deployment / Release Status

```bash
# List recent releases
gh release list

# View a specific release
gh release view v2.3.0

# Check latest action runs
gh run list --limit 10

# View a specific action run
gh run view <run-id>
```

### Workflow 5: Creating a Release

```bash
# Tag the current commit
git tag -a v2.3.0 -m "Release v2.3.0 - Onboarding feature"
git push origin v2.3.0

# Create a GitHub release from the tag
gh release create v2.3.0 \
  --title "v2.3.0 - Onboarding Feature" \
  --notes "## What's New
- Added 3-step onboarding flow
- Improved new user activation
## Bug Fixes
- Fixed login crash on Safari"
```

---

## 15. Common Commands Cheat Sheet

### Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@company.com"
git clone <url>
```

### Daily Workflow
```bash
git status                        # What's changed?
git pull                          # Get latest from remote
git checkout -b feature/name      # Create + switch to new branch
git add .                         # Stage all changes
git add <file>                    # Stage specific file
git commit -m "message"           # Save snapshot
git push -u origin feature/name   # Push branch to GitHub
```

### Branching
```bash
git branch                        # List local branches
git branch -a                     # List all branches
git switch <branch>               # Switch to branch
git branch -d <branch>            # Delete local branch
git push origin --delete <branch> # Delete remote branch
```

### Inspection
```bash
git log --oneline                 # Compact commit history
git diff                          # Unstaged changes
git diff --staged                 # Staged changes
git show <commit-hash>            # View specific commit
git blame <file>                  # Who changed each line
```

### Undo
```bash
git restore <file>                # Discard local changes to a file
git restore --staged <file>       # Unstage a file
git reset HEAD~1                  # Undo last commit, keep changes
git revert <hash>                 # Create a new "undo" commit (safe)
```

### GitHub CLI
```bash
gh pr create                      # Open a PR
gh pr list                        # List open PRs
gh pr checkout <number>           # Check out a PR locally
gh pr review <number> --approve   # Approve a PR
gh issue create                   # Create an issue
gh issue list                     # List issues
gh issue close <number>           # Close an issue
gh release list                   # View releases
```

---

## 16. Best Practices

### For PMs Working with Git

1. **Always branch from the latest `main`**
   ```bash
   git checkout main && git pull && git checkout -b my-branch
   ```

2. **Pull before you push** — Avoid conflicts by always getting the latest changes first.

3. **Commit early, commit often** — Small, frequent commits are easier to review and revert than giant ones.

4. **Write meaningful commit messages** — Future you (and your team) will thank you.

5. **Never force push to `main`** — This can destroy teammates' work.

6. **Use PR descriptions as documentation** — A well-written PR is a historical record of *why* a decision was made.

7. **Link issues to PRs** — Use `Closes #42` in PR descriptions to maintain traceability.

8. **Review code context, not just code** — When reviewing PRs, check the description, test plan, and screenshots, not just the diff.

9. **Keep branches short-lived** — Long-running branches create painful merge conflicts. Aim to merge within days, not weeks.

10. **Use labels and milestones consistently** — A well-organized repo makes sprint planning and roadmap tracking much easier.

### Branch Strategy Summary

```
main (production)
  └── release/v2.4.0 (release candidate)
        ├── feature/onboarding-flow
        ├── feature/dark-mode
        └── fix/payment-timeout
```

### The PM's GitHub Checklist

Before a sprint starts:
- [ ] All features have GitHub Issues created
- [ ] Issues are labeled and assigned
- [ ] Issues are added to the milestone/sprint
- [ ] Acceptance criteria are written in each issue

During the sprint:
- [ ] Review PRs for spec alignment
- [ ] Update issue status as work progresses
- [ ] Comment on blockers or open questions

At release:
- [ ] All milestone issues are closed or moved
- [ ] Release notes drafted and tagged
- [ ] Deployment verified in staging

---

*Guide maintained by the Product team. Last updated: February 2026.*
