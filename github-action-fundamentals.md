# GitHub Actions CI/CD: Interview Study Notes

Practical notes for Python, Terraform, Docker, and AWS deployments.

## 1. What is CI/CD?

**CI (Continuous Integration)** automatically validates code changes so issues are caught early.

Typical Python CI flow:

1. Developer changes Python code and pushes to GitHub.
2. A GitHub Actions workflow triggers on a configured event (such as `push` or `pull_request`).
3. Install dependencies.
4. Run formatting, quality, and security checks (for example, `black --check`, `terraform fmt -check`, Checkov, or Trivy, as applicable).
5. Run unit tests with `pytest`.
6. Build and optionally publish an artifact.

**CD** can mean **Continuous Delivery** or **Continuous Deployment**:

- **Continuous Delivery:** A validated release is ready for deployment, which may require manual approval.
- **Continuous Deployment:** Validated changes are deployed automatically without a manual release gate.

Example deployment flow (one possible branching strategy):

1. CI passes on a feature branch.
2. A pull request is reviewed and merged into `main` (or a deployment branch).
3. A deployment workflow triggers.
4. Build a Docker image and push it to Amazon ECR or another registry.
5. Deploy to AWS ECS.
6. Run smoke tests and verify application health.

> Branching and deployment triggers depend on the team's release strategy. CD does not inherently require a feature-to-main merge.

## 2. What is GitHub Actions?

**GitHub Actions** is GitHub's automation platform for workflows such as CI/CD. It can check out source code, install dependencies, run tests and security scans, build artifacts, and deploy applications to AWS or GCP.

## 3. Workflow vs Job vs Step vs Action

| Term | Meaning | Example |
| --- | --- | --- |
| **Workflow** | Complete automation pipeline defined in `.github/workflows/*.yml` | Python CI pipeline |
| **Job** | Group of steps executed on a runner | `build`, `test`, `deploy` |
| **Step** | Individual task inside a job | Install Python, run `pytest` |
| **Action** | Reusable automation component invoked in a step | `actions/checkout@v4` |

### Example: Python CI/CD workflow

Save as `.github/workflows/python-cicd.yml`:

```yaml
name: Python CI/CD Pipeline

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
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Validate Python formatting
        run: |
          pip install black
          black --check .

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install dependencies and run tests
        run: |
          pip install -r requirements.txt pytest
          pytest

  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deployment placeholder
        run: echo "Deploy to AWS Lambda here"
```

**Notes:**

- A workflow can have multiple jobs.
- Independent jobs run in parallel when runners are available.
- Steps within a single job execute sequentially.
- Each GitHub-hosted job normally gets its own fresh runner; jobs do not automatically share files or installed packages. Use artifacts to transfer files between jobs.
- `deploy` above is a **placeholder**, not a working Lambda deployment.

## 4. Events and Triggers

- **Event:** Activity in GitHub, such as `push`, `pull_request`, `release`, or `workflow_dispatch`.
- **Trigger:** The workflow's `on:` configuration specifying which events start it. A `schedule` trigger uses a cron expression.

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:
```

## 5. Job Dependencies with `needs`

By default, jobs without dependencies can run in parallel. **`needs`** defines the order and prerequisite jobs.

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

Execution order: **Build → Test → Deploy**. If an upstream job fails or is skipped, downstream jobs are normally skipped unless explicitly configured otherwise.

Multiple dependencies are supported: `needs: [unit-test, security-scan]`.

## 6. GitHub-Hosted vs Self-Hosted Runners

A **runner** is the machine that executes a job.

| GitHub-hosted | Self-hosted |
| --- | --- |
| Managed by GitHub | Managed by your organization |
| Minimal setup | Requires installation and maintenance |
| Standard runner environments | Custom hardware, software, and networking |
| Standard jobs usually use fresh environments | Isolation depends on runner configuration |
| GitHub Actions billing may apply | Infrastructure and operations costs apply |

**GitHub-hosted example:**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running on GitHub-hosted runner"
```

**Self-hosted example:**

```yaml
jobs:
  build:
    runs-on: [self-hosted, linux]
    steps:
      - run: echo "Running on self-hosted runner"
```

Self-hosted runners can run on EC2, on-premises servers, or other managed machines. For sensitive workloads, prefer isolated or ephemeral runners and tightly control which workflows can use them.

## 7. Workflow Permissions

Workflow permissions determine what the automatically provided **`GITHUB_TOKEN`** can do in GitHub. Use the `permissions` key at workflow or job level.

**Read-only example:**

```yaml
name: CI Pipeline
on: push
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Run tests"
```

**Common permissions:**

| Permission | Use case |
| --- | --- |
| `contents: read` | Check out repository code |
| `contents: write` | Push changes or create releases |
| `pull-requests: write` | Update or comment on pull requests |
| `security-events: write` | Upload supported code-scanning results, such as SARIF |
| `id-token: write` | Request an OIDC token for cloud federation |

A job-level `permissions` block overrides the workflow-level setting for that job. Once you specify permissions, unspecified permissions are set to `none` (except special cases such as `metadata: read`). Effective permissions may also be restricted by organization settings or event context, especially forked pull requests.

For AWS deployments, `id-token: write` permits requesting an OIDC token; **AWS access is separately governed by the IAM role trust policy and permission policies**.

## 8. Quick Interview Revision

1. **CI:** Automatically build, check, and test code changes.
2. **Continuous Delivery:** Keep validated changes ready for release, potentially with approval.
3. **Continuous Deployment:** Automatically release validated changes.
4. **Workflow:** Overall automation definition.
5. **Job:** Steps executed on one runner.
6. **Step:** Individual operation within a job.
7. **Action:** Reusable component used by a step.
8. **Event vs trigger:** Event is what happened; trigger is the `on:` rule that starts the workflow.
9. **`needs`:** Controls dependencies between jobs.
10. **Runner:** Execution machine; GitHub-hosted or self-hosted.
11. **`permissions`:** Limits `GITHUB_TOKEN` capabilities according to least privilege.

