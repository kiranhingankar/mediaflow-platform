# MediaFlow Git Workflow

## 1. Branching Strategy

The project follows a feature branch workflow.

### Main Branch
- Contains reviewed and stable code.
- Direct pushes are prohibited by team policy.
- Changes are merged through pull requests.

### Feature Branch
Naming convention:
feature/<description>

Example:
feature/terraform-vpc

### Bugfix Branch
Naming convention:
bugfix/<description>

Example:
bugfix/security-group

### Hotfix Branch
Naming convention:
hotfix/<description>

Example:
hotfix/production-deployment

## 2. Commit Message Convention

Format:

<type>: <description>

Examples:

feat: add terraform vpc module
fix: correct security group ingress rule
docs: update deployment documentation
chore: update project dependencies
refactor: improve terraform module structure

## 3. Pull Request Process

1. Create a feature branch.
2. Implement changes.
3. Validate configuration.
4. Commit changes.
5. Push feature branch to GitHub.
6. Create pull request.
7. Request code review.
8. Resolve review comments.
9. Merge after approval and required checks.

## 4. Code Review Requirements

Reviewers should verify:

- Code quality.
- Security implications.
- Infrastructure impact.
- Configuration correctness.
- Documentation updates.
- Testing and validation results.

## 5. Production Protection

The main branch must be protected.

Production infrastructure changes require
review and appropriate approval.
