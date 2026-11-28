Let's create a reusable GYMSATHI Git & GitHub Developer Handbook that you and other developers can use throughout the project.

I'll structure it as a practical reference document covering daily Git commands, branch management, collaboration, commits, Pull Requests, conflict resolution, and GitHub workflow.

Writing

# GYMSATHI – Git & GitHub Developer Handbook

**Project:** GYMSATHI\
**Repository:** https://github.com/swopnilshahi/GYMSATHI\
**Version Control:** Git + GitHub\
**Workflow:** Modified Git Flow\
**Purpose:** Daily development and team collaboration

---

# 1\. Project Branch Structure

We use a structured branching strategy to keep production code stable and development organized.

| Branch | Purpose |
| --- | --- |
| `main` | Production-ready code |
| `develop` | Main development and integration |
| `feature/backend-*` | Django and REST API development |
| `feature/frontend-*` | React, TypeScript, Tailwind development |
| `feature/infrastructure-*` | Docker, PostgreSQL, Redis |
| `bugfix/*` | General bug fixes |
| `hotfix/*` | Urgent production fixes |

### Branch architecture

text

```text
main
  |
  └── develop
        |
        ├── feature/backend-authentication
        ├── feature/backend-gym-management
        ├── feature/frontend-dashboard
        ├── feature/frontend-authentication
        ├── feature/infrastructure-docker-setup
        └── bugfix/login-validation
```

**Rules:**

- Never develop directly on `main`.
- Never push unfinished features directly to `develop`.
- Create feature branches from `develop`.
- Merge feature branches through Pull Requests.
- Hotfixes originate from `main` and must be merged back into both `main` and `develop`.

---

# 2\. First-Time Setup for Developers

Every developer should install Git and configure their identity.

### Check Git installation

bash

```bash
git --version
```

### Configure identity

bash

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### Clone the project

New developers should clone the repository rather than create a separate Git repository.

bash

```bash
git clone https://github.com/swopnilshahi/GYMSATHI.git
```

Enter the project:

bash

```bash
cd GYMSATHI
```

Check branches:

bash

```bash
git branch -a
```

Update local branches:

bash

```bash
git fetch origin
```

Switch to development:

bash

```bash
git switch develop
git pull origin develop
```

---

# 3\. Daily Git Workflow

These are the commands developers will use most frequently.

### Step 1: Check current branch

bash

```bash
git branch
```

### Step 2: Check working directory

bash

```bash
git status
```

### Step 3: Update develop

bash

```bash
git switch develop
git pull origin develop
```

### Step 4: Create a feature branch

Example: Backend authentication.

bash

```bash
git switch -c feature/backend-authentication
```

### Step 5: Work on your code

Develop your assigned feature.

### Step 6: Stage changes

bash

```bash
git add .
```

### Step 7: Commit changes

bash

```bash
git commit -m "feat(backend): implement authentication"
```

### Step 8: Push your branch

bash

```bash
git push -u origin feature/backend-authentication
```

### Step 9: Create a Pull Request

On GitHub:

- Source: `feature/backend-authentication`
- Target: `develop`

After review and approval, merge the Pull Request.

---

# 4\. Backend Development Branches

Technology:

- Python 3.12
- Django 5.2 LTS
- Django REST Framework
- PostgreSQL 16

Branch examples:

text

```text
feature/backend-project-setup
feature/backend-authentication
feature/backend-user-management
feature/backend-api
feature/backend-gym-management
feature/backend-membership-management
```

Create a backend branch:

bash

```bash
git switch develop
git pull origin develop

git switch -c feature/backend-authentication
```

Commit example:

bash

```bash
git add .
git commit -m "feat(backend): add authentication API"
git push -u origin feature/backend-authentication
```

---

# 5\. Frontend Development Branches

Technology:

- Node.js 22 LTS
- React
- TypeScript
- Tailwind CSS 4

Branch examples:

text

```text
feature/frontend-project-setup
feature/frontend-authentication
feature/frontend-dashboard
feature/frontend-gym-management
feature/frontend-api-integration
```

Create a frontend branch:

bash

```bash
git switch develop
git pull origin develop

git switch -c feature/frontend-dashboard
```

Commit example:

bash

```bash
git add .
git commit -m "feat(frontend): implement dashboard"
git push -u origin feature/frontend-dashboard
```

---

# 6\. Infrastructure Development Branches

Technology:

- Docker
- PostgreSQL 16
- Redis 7

Branch examples:

text

```text
feature/infrastructure-docker-setup
feature/infrastructure-postgresql-setup
feature/infrastructure-redis-setup
feature/infrastructure-development-environment
```

Create a branch:

bash

```bash
git switch develop
git pull origin develop

git switch -c feature/infrastructure-docker-setup
```

Commit example:

bash

```bash
git add .
git commit -m "feat(infrastructure): configure docker environment"
git push -u origin feature/infrastructure-docker-setup
```

---

# 7\. Keeping Your Feature Branch Updated

Other developers may merge changes into `develop` while you are working.

Before continuing development, update your feature branch.

bash

```bash
git switch develop
git pull origin develop

git switch feature/backend-authentication
git merge develop
```

Resolve any conflicts if necessary, then push:

bash

```bash
git push
```

This keeps your feature branch synchronized with the latest development code.

---

# 8\. Bug Fix Workflow

For ordinary bugs:

bash

```bash
git switch develop
git pull origin develop

git switch -c bugfix/login-validation
```

After fixing:

bash

```bash
git add .
git commit -m "fix: resolve login validation issue"
git push -u origin bugfix/login-validation
```

Create a Pull Request into `develop`.

---

# 9\. Production Hotfix Workflow

For urgent production problems:

bash

```bash
git switch main
git pull origin main

git switch -c hotfix/payment-crash
```

After fixing and testing:

bash

```bash
git add .
git commit -m "fix: resolve production payment crash"
git push -u origin hotfix/payment-crash
```

Create two Pull Requests:

1. `hotfix/payment-crash` → `main`
2. `hotfix/payment-crash` → `develop`

---

# 10\. Commit Message Convention

Use Conventional Commits.

| Prefix | Meaning | Example |
| --- | --- | --- |
| `feat` | New feature | `feat: add gym registration` |
| `fix` | Bug fix | `fix: resolve login error` |
| `docs` | Documentation | `docs: update README` |
| `refactor` | Code improvement | `refactor: improve API structure` |
| `test` | Tests | `test: add authentication tests` |
| `chore` | Maintenance | `chore: update dependencies` |
| `style` | Formatting | `style: format components` |

Recommended format:

text

```text
type(scope): short description
```

Examples:

bash

```bash
git commit -m "feat(backend): add user registration"
git commit -m "feat(frontend): add dashboard UI"
git commit -m "fix(backend): resolve JWT validation"
git commit -m "docs: update installation guide"
```

---

# 11\. Pull Request Rules

Every developer should follow these rules:

1. Push code to a feature branch.
2. Create a Pull Request into `develop`.
3. Write a meaningful title and description.
4. Explain what changed.
5. Mention testing performed.
6. Request a code review.
7. Resolve review comments.
8. Merge only after required checks pass.

### Pull Request template

**Title:** `feat(backend): implement authentication`

**Description:**

- What feature was implemented?
- Which files or modules changed?
- What tests were performed?
- Are there database migrations?
- Are environment variables required?

**Target branch:** `develop`

---

# 12\. Handling Merge Conflicts

When Git reports a merge conflict:

bash

```bash
git status
```

Open the conflicting files in VS Code.

Look for:

text

```text
<<<<<<< HEAD
Your changes
=======
Incoming changes
>>>>>>> develop
```

Choose the correct code and remove the conflict markers.

Then:

bash

```bash
git add .
git commit
```

If the merge is still in progress, `git commit` completes it.

If you want to cancel the merge:

bash

```bash
git merge --abort
```

Never blindly overwrite another developer's changes.

---

# 13\. Useful Git Commands Cheat Sheet

| Task | Command |
| --- | --- |
| Check status | `git status` |
| List branches | `git branch` |
| List remote branches | `git branch -r` |
| Create branch | `git switch -c branch-name` |
| Switch branch | `git switch branch-name` |
| Pull changes | `git pull` |
| Fetch changes | `git fetch origin` |
| Stage all changes | `git add .` |
| Commit | `git commit -m "message"` |
| Push | `git push` |
| View history | `git log --oneline` |
| View all branches in history | `git log --oneline --graph --all` |
| See remote | `git remote -v` |
| Delete local branch | `git branch -d branch-name` |
| Delete remote branch | `git push origin --delete branch-name` |
| Undo staged files | `git restore --staged .` |
| Discard unstaged changes | `git restore .` |

**Warning:** `git restore .` discards uncommitted changes. Use it carefully.

---

# 14\. Git Security Rules

Never commit:

- `.env` files
- Database passwords
- Django secret keys
- API keys
- JWT secrets
- Private certificates
- Production database backups
- User-uploaded private data

Always commit:

- `requirements.txt`
- `package.json`
- Lockfiles
- Django migrations
- Dockerfiles
- Docker Compose configuration
- `.env.example`
- README documentation

If a secret is accidentally committed, removing it from the latest commit does not guarantee it is removed from Git history. Rotate the exposed credential immediately.

---

# 15\. Release Management

When development is ready for production:

1. Test `develop`.
2. Create a Pull Request from `develop` into `main`.
3. Review and approve.
4. Merge into `main`.
5. Deploy the production version.
6. Create a version tag.

Example:

bash

```bash
git switch main
git pull origin main

git tag -a v1.0.0 -m "GYMSATHI initial release"
git push origin v1.0.0
```

Version examples:

text

```text
v1.0.0
v1.1.0
v1.1.1
v2.0.0
```

---

# 16\. Golden Rules for GYMSATHI Developers

1. Always pull the latest `develop` before creating a feature branch.
2. Never work directly on `main`.
3. Never push directly to another developer's feature branch without coordination.
4. Create separate branches for separate features.
5. Write meaningful commit messages.
6. Test your changes before creating a Pull Request.
7. Never commit credentials or sensitive data.
8. Do not delete another developer's code without discussion.
9. Keep your feature branch updated.
10. Use Pull Requests for code integration.
11. Preserve Django migration files.
12. Communicate before changing shared infrastructure or database schemas.

---

# 17\. Daily Developer Routine

**Starting work:**

bash

```bash
git switch develop
git pull origin develop
git switch feature/your-feature-name
```

**During development:**

bash

```bash
git status
git add .
git commit -m "feat(scope): describe changes"
```

**Ending work:**

bash

```bash
git push
```

Create or update your Pull Request on GitHub.

---

**Official Repository:** https://github.com/swopnilshahi/GYMSATHI

**Branching Philosophy:** One shared repository, isolated feature development, reviewed integration, and stable production code.

**Remember:** Small commits, clear branches, regular synchronization, and reviewed Pull Requests make collaboration easier for every GYMSATHI developer.

