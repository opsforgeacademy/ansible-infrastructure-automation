# Ansible Infrastructure Automation

A hands-on portfolio project for building reusable, multi-environment infrastructure automation. All current labs run locally and simulate deployment; they do not install Nginx.

## Business problem
Avoid duplicated playbooks, configuration drift and manual environment selection errors.

## Current architecture

```mermaid
flowchart TD
  A[Engineer / future CI pipeline] -->|target_env extra variable| B[Reusable Ansible playbook]
  B --> C{Select variable file}
  C --> D[Development: 8080]
  C --> P[Production: 80]
  C --> S[Staging: 8081]
  D --> V[Display and validate configuration]
  P --> V
  S --> V
  V --> L[Local managed node simulation]
```

## Repository layout
```text
inventory.ini
variables_lab.yml
reusable_lab.yml
vars/
  development.yml
  production.yml
  staging.yml
.gitignore
README.md
```

## Prerequisites
Linux or WSL, Python 3 at /usr/bin/python3 (adjust inventory if needed), Git and ansible-core.

## Revision guide
| Concept | Explanation |
|---|---|
| Inventory | Defines managed hosts and connection settings |
| Control node | Runs Ansible and orchestrates tasks |
| Module | Implements a task, such as command or debug |
| register | Stores a task result dictionary, including stdout and rc when provided |
| changed_when | Controls whether a task reports changed |
| when | Conditionally executes or skips a task |
| assert | Fails a task when a required condition is false; all listed conditions must pass |
| vars | Defines play variables |
| -e | Extra variables override play variables for the current run |
| vars_files | Loads external YAML configuration |
| Jinja2 | Resolves expressions such as `{{ target_env }}` |
| in | Checks membership in a collection |

Avoid reserved variable names such as environment. Use deployment_env instead. Syntax checks do not guarantee runtime correctness.

## Lab 1: Variables and precedence
```bash
ansible-playbook -i inventory.ini variables_lab.yml --syntax-check
ansible-playbook -i inventory.ini variables_lab.yml
ansible-playbook -i inventory.ini variables_lab.yml -e "deployment_env=production"
```
The learner verified the normal run (ok=2, changed=0, failed=0) and the intentional override failure (ok=1, failed=1). Extra vars do not rewrite YAML.

## Lab 2: Dynamic variable selection
```bash
ansible-playbook -i inventory.ini reusable_lab.yml -e "target_env=development"
ansible-playbook -i inventory.ini reusable_lab.yml -e "target_env=production"
ansible-playbook -i inventory.ini reusable_lab.yml -e "target_env=staging"
```
Development (8080) and staging (8081) verified: ok=2, changed=0, failed=0. Production (80) output not yet verified. target_env selects the file; deployment_env identifies its configuration. The assertion checks membership and matching identity, not file existence. File loading happens before task validation. For production, validate untrusted selectors before dynamic file inclusion and restrict extra variables and deployment permissions.

## Incident 1: Missing staging configuration

Before staging.yml was added, staging execution failed in the first debug task with `application_name is undefined` (ok=0, failed=1). The assertion was never reached. Adding staging.yml with deployment_env: staging, application_name: nginx and application_port: 8081 resolved the incident without changing the playbook. Preventive improvement: validate the selector before loading configuration and validate required variables before consuming them. This improvement is pending.

## Incident 2: Concurrent changes to the same file (Git collaboration)

### Problem statement and observed result
Two contributors independently created vars/staging.yml. One committed directly to remote main; the other had an untracked local file. After fetching, local main was two commits behind origin/main. The files were identical (diff returned no output). The learner backed up the local file, fast-forwarded and verified a clean, synchronized working tree. This was an untracked-file collision risk, not an actual merge conflict.

```mermaid
flowchart TD
  A[Concurrent changes] --> B[Inspect status and fetch]
  B --> C{Local file untracked?}
  C -->|Yes| D[Compare local and remote content]
  D --> E[Preserve local file outside repo]
  E --> F[Fast-forward if possible]
  F --> G[Reconcile differences on feature branch]
  C -->|No| H[Preserve local edits and inspect branch history]
  H --> I[Merge or rebase per team policy]
  I --> J[Resolve conflicts with owners]
  G --> K[Test and review]
  J --> K
  K --> L[Pull request and CI]
```

### Diagnose without overwriting work
```bash
git status
git fetch origin
git branch -vv
git log --oneline --graph --all -15
git show origin/main:vars/staging.yml | diff - vars/staging.yml
```
The last command compares the remote-tracking file with the working copy (assuming both exist). No output and exit status zero indicate identical content.

### Case A: identical untracked file (verified lab)
With no other pending changes and main able to fast-forward:
```bash
backup_dir=$(mktemp -d)
mv vars/staging.yml "$backup_dir/staging.yml"
git pull --ff-only
git status
git ls-files vars/staging.yml
```
Keep the backup until synchronization is verified. No duplicate commit is necessary.

### Case B: different untracked file (hypothetical)
Preserve the local file outside the repository as above. Fast-forward main if possible, create a feature branch, compare the backup with the tracked file, and reconcile the differences with the other contributor and application owner. Do not blindly restore the backup over the remote version. Test and submit a pull request.

### Case C: conflicting committed changes (hypothetical)
Work on a feature branch with a clean working tree; commit or safely stash pending edits first (use -u if untracked files must be included). Fetch and merge origin/main into the feature branch, or rebase if team policy permits. Inspect git status and conflict markers, discuss the correct desired configuration, edit the file, remove markers, and stage the resolution. Use git commit to finish a conflicted merge or git rebase --continue for a rebase. Use git merge --abort or git rebase --abort if the respective operation needs to be abandoned. Test before publishing. Do not rebase shared published history without coordination.

### Recommended team workflow (not enforced in this lab)
```bash
git switch main
git pull --ff-only
git switch -c feature/staging-configuration
# Edit and test the configuration
git add vars/staging.yml
git commit -m "Update staging configuration"
git fetch origin
git merge origin/main
# Resolve conflicts if needed and rerun tests
git push -u origin feature/staging-configuration
```
Open a pull request; require peer review and CI checks before merging. Protect main and use CODEOWNERS for critical infrastructure where appropriate. Avoid routine force pushes, git reset --hard and git clean -fd. Git can merge nonoverlapping edits but cannot determine whether the combined configuration is operationally correct.

### Validation
```bash
ansible-playbook -i inventory.ini reusable_lab.yml --syntax-check -e target_env=staging
ansible-playbook -i inventory.ini reusable_lab.yml -e target_env=staging
git diff --check
```
These are local simulation checks, not proof of production readiness. Actual merge-conflict practice and branch protection are future work.

## Progress
- [x] Inventory, ad hoc commands, playbooks, register, debug, when, assert
- [x] Variables and extra-variable precedence
- [x] Dynamic variable selection: development and staging practical verification
- [x] Git collaboration: identical untracked file synchronization
- [ ] Production execution output and pre-validation improvement
- [ ] Inventory group_vars and host_vars
- [ ] Facts, loops and dictionaries
- [ ] Packages, services, files and permissions
- [ ] Roles, templates and handlers
- [ ] Error handling, Vault, idempotency
- [ ] CI/CD, tests and incident simulation

## Security
Public learning repository: never commit credentials, private keys, office configurations or real infrastructure identifiers. Production architecture and CI/CD are future work, not implemented yet.
