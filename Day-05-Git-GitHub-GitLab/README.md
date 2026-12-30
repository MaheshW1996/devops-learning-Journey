# 🚀 Day 05 - Git, GitHub and GitLab

## Learning Objectives

- Understand Version Control Systems.
- Understand Git, GitHub and GitLab.
- Learn Git architecture and workflow.
- Understand local and remote repositories.
- Learn basic and advanced Git commands.
- Understand branching and merging strategies.
- Resolve merge conflicts.
- Understand Pull Requests and Merge Requests.
- Learn Git authentication and security.
- Understand Git integration with CI/CD.
- Prepare for real-world DevOps interview questions.

---

## Topic 1: What is Version Control?

### Definition

Version Control is a system that tracks and manages changes to files over time.

It allows developers to maintain different versions of source code, collaborate with team members and recover previous versions when required.

### Why Version Control is Required

1. Track changes to source code.
2. Maintain a history of modifications.
3. Collaborate with multiple developers.
4. Recover previous versions.
5. Identify who made a particular change.
6. Manage parallel development.
7. Support automated software delivery.

### Without Version Control vs With Version Control

| Without Version Control | With Version Control |
|---|---|
| Manual file backups | Version history |
| Difficult collaboration | Parallel development |
| Difficult to track changes | Detailed change history |
| Risk of overwriting files | Controlled merging |
| Difficult recovery | Recover previous versions |

---

## Topic 2: Types of Version Control Systems

### Local Version Control System

Maintains file versions on a local computer.

### Centralized Version Control System (CVCS)

Uses a central server to store version history.

Developers connect to the central repository to collaborate.

Examples:

- Apache Subversion (SVN)
- CVS

### Distributed Version Control System (DVCS)

Developers typically maintain a local copy of the repository, including its commit history.

Many operations can be performed without connecting to a remote server.

Examples:

- Git
- Mercurial

### Centralized vs Distributed Version Control

| Centralized VCS | Distributed VCS |
|---|---|
| Central repository | Local and remote repositories |
| Many operations require server access | Many operations work offline |
| Central server dependency | Distributed repository copies |
| Examples: SVN, CVS | Examples: Git, Mercurial |

### Architecture Reference

- [Git - About Version Control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)

---

## Topic 3: What is Git?

### Definition

Git is a free and open-source distributed version control system used to track changes in files and manage source code.

Git was created by Linus Torvalds in 2005 for Linux kernel development.

### Features of Git

- Distributed architecture.
- Fast local operations.
- Branching and merging.
- Version history.
- Offline development.
- Collaboration.
- Data integrity.
- Support for automation.

### Why Git is Important in DevOps

DevOps Engineers use Git to manage:

- Application source code.
- Terraform configurations.
- Kubernetes manifests.
- Dockerfiles.
- Helm charts.
- Ansible playbooks.
- Shell scripts.
- CI/CD pipeline configurations.
- Infrastructure documentation.

Git acts as a source of truth for version-controlled configurations.

### Reference

- [Git Official Website](https://git-scm.com/)
- [Pro Git Book](https://git-scm.com/book/en/v2)

---

## Topic 4: What is GitHub?

GitHub is a cloud-based platform for hosting Git repositories and collaborating on software development.

### Features of GitHub

- Git repository hosting.
- Pull Requests.
- Code reviews.
- Issue tracking.
- GitHub Actions.
- Branch protection.
- Release management.
- Security scanning.
- Dependabot.
- Project management.

### What is GitHub Actions?

GitHub Actions is an automation platform used to create CI/CD workflows.

Workflow files are commonly stored in:

    .github/workflows/

Example:

    .github/workflows/ci.yml

### Reference

- [GitHub Documentation](https://docs.github.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

## Topic 5: What is GitLab?

GitLab is a software development and DevSecOps platform that provides Git repository hosting, CI/CD, security and collaboration capabilities.

GitLab supports hosted and self-managed deployments.

### Features of GitLab

- Git repository hosting.
- Merge Requests.
- GitLab CI/CD.
- GitLab Runners.
- Container Registry.
- Package Registry.
- Issue tracking.
- Security scanning.
- Release management.
- Deployment automation.

Some features depend on the subscription tier.

### What is GitLab CI/CD?

GitLab CI/CD automates application builds, testing and deployments.

The pipeline configuration is commonly maintained in:

    .gitlab-ci.yml

### Reference

- [GitLab Documentation](https://docs.gitlab.com/)
- [GitLab CI/CD Documentation](https://docs.gitlab.com/ci/)

---

## Topic 6: Difference Between Git, GitHub and GitLab

| Feature | Git | GitHub | GitLab |
|---|---|---|---|
| Type | Version control system | Development platform | DevSecOps platform |
| Repository management | Local and distributed | Hosted Git repositories | Hosted Git repositories |
| Internet required | Not for local operations | Required for hosted remote operations | Required for hosted remote operations |
| Code review | Not a built-in review platform | Pull Requests | Merge Requests |
| CI/CD | No built-in CI/CD platform | GitHub Actions | GitLab CI/CD |
| Pipeline execution | Not applicable | GitHub Actions Runners | GitLab Runners |
| Pipeline configuration | Not applicable | .github/workflows/ | .gitlab-ci.yml |
| Issue tracking | Not built in | GitHub Issues | GitLab Issues |

### Interview Point

Git is a version control tool.

GitHub and GitLab are platforms that use Git and provide additional collaboration, security and automation features.

---

## Topic 7: Git Architecture and Workflow

Git commonly works with four important areas.

| Area | Explanation |
|---|---|
| Working Directory | Files currently being created or modified |
| Staging Area | Changes selected for the next commit |
| Local Repository | Commit history stored locally |
| Remote Repository | Repository hosted on a remote system |

### Git Workflow

    Working Directory
           |
        git add
           |
      Staging Area
           |
       git commit
           |
     Local Repository
           |
        git push
           |
     Remote Repository

### Important Operations

| Command | Purpose |
|---|---|
| git add | Move selected changes to the staging area |
| git commit | Record staged changes in the local repository |
| git push | Send local commits to a remote repository |
| git fetch | Download remote objects and update remote-tracking references |
| git pull | Fetch and integrate remote changes |
| git clone | Create a local copy of a repository |

### Git File States

| State | Explanation |
|---|---|
| Untracked | File is not currently tracked by Git |
| Modified | Tracked file has been changed |
| Staged | Changes are selected for the next commit |
| Committed | Changes are recorded in the repository |

### Architecture Reference

- [Git Basics - Recording Changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
- [Git Basics - Getting a Git Repository](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)

---

## Topic 8: Installing and Configuring Git

### Ubuntu / Debian

    sudo apt update
    sudo apt install git

### Amazon Linux 2023

    sudo dnf install git

### Windows

Download Git from:

https://git-scm.com/downloads

Git Bash can be used to execute Git commands on Windows.

### Verify Installation

    git --version

### Configure Git Username

    git config --global user.name "Your Name"

### Configure Git Email

    git config --global user.email "your-email@example.com"

### Configure Default Branch

    git config --global init.defaultBranch main

### View Git Configuration

    git config --list

### Git Configuration Levels

| Level | Scope |
|---|---|
| System | All users on the system |
| Global | Current user |
| Local | Current repository |

### Important Note

Git username and email identify the commit author.

They are not authentication credentials for GitHub or GitLab.

Use a platform-provided private commit email if you do not want to expose your personal email publicly.

---

## Topic 9: Creating a Local Git Repository

### Step 1: Create a Directory

    mkdir git-practice
    cd git-practice

### Step 2: Initialize Git

    git init

### Step 3: Create a File

    echo "Learning Git for DevOps" > README.md

### Step 4: Check Repository Status

    git status

### Step 5: Stage the File

    git add README.md

### Step 6: Commit Changes

    git commit -m "docs: add initial README"

### Step 7: View Commit History

    git log --oneline

### What is the .git Directory?

The .git directory contains repository metadata, objects, references and configuration.

Deleting this directory from a normal standalone repository removes its local Git metadata and history.

Do not modify the .git directory manually unless you understand the consequences.

---

## Topic 10: Connecting Local and Remote Repositories

### What is a Remote Repository?

A remote repository is a Git repository accessible through another location, such as GitHub or GitLab.

### What is Origin?

Origin is the conventional default name assigned to a remote repository when cloning.

It is a name, not a special Git server.

### Create a Repository on GitHub

1. Log in to GitHub.
2. Click New repository.
3. Enter the repository name.
4. Select Public or Private.
5. Create an empty repository for this exercise.
6. Copy the repository URL.

### Connect the Local Repository

    git remote add origin https://github.com/USERNAME/REPOSITORY.git

Replace USERNAME and REPOSITORY with actual values.

### Verify Remote Repository

    git remote -v

### Rename Current Branch

    git branch -M main

### Push Local Commits

    git push -u origin main

The -u option configures the upstream branch.

After configuring the upstream, future pushes can commonly use:

    git push

### Clone an Existing Repository

    git clone https://github.com/USERNAME/REPOSITORY.git

### Clone a GitLab Repository

    git clone https://gitlab.com/USERNAME/REPOSITORY.git

---

## Topic 11: Important Git Commands

### Basic Commands

| Command | Purpose |
|---|---|
| git init | Initialize a repository |
| git clone | Clone a repository |
| git status | Display repository status |
| git add filename | Stage a specific file |
| git add . | Stage changes under the current directory |
| git commit -m "message" | Commit staged changes |
| git log | Display commit history |
| git log --oneline | Display concise commit history |
| git diff | Display unstaged changes |
| git diff --staged | Display staged changes |
| git show | Display commit information |
| git remote -v | Display remote repositories |
| git fetch | Retrieve remote updates |
| git pull | Fetch and integrate changes |
| git push | Upload local commits |
| git branch | List local branches |
| git switch | Switch branches |
| git merge | Integrate another branch |
| git stash | Temporarily store local changes |
| git tag | Manage tags |

### View Detailed Commit History

    git log --oneline --graph --decorate --all

### View Changes in a Specific File

    git diff README.md

### View a Specific Commit

    git show COMMIT_ID

Replace COMMIT_ID with the actual commit hash.

### Git Command Reference

- [Git Reference Manual](https://git-scm.com/docs)

---

## Topic 12: Git Fetch vs Git Pull

### Git Fetch

Downloads commits and updates remote-tracking references without automatically integrating them into the current branch.

    git fetch origin

Review incoming changes:

    git log HEAD..origin/main --oneline

### Git Pull

Fetches remote changes and integrates them into the current branch using the configured strategy, such as merge or rebase.

    git pull origin main

### Git Fetch vs Git Pull

| Git Fetch | Git Pull |
|---|---|
| Downloads remote updates | Downloads and integrates remote updates |
| Does not automatically change current branch contents | May change current branch contents |
| Allows review before integration | Performs integration directly |
| Useful for controlled workflows | Useful for synchronizing branches |

### Fast-Forward Only Pull

    git pull --ff-only

This prevents Git from creating a merge commit during the pull and fails if a fast-forward is not possible.

---

## Topic 13: Git Branching

### What is a Branch?

A branch is a movable reference to a commit.

Branches allow developers to work independently without directly modifying the main branch.

### Why Branching is Important

- Parallel development.
- Feature development.
- Bug fixes.
- Isolated changes.
- Controlled releases.
- Code review.

### Common Branch Names

| Branch | Purpose |
|---|---|
| main | Stable or primary code |
| develop | Integration branch in some workflows |
| feature/* | New features |
| bugfix/* | Bug fixes |
| hotfix/* | Urgent production fixes |
| release/* | Release preparation |

### List Branches

    git branch

### Create a Branch

    git branch feature/login

### Switch to a Branch

    git switch feature/login

### Create and Switch in One Command

    git switch -c feature/payment

### Traditional Alternative

    git checkout -b feature/payment

### Push a New Branch

    git push -u origin feature/payment

### Delete a Merged Local Branch

    git branch -d feature/payment

### Delete a Remote Branch

    git push origin --delete feature/payment

Delete branches only after confirming that their changes are no longer required.

### Reference

- [Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

---

## Topic 14: Git Merge

Git merge integrates changes from another branch into the current branch.

### Example

    git switch main
    git merge feature/login

### Types of Merge

| Merge Type | Explanation |
|---|---|
| Fast-forward | Moves the branch reference forward when histories have not diverged |
| Three-way merge | Combines divergent histories using a common ancestor |
| Squash merge | Combines changes into a single new commit when committed |

### Fast-Forward Only Merge

    git merge --ff-only feature/login

### Create a Merge Commit

    git merge --no-ff feature/login

### Squash Merge

    git merge --squash feature/login
    git commit -m "feat: add login functionality"

### Reference

- [Git Merge Documentation](https://git-scm.com/docs/git-merge)

---

## Topic 15: Git Merge Conflicts

### What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically reconcile changes from different histories.

A common example is when two developers modify the same lines of a file differently.

### Conflict Markers

    <<<<<<< HEAD
    Application version 1
    =======
    Application version 2
    >>>>>>> feature/update

### Steps to Resolve a Merge Conflict

1. Run git status to identify conflicting files.
2. Open the conflicting file.
3. Review both versions.
4. Select or combine the required changes.
5. Remove conflict markers.
6. Test the resolved changes.
7. Stage the resolved file.
8. Complete the merge.

### Commands

    git status
    git add README.md
    git commit

### Cancel an In-Progress Merge

    git merge --abort

This attempts to restore the pre-merge state.

### Best Practices

- Keep branches short-lived.
- Synchronize regularly with the target branch.
- Communicate with team members.
- Avoid unnecessary changes to unrelated files.
- Run automated tests after resolving conflicts.

---

## Topic 16: Git Rebase

Git rebase reapplies commits onto a different base commit.

It is commonly used to maintain a linear commit history.

### Example

    git switch feature/login
    git fetch origin
    git rebase origin/main

### Resolve Rebase Conflicts

    git status

Resolve the conflicting files, then execute:

    git add README.md
    git rebase --continue

### Cancel a Rebase

    git rebase --abort

### Git Merge vs Git Rebase

| Git Merge | Git Rebase |
|---|---|
| Preserves existing commit history | Recreates commits on a new base |
| May create a merge commit | Produces a linear history |
| Suitable for shared branches | Commonly used for private feature branches |
| Does not normally rewrite existing commits | Changes commit hashes |

### Important Best Practice

Avoid rebasing shared or published branches without coordinating with the team.

Rebasing rewrites commit history.

### Reference

- [Git Rebase Documentation](https://git-scm.com/docs/git-rebase)

---

## Topic 17: Git Reset, Revert and Restore

### Git Reset

Git reset can move the current branch reference and modify the staging area or working directory depending on the selected mode.

### Reset Types

| Command | Effect |
|---|---|
| git reset --soft HEAD~1 | Undo the last commit while keeping changes staged |
| git reset --mixed HEAD~1 | Undo the last commit and unstage changes |
| git reset --hard HEAD~1 | Undo the last commit and discard affected tracked changes |

### Git Revert

Creates a new commit that reverses the changes introduced by an existing commit.

    git revert COMMIT_ID

Git revert is generally preferred when undoing changes on shared branches.

### Git Restore

Restore unstaged changes in a tracked file:

    git restore README.md

Unstage a file while retaining working directory changes:

    git restore --staged README.md

### Reset vs Revert

| Git Reset | Git Revert |
|---|---|
| Can rewrite branch history | Preserves existing history |
| May discard local changes | Creates a new reversing commit |
| Commonly used for local corrections | Suitable for shared branch corrections |

### Important Warning

git reset --hard and git restore can discard uncommitted changes.

Always check git status and preserve important work before executing destructive commands.

---

## Topic 18: Git Stash

Git stash temporarily stores uncommitted changes so that developers can switch tasks without creating an incomplete commit.

### Stash Current Changes

    git stash

### Stash With a Message

    git stash push -m "Work in progress"

### Include Untracked Files

    git stash push -u -m "Temporary changes"

### List Stashes

    git stash list

### Apply a Stash

    git stash apply

### Apply and Remove a Stash

    git stash pop

### Remove a Specific Stash

    git stash drop stash@{0}

### Stash Apply vs Stash Pop

| git stash apply | git stash pop |
|---|---|
| Applies saved changes | Applies saved changes |
| Retains the stash entry | Removes the entry after successful application |

Stash is useful for temporary local work, but it should not replace regular commits or backups.

---

## Topic 19: Git Cherry-Pick

Git cherry-pick applies the changes introduced by a specific commit to the current branch.

### Example

    git switch main
    git cherry-pick COMMIT_ID

### Real-World Use Case

A critical bug fix exists on another branch, but the entire branch is not ready for production.

Cherry-pick allows the required commit to be applied separately.

### Cancel a Cherry-Pick

    git cherry-pick --abort

Cherry-picking can introduce conflicts and normally creates a new commit with a different hash.

---

## Topic 20: Git Tags and Releases

Git tags identify specific commits, commonly used to mark software releases.

### Create a Lightweight Tag

    git tag v1.0.0

### Create an Annotated Tag

    git tag -a v1.0.0 -m "Version 1.0.0"

Use either a lightweight or annotated tag for the same version name, not both.

### List Tags

    git tag

### Push a Tag

    git push origin v1.0.0

### Semantic Versioning

Example:

    v2.4.1

| Component | Meaning |
|---|---|
| 2 - Major | Incompatible API changes |
| 4 - Minor | Backward-compatible functionality |
| 1 - Patch | Backward-compatible bug fixes |

### DevOps Use Cases

- Application releases.
- Docker image versioning.
- Deployment tracking.
- Rollback identification.
- Release automation.

### Reference

- [Semantic Versioning](https://semver.org/)
- [Git Tag Documentation](https://git-scm.com/docs/git-tag)

---

## Topic 21: Git Reflog

Git reflog records recent updates to local references, including HEAD.

It can help recover commits that are no longer referenced by a branch.

### View Reflog

    git reflog

### Recover a Commit Using a New Branch

    git branch recovery-branch COMMIT_ID

### Important Note

Reflog is local and its entries can expire.

It is not a permanent backup mechanism.

### Reference

- [Git Reflog Documentation](https://git-scm.com/docs/git-reflog)

---

## Topic 22: Pull Requests and Merge Requests

### What is a Pull Request?

A Pull Request (PR) is a GitHub feature used to propose, review and merge changes between branches.

### What is a Merge Request?

A Merge Request (MR) is the equivalent collaboration feature in GitLab.

### Pull Request Workflow

1. Create a feature branch.
2. Modify application code.
3. Stage and commit changes.
4. Push the feature branch.
5. Create a Pull Request or Merge Request.
6. Execute CI/CD checks.
7. Perform code review.
8. Obtain required approvals.
9. Merge changes into the target branch.
10. Delete the feature branch when appropriate.

### Benefits

- Code quality.
- Peer review.
- Automated testing.
- Security validation.
- Controlled changes.
- Audit history.

### References

- [GitHub Pull Requests](https://docs.github.com/en/pull-requests)
- [GitLab Merge Requests](https://docs.gitlab.com/user/project/merge_requests/)

---

## Topic 23: Git Branching Strategies

### Git Flow

Git Flow uses multiple long-lived and temporary branches.

Common branches:

- main
- develop
- feature
- release
- hotfix

It can be suitable for projects with structured release cycles.

### GitHub Flow

A lightweight branch-based workflow.

Typical process:

1. Create a branch from main.
2. Implement changes.
3. Create a Pull Request.
4. Review and test changes.
5. Merge into main.
6. Deploy according to the release process.

### Trunk-Based Development

Developers integrate small changes frequently into a shared primary branch.

Feature branches, when used, are generally short-lived.

Feature flags can help separate code integration from feature release.

### Comparison

| Strategy | Characteristics |
|---|---|
| Git Flow | Multiple branches and structured releases |
| GitHub Flow | Simple feature branch and PR workflow |
| Trunk-Based Development | Frequent integration and short-lived branches |

### DevOps Perspective

Choose a branching strategy based on team size, release frequency, testing maturity and deployment requirements.

There is no single branching strategy suitable for every organization.

### References

- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Trunk-Based Development](https://trunkbaseddevelopment.com/)

---

## Topic 24: Git Authentication and Security

### Common Authentication Methods

| Method | Purpose |
|---|---|
| Personal Access Token | Authenticated HTTPS or API access |
| SSH Key | Key-based Git authentication |
| Credential Manager | Secure local credential management |
| Deploy Key | Repository-specific SSH access |
| GitHub App | Application and automation access |
| CI Job Token | Scoped GitLab pipeline authentication |

### Personal Access Token (PAT)

A PAT is a credential that can provide scoped access to repositories and APIs.

### PAT Best Practices

- Use minimum required permissions.
- Configure expiration.
- Rotate tokens when required.
- Store tokens securely.
- Never commit tokens to repositories.
- Prefer short-lived credentials where supported.

### Generate an SSH Key

    ssh-keygen -t ed25519 -C "your-email@example.com"

### View the Public Key

    cat ~/.ssh/id_ed25519.pub

Add the public key to your GitHub or GitLab account.

Never share the private key:

    ~/.ssh/id_ed25519

### Test GitHub SSH Authentication

    ssh -T git@github.com

### Test GitLab SSH Authentication

    ssh -T git@gitlab.com

Verify the platform's SSH host key fingerprint when connecting for the first time.

### Clone Using SSH

    git clone git@github.com:USERNAME/REPOSITORY.git

### References

- [GitHub Authentication](https://docs.github.com/en/authentication)
- [GitLab SSH Keys](https://docs.gitlab.com/user/ssh/)

---

## Topic 25: What is .gitignore?

The .gitignore file specifies intentionally untracked files that Git should ignore.

### Common Examples

    *.pem
    *.key
    .env
    .env.*
    !.env.example
    *.log
    node_modules/
    __pycache__/
    .venv/
    target/
    .terraform/
    *.tfstate
    *.tfstate.*
    *.tfplan

### Why .gitignore is Important

- Prevent accidental secret exposure.
- Exclude generated files.
- Exclude dependency directories.
- Exclude temporary files.
- Maintain a clean repository.

### Important Note

Adding a file to .gitignore does not remove a file that is already tracked.

To stop tracking a file while retaining the local copy:

    git rm --cached filename

Then commit the change.

If a secret has already been committed, removing the file does not remove it from previous commits.

Revoke or rotate exposed credentials immediately and follow the appropriate repository history cleanup process.

### Terraform Best Practice

Commit the Terraform dependency lock file:

    .terraform.lock.hcl

Do not commit Terraform state files containing sensitive information.

### Reference

- [Gitignore Documentation](https://git-scm.com/docs/gitignore)

---

## Topic 26: Git Integration with CI/CD

Git repositories are commonly used as the starting point for CI/CD pipelines.

### Typical CI/CD Workflow

    Developer
        |
    Git Commit and Push
        |
    GitHub / GitLab Repository
        |
    CI/CD Pipeline Trigger
        |
    Build
        |
    Automated Testing
        |
    Security Scanning
        |
    Artifact / Container Registry
        |
    Deployment
        |
    Monitoring and Feedback

### Common Pipeline Triggers

- Push events.
- Pull Requests.
- Merge Requests.
- Scheduled execution.
- Manual execution.
- Release tags.

### GitHub Actions Example

File location:

    .github/workflows/ci.yml

Example workflow:

    name: Basic CI

    on:
      push:
        branches: [main]
      pull_request:
        branches: [main]

    permissions:
      contents: read

    jobs:
      build:
        runs-on: ubuntu-latest

        steps:
          - name: Checkout repository
            uses: actions/checkout@v4

          - name: Run CI
            run: echo "CI pipeline executed successfully"

This is a basic demonstration workflow, not a complete application build pipeline.

### GitLab CI/CD Example

File location:

    .gitlab-ci.yml

Example pipeline:

    image: alpine:3.22

    stages:
      - build
      - test

    build_job:
      stage: build
      script:
        - echo "Building application"

    test_job:
      stage: test
      script:
        - echo "Testing application"

A compatible GitLab Runner must be available.

The action and container image versions are illustrative. Review supported versions and security updates before production use.

### GitHub Actions vs GitLab CI/CD

| GitHub Actions | GitLab CI/CD |
|---|---|
| Workflow YAML files | .gitlab-ci.yml |
| Jobs and steps | Stages and jobs |
| GitHub Actions Runners | GitLab Runners |
| GitHub Secrets | GitLab CI/CD Variables |
| GitHub Environments | GitLab Environments |
| Pull Request triggers | Merge Request pipelines |

### References

- [GitHub Actions](https://docs.github.com/en/actions)
- [GitLab CI/CD](https://docs.gitlab.com/ci/)

---

## Topic 27: How CI/CD Securely Accesses AWS

A GitHub Actions or GitLab CI/CD pipeline may need AWS permissions to create infrastructure using Terraform or deploy applications.

### Traditional Approach

Store AWS access keys as pipeline secrets.

This introduces risks associated with long-lived credentials and credential rotation.

### Recommended Approach - OIDC

OIDC stands for OpenID Connect.

GitHub Actions and GitLab CI/CD can use OIDC federation to obtain temporary AWS credentials.

### Secure Authentication Workflow

    GitHub Actions / GitLab CI/CD
                |
          OIDC ID Token
                |
       AWS Security Token Service
                |
          Assume IAM Role
                |
       Temporary AWS Credentials
                |
       Terraform / AWS Deployment

### AWS Configuration Requirements

1. Configure the appropriate OIDC identity provider.
2. Create an IAM role.
3. Configure the IAM role trust policy.
4. Restrict trusted repository, project, branch or environment identities.
5. Attach minimum required IAM permissions.
6. Configure the pipeline to request an OIDC token.
7. Exchange the token for temporary AWS credentials.

### Benefits of OIDC

- No long-lived AWS access keys in Git repositories.
- Temporary AWS credentials.
- Fine-grained access control.
- Reduced credential management.
- Improved security and auditability.

OIDC provides identity federation. The AWS IAM role and its policies determine which AWS actions are permitted.

### References

- [GitHub Actions OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- [GitLab OIDC with AWS](https://docs.gitlab.com/ci/cloud_services/aws/)
- [AWS IAM Identity Providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html)

---

## Topic 28: Dependency Management Using GitHub and GitLab

Application dependencies may become outdated, vulnerable or unsupported.

### Common Dependency Files

| Technology | Dependency Files |
|---|---|
| Node.js | package.json, package-lock.json |
| Python | requirements.txt, pyproject.toml |
| Java Maven | pom.xml |
| Java Gradle | build.gradle |
| Go | go.mod, go.sum |
| Terraform | .terraform.lock.hcl |

### Dependabot

Dependabot is a GitHub feature that helps identify vulnerable dependencies and automate supported dependency updates.

Configuration file:

    .github/dependabot.yml

### Renovate

Renovate is an automated dependency update tool that supports platforms including GitHub and GitLab.

### Dependency Update Workflow

1. Detect outdated or vulnerable dependencies.
2. Identify available updates.
3. Create an automated PR or MR.
4. Execute CI/CD tests.
5. Review compatibility and security impact.
6. Approve and merge changes.
7. Deploy through the normal release process.

### Best Practices

- Maintain dependency manifests and lock files.
- Scan dependencies for vulnerabilities.
- Automate dependency update proposals.
- Test updates before deployment.
- Replace unsupported dependencies.
- Avoid uncontrolled production upgrades.

### References

- [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot)
- [Renovate Documentation](https://docs.renovatebot.com/)

---

## Topic 29: Repository Security Best Practices

1. Protect the main branch.
2. Require Pull Requests or Merge Requests.
3. Require appropriate code review approvals.
4. Require successful CI/CD checks.
5. Restrict direct pushes to protected branches.
6. Restrict force pushes.
7. Enable multi-factor authentication.
8. Use least-privilege repository permissions.
9. Enable secret scanning where available.
10. Scan dependencies for vulnerabilities.
11. Use temporary credentials for cloud deployments.
12. Review third-party CI/CD actions.
13. Avoid storing sensitive information in source code.
14. Maintain repository access and audit controls.

### What is CODEOWNERS?

CODEOWNERS defines individuals or teams responsible for specific files or directories.

Example:

    /terraform/ @platform-team
    /kubernetes/ @devops-team

Replace the example owners with actual platform-supported user or team identifiers.

CODEOWNERS can be combined with branch protection or approval rules to require relevant reviews.

### References

- [GitHub Repository Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets)
- [GitLab Protected Branches](https://docs.gitlab.com/user/project/repository/branches/protected/)

---

## Topic 30: Git Commit Message Best Practices

Use meaningful commit messages that explain the purpose of changes.

### Conventional Commit Types

| Type | Purpose |
|---|---|
| feat | New functionality |
| fix | Bug fix |
| docs | Documentation changes |
| refactor | Code restructuring |
| test | Test changes |
| chore | Maintenance tasks |
| ci | CI/CD configuration changes |
| build | Build system changes |
| perf | Performance improvements |
| revert | Revert previous changes |

### Examples

    git commit -m "feat: add application health check"

    git commit -m "fix: resolve deployment failure"

    git commit -m "docs: update DevOps learning notes"

    git commit -m "ci: configure automated testing"

    git commit -m "chore: update application dependencies"

### Reference

- [Conventional Commits](https://www.conventionalcommits.org/)

---

## Topic 31: Hands-on Git Project

### Project: DevOps Repository Management

Objective:

Practice a complete Git workflow using a local repository and GitHub.

### Step 1: Clone Your Repository

    git clone https://github.com/USERNAME/devops-learning-Journey.git

    cd devops-learning-Journey

### Step 2: Create a Feature Branch

    git switch -c feature/git-practice

### Step 3: Create a Practice Directory

    mkdir -p git-practice

### Step 4: Create a File

    echo "Git hands-on practice" > git-practice/notes.txt

### Step 5: Review Changes

    git status

### Step 6: Stage Changes

    git add git-practice/notes.txt

### Step 7: Commit Changes

    git commit -m "docs: add Git hands-on practice"

### Step 8: Push the Feature Branch

    git push -u origin feature/git-practice

### Step 9: Create a Pull Request

Open GitHub and create a Pull Request from feature/git-practice into main.

### Step 10: Review and Merge

Review the changes and merge the Pull Request after required checks and approvals.

### Step 11: Synchronize Local Main Branch

    git switch main
    git pull --ff-only origin main

### Step 12: Delete the Local Feature Branch

    git branch -d feature/git-practice

If a squash merge was used, Git may not consider the original feature branch merged. Verify that its changes are present before deleting it.

### Step 13: Verify Commit History

    git log --oneline --graph --all

---

## Topic 32: Real-World DevOps Troubleshooting Scenarios

### Scenario 1: Accidentally Committed Incorrect Code

For a shared branch:

    git revert COMMIT_ID

Review, test and push the reverting commit through the approved workflow.

### Scenario 2: Push Rejected - Non-Fast-Forward

Possible cause:

The remote branch contains commits that are not integrated into the local branch.

Troubleshooting:

    git fetch origin
    git status
    git log --oneline --graph --all

Integrate the remote changes using the team's approved merge or rebase strategy.

Do not force push to main.

### Scenario 3: Authentication Failed

Check:

- Remote repository URL.
- PAT validity and permissions.
- SSH key configuration.
- Repository access permissions.
- Credential manager configuration.

Commands:

    git remote -v
    ssh -T git@github.com

### Scenario 4: Merge Conflict

    git status

Resolve the conflicting files, test the changes and complete the merge.

### Scenario 5: Accidentally Deleted a Local Branch

    git reflog

Identify the required commit and recover it:

    git branch recovery-branch COMMIT_ID

### Scenario 6: Secret Committed to GitHub

1. Revoke or rotate the exposed credential immediately.
2. Investigate unauthorized usage.
3. Remove the secret from current files.
4. Coordinate repository history cleanup if required.
5. Update .gitignore.
6. Enable preventive security controls.

Simply deleting the secret in a new commit is not sufficient.

### Scenario 7: Need to Apply a Specific Production Bug Fix

Use cherry-pick to apply the required commit to the appropriate branch.

    git cherry-pick COMMIT_ID

Review and test the change before deployment.

### Scenario 8: Need to Switch Branches With Uncommitted Changes

    git stash push -u -m "Temporary work"
    git switch main

Return to the original branch and restore the changes:

    git switch feature/login
    git stash pop

### Scenario 9: Pipeline Fails After Dependency Update

- Review pipeline logs.
- Identify the updated dependency.
- Check compatibility and release notes.
- Fix the compatibility issue or revert the update.
- Run automated tests before merging again.

### Scenario 10: Pipeline Cannot Create AWS Infrastructure

Check:

- OIDC provider configuration.
- IAM role trust policy.
- Repository and branch restrictions.
- Token audience.
- IAM permissions.
- Pipeline authentication logs.
- AWS CloudTrail events.

Avoid granting administrator permissions simply to resolve an access-denied error.

---

## Topic 33: Git Interview Questions and Answers

### Q1. What is Git?

Git is a distributed version control system used to track file changes and support collaborative development.

### Q2. What is the difference between Git and GitHub?

Git is a version control system.

GitHub is a platform that hosts Git repositories and provides collaboration and automation features.

### Q3. What is the difference between GitHub and GitLab?

Both platforms host Git repositories and provide code review, security and CI/CD capabilities.

GitHub uses GitHub Actions, while GitLab provides GitLab CI/CD.

### Q4. What is a staging area?

The staging area contains the changes selected for the next commit.

### Q5. What is the difference between git add and git commit?

git add stages changes.

git commit records staged changes in the local repository.

### Q6. What is the difference between git commit and git push?

git commit records changes locally.

git push transfers commits to a remote repository.

### Q7. What is the difference between git fetch and git pull?

git fetch retrieves remote updates without automatically integrating them into the current branch.

git pull fetches and integrates remote changes.

### Q8. What is a Git branch?

A branch is a movable reference to a commit that supports independent development.

### Q9. What is HEAD in Git?

HEAD normally points to the currently checked-out branch.

In a detached HEAD state, it points directly to a commit.

### Q10. What is the difference between git merge and git rebase?

Merge integrates histories while preserving existing commits.

Rebase reapplies commits onto a new base and changes their hashes.

### Q11. What is a merge conflict?

A merge conflict occurs when Git cannot automatically reconcile changes.

### Q12. What is the difference between git reset and git revert?

Reset can rewrite branch history.

Revert creates a new commit that reverses an existing commit's changes.

### Q13. What is git stash?

Git stash temporarily stores local uncommitted changes.

### Q14. What is git cherry-pick?

Git cherry-pick applies changes introduced by a selected commit to the current branch.

### Q15. What is a Git tag?

A tag identifies a specific Git object, commonly a commit representing a software release.

### Q16. What is a Pull Request?

A Pull Request proposes changes for review and integration into a target branch.

### Q17. What is the difference between PR and MR?

Pull Request is GitHub terminology.

Merge Request is GitLab terminology.

Both support reviewing and merging proposed changes.

### Q18. What is .gitignore?

It defines intentionally untracked files and patterns that Git should ignore.

### Q19. What is git reflog?

Git reflog records recent local reference updates and can help recover commits.

### Q20. What is a detached HEAD?

A detached HEAD occurs when HEAD points directly to a commit instead of a branch.

Create a branch if you want to retain new commits made in this state.

### Q21. What is the difference between clone and fork?

Clone creates a local repository copy.

Fork creates a separate repository on a hosting platform, typically linked to the original repository.

### Q22. What is a protected branch?

A protected branch restricts operations such as direct pushes, force pushes or merges without required approvals.

### Q23. How do you undo the last commit without losing changes?

For a local commit:

    git reset --soft HEAD~1

This retains the changes in the staging area.

### Q24. How do you recover a deleted commit?

Use git reflog to locate the commit and create a recovery branch if the commit is still available.

### Q25. How do you view commit history?

    git log --oneline --graph --all

### Q26. How do you identify who modified a particular line?

    git blame filename

Git blame identifies the commit associated with each line in the selected file version.

### Q27. What is git bisect?

Git bisect uses a binary search through commit history to identify a commit that introduced a problem.

### Q28. How do you manage secrets in Git repositories?

Use secret managers, protected CI/CD secrets and temporary credentials.

Never commit passwords, tokens or private keys.

### Q29. How does Git trigger CI/CD pipelines?

GitHub and GitLab can trigger pipelines based on events such as pushes, Pull Requests, Merge Requests and release tags.

### Q30. How can GitHub Actions securely create AWS infrastructure?

Use OIDC federation to assume an AWS IAM role and obtain temporary credentials with the required infrastructure permissions.

### Q31. How do you manage outdated application dependencies?

Use dependency manifests, lock files, vulnerability scanning and automated update tools such as Dependabot or Renovate.

Validate updates through CI/CD before merging.

### Q32. What is a GitHub Actions Runner or GitLab Runner?

A runner is an execution environment that processes CI/CD jobs.

Runners can be platform-hosted or self-hosted.

### Q33. What is the difference between git push --force and --force-with-lease?

Force push can overwrite remote branch history.

Force-with-lease checks the expected remote reference before updating it, reducing the risk of overwriting unexpected changes.

Both can rewrite remote history and require caution.

### Q34. What is GitOps?

GitOps is an operational approach that uses version-controlled declarative configurations as the desired state of a system.

Automated reconciliation tools such as Argo CD and Flux help synchronize the actual environment with the desired state.

---

## Hands-on Practice Checklist

- [ ] Install Git.
- [ ] Configure username and email.
- [ ] Initialize a local repository.
- [ ] Create and commit files.
- [ ] Create a GitHub repository.
- [ ] Create a GitLab repository.
- [ ] Configure SSH authentication.
- [ ] Clone a repository.
- [ ] Push and pull changes.
- [ ] Practice git fetch.
- [ ] Create feature branches.
- [ ] Merge branches.
- [ ] Create and resolve a merge conflict.
- [ ] Practice Git rebase.
- [ ] Practice Git stash.
- [ ] Practice Git reset and revert in a test repository.
- [ ] Practice Git cherry-pick.
- [ ] Create Git tags.
- [ ] Practice Git reflog.
- [ ] Create a Pull Request.
- [ ] Create a Merge Request.
- [ ] Configure branch protection.
- [ ] Create a .gitignore file.
- [ ] Create a basic GitHub Actions workflow.
- [ ] Create a basic GitLab CI/CD pipeline.
- [ ] Understand OIDC authentication.
- [ ] Understand automated dependency management.

---

## Key Takeaways

- Git is a distributed version control system.
- GitHub and GitLab provide repository hosting and collaboration.
- Branching enables independent development.
- Pull Requests and Merge Requests improve code quality.
- Git merge and rebase support different integration workflows.
- Git revert is useful for undoing shared changes safely.
- Git repositories are foundational to CI/CD automation.
- OIDC provides secure cloud identity federation.
- Dependency automation improves application maintainability.
- Repository security is a core DevOps responsibility.

---

## Learning Resources

### Course Reference

- [Abhishek Veeramalla - YouTube Channel](https://www.youtube.com/@AbhishekVeeramalla)

### Git Resources

- [Git Official Website](https://git-scm.com/)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [Git Command Reference](https://git-scm.com/docs)
- [Learn Git Branching - Interactive Practice](https://learngitbranching.js.org/)

### GitHub Resources

- [GitHub Documentation](https://docs.github.com/)
- [GitHub Skills](https://skills.github.com/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Security](https://docs.github.com/en/code-security)

### GitLab Resources

- [GitLab Documentation](https://docs.gitlab.com/)
- [GitLab CI/CD](https://docs.gitlab.com/ci/)
- [GitLab SSH Authentication](https://docs.gitlab.com/user/ssh/)

### Additional Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [Trunk-Based Development](https://trunkbaseddevelopment.com/)
- [Renovate Documentation](https://docs.renovatebot.com/)

---

**Learning | Practicing | Sharing 🚀**
