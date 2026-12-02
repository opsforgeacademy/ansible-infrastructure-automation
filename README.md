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
These are local simulation checks, not proof of production readiness. Actual merge-conflict practice is documented in Incident 3; branch protection remains future work.


## Incident 3: Actual Git merge conflict and validation failure

### Scenario
Both developers branched from main (8081). Developer A pushed 9090; Developer B pushed 8082 (commit 98e58cb). A merge on Developer A reproduced a conflict. The exercise continued on lab/integration to preserve both feature branches.

```mermaid
flowchart TD
 M[Main: 8081] --> A[Developer A: 9090]
 M --> B[Developer B: 8082]
 A --> I[Integration branch]
 B --> I
 I --> C[Same-line conflict]
 C --> R[Resolve to 9090]
 R --> V[Git and Ansible validation]
 V --> K[Local merge commit ebe0529]
```

### Authentication troubleshooting
Commit initially failed due to missing author identity; configuring name and email resolved it. HTTPS push encountered invalid credentials and HTTP 403 before succeeding. Exact permission correction was not verified. Author identity is separate from authentication; use least-privilege credentials and never commit tokens.

### RCA and investigation
Both developers changed the same line differently. Git cannot determine the correct business configuration. Fetch updates remote-tracking refs; pull also integrates changes according to configuration.
```bash
git fetch origin
git status
git diff
git ls-files -u
git show :1:vars/staging.yml
git show :2:vars/staging.yml
git show :3:vars/staging.yml
```
Observed stages: 1 base (8081), 2 ours (9090), 3 theirs (8082). The hashes are blob IDs. Use git merge --abort to cancel an unfinished merge; with a clean pre-merge tree this restores the previous state.

### Resolution and validation incident
On lab/integration created from Developer A, merge origin/lab/developer-b. The simulated decision retained 9090. Manually remove conflict markers and stage the file. The first staged check failed with `vars/staging.yml:4: leftover conflict marker`. Correcting and staging again cleared the check. Git add marks resolution but does not guarantee correctness.
```bash
git add vars/staging.yml
git diff --cached --check
git status
ansible-playbook -i inventory.ini reusable_lab.yml --syntax-check -e target_env=staging
ansible-playbook -i inventory.ini reusable_lab.yml -e target_env=staging
git commit -m "Resolve staging port conflict between Developer A and B"
```
Verified syntax check and runtime: staging port 9090, ok=2 changed=0 unreachable=0 failed=0. Local merge commit ebe0529 created, working tree clean. Main configuration remains 8081. Integration push not confirmed. No actual Nginx deployment.

### History and recovery
Merge commits preserve both parents even if the resulting tree matches one parent.
```bash
git show --no-patch --pretty=raw HEAD
git log --graph --oneline --all
git diff HEAD^1 HEAD
git diff HEAD^2 HEAD
git show 98e58cb:vars/staging.yml
```
HEAD^2 denotes the second parent, not two generations back. Historical configuration can be retrieved read-only. For a future approved port change, edit the specific line, review, test and create a new commit. Restoring a whole historical file may overwrite unrelated changes. Recovery was discussed, not executed.

### Prevention
Coordinate overlapping tickets, use feature branches, peer review, protected main and CI checks. Check staged diffs for markers and whitespace, scan relevant files for residual markers, lint YAML, run syntax and runtime tests, and confirm the desired configuration with the owner. CI and branch protection are not implemented. Rebase and PR practice deferred.


## Progress
- [x] Inventory, ad hoc commands, playbooks, register, debug, when, assert
- [x] Variables and extra-variable precedence
- [x] Dynamic variable selection: development and staging practical verification
- [x] Git collaboration: identical untracked file synchronization
- [x] Actual Git merge conflict, marker detection and local merge validation
- [ ] Production execution output and pre-validation improvement
- [ ] Inventory group_vars and host_vars
- [ ] Facts, loops and dictionaries
- [ ] Packages, services, files and permissions
- [ ] Roles, templates and handlers
- [ ] Error handling, Vault, idempotency
- [ ] CI/CD, tests and incident simulation

## Security
Public learning repository: never commit credentials, private keys, office configurations or real infrastructure identifiers. Production architecture and CI/CD are future work, not implemented yet.
