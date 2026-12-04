# GitHub Actions Interview Notes

A concise reference for GitHub Actions architecture, jobs, execution order, failure handling, triggers, and permissions.

## 1. Explain GitHub Actions architecture

![GitHub Actions Architecture](images/github-actions.png)

**Interview answer:** GitHub Actions is an event-driven automation platform. When an event such as a push or pull request occurs, GitHub evaluates workflow files in `.github/workflows/` and starts matching workflows. A workflow contains jobs, each assigned to a GitHub-hosted or self-hosted runner. The runner executes the job's steps and reports results and logs to GitHub. Job dependencies can be controlled with `needs`.

**Typical CI/CD flow:**

1. Developer pushes code to a GitHub repository.
2. An event triggers a workflow (`on: push`, for example).
3. GitHub schedules eligible jobs on runners.
4. Runners check out code, install dependencies, run tests and security scans, and build artifacts.
5. After validation, a deployment job can deploy to AWS Lambda or ECS.
6. GitHub displays the workflow status and logs.

**Core components:**

| Component | Meaning | Example |
| --- | --- | --- |
| Event | GitHub activity that can trigger automation | `push`, `pull_request` |
| Workflow | Automation definition in YAML | `ci.yml` |
| Job | Group of steps executed on a runner | `build`, `test`, `deploy` |
| Runner | Machine executing a job | `ubuntu-latest`, self-hosted EC2 |
| Step | Individual task inside a job | Run `pytest` |
| Action | Reusable component invoked in a step | `actions/checkout@v4` |

## 2. What is the difference between a job and a step?

| Job | Step |
| --- | --- |
| Collection of steps | Individual task within a job |
| Runs on an assigned runner | Runs on the job's runner |
| Independent jobs can run in parallel | Steps within a job run sequentially |
| Dependencies are defined with `needs` | Order follows the `steps` list |
| Example: `test` job | Example: install Python, run `pytest` |

**Interview answer:** A job is a group of steps executed on a runner. A step is an individual command or reusable action within that job. Independent jobs can run in parallel, but steps in one job run sequentially.

## 3. Can multiple jobs run in parallel?

**Yes.** By default, independent jobs can run in parallel when sufficient runners and concurrency capacity are available.

```yaml
jobs:
  unit-test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run unit tests"

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run security scan"
```

These two jobs are independent, so they can run at the same time.

## 4. How do you execute jobs sequentially?

**Interview answer:** Use the **`needs`** keyword to define dependencies between jobs. For example, `test` starts after `build` succeeds, and `deploy` starts after `test` succeeds.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Test"

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy"
```

**Order:** Build → Test → Deploy.

## 5. What happens when a job fails?

**Interview answer:** When a job fails, GitHub marks it as failed. Subsequent steps in that job are skipped by default, and downstream jobs depending on it through `needs` are also skipped by default. Independent jobs can continue running, and the overall workflow normally finishes with a failed status.

| Item | Default behavior |
| --- | --- |
| Failed job | Marked as failed |
| Remaining steps in failed job | Skipped |
| Dependent jobs | Skipped |
| Independent jobs | Continue |
| Overall workflow | Usually failed |

A notification or cleanup job can run even after a dependency fails by using an explicit condition such as `if: ${{ always() }}`.

## 6. What is the difference between `workflow_dispatch` and `workflow_call`?

| Feature | `workflow_dispatch` | `workflow_call` |
| --- | --- | --- |
| **Purpose** | Manually trigger a workflow | Define a reusable workflow |
| **Triggered by** | GitHub UI, CLI, or API | Another GitHub Actions workflow |
| **Execution** | On manual request | When invoked by a caller workflow |
| **Inputs** | Supports user-provided inputs | Supports typed inputs from caller |
| **Secrets** | Uses available workflow secrets | Can receive secrets from caller |
| **Use case** | Manual AWS ECS deployment | Shared Python CI/CD checks across repositories |
| **Syntax** | `on: workflow_dispatch` | `on: workflow_call` |

**Interview answer:** `workflow_dispatch` is used for manually running workflows, such as a production deployment. `workflow_call` makes a workflow reusable so other workflows can call it, reducing duplicate CI/CD configuration.

**Manual trigger example:**

```yaml
on:
  workflow_dispatch:
```

**Reusable workflow definition:**

```yaml
on:
  workflow_call:
```

**Caller job example:**

```yaml
jobs:
  shared-ci:
    uses: ./.github/workflows/reusable-ci.yml
```

## 7. How do you restrict workflow permissions?

**Interview answer:** We restrict GitHub Actions workflow permissions using the **`permissions`** keyword, which controls access granted to the automatically provided **`GITHUB_TOKEN`**. We follow least privilege and grant only the permissions each workflow or job needs. Permissions can be set at the workflow level or overridden at the job level.

### Workflow-level permissions

```yaml
name: CI Pipeline

on: push

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Run CI checks"
```

This gives jobs read access to repository contents through `GITHUB_TOKEN`, unless a job overrides the permissions.

### Job-level permissions

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - run: echo "Authenticate to AWS with OIDC and deploy"
```

- `contents: read`: Read repository code.
- `contents: write`: Modify repository contents, when permitted by other repository rules.
- `id-token: write`: Request an OIDC token; AWS access still depends on IAM trust and permission policies.
- `security-events: write`: Upload supported code-scanning results, such as SARIF.
- `permissions: {}`: Remove all `GITHUB_TOKEN` permissions for that scope.

**Important:** When you explicitly specify permissions, unspecified permissions are set to `none` (with limited platform exceptions). Organization/repository settings and the event context can impose further restrictions.

---
