# GitHub Actions & AWS Elastic Beanstalk — Learning Plan

> A phased roadmap from zero to production-grade CI/CD.

---

## Prerequisites

| Tool | Purpose |
|------|---------|
| Git + GitHub account | Source control & Actions runtime |
| AWS Free-Tier account | Elastic Beanstalk, IAM, S3, RDS |
| AWS CLI v2 | Local AWS interaction |
| EB CLI | Elastic Beanstalk management |
| Java 17+ & Maven | Spring Boot builds |
| Docker (optional) | Containerized deployments in Phase 5 |

---

## Phase 1 — GitHub Actions Fundamentals

**Goal:** Understand workflow syntax, triggers, jobs, and steps.

### 1.1 Hello World Workflow

Create `.github/workflows/hello.yml`:

```yaml
name: Hello World

on:
  push:
    branches: [main]
  workflow_dispatch: # manual trigger

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        run: echo "Hello from GitHub Actions!"
```

**Key concepts to learn:**
- `on` triggers — `push`, `pull_request`, `workflow_dispatch`, `schedule`
- `jobs` and `steps` structure
- `runs-on` runner selection
- Viewing logs in the Actions tab

### 1.2 Working with Environment Variables and Secrets

```yaml
name: Env and Secrets Demo

on: push

jobs:
  demo:
    runs-on: ubuntu-latest
    env:
      APP_ENV: staging
    steps:
      - name: Print env
        run: echo "Environment is $APP_ENV"

      - name: Use secret
        run: echo "Secret length is ${#SECRET}"
        env:
          SECRET: ${{ secrets.MY_SECRET }}
```

**Practice tasks:**
- Add a repository secret via Settings > Secrets > Actions
- Use `${{ github.actor }}`, `${{ github.sha }}`, `${{ github.ref }}`
- Understand `env` at workflow, job, and step levels

### 1.3 Multi-Job Workflows with Dependencies

```yaml
name: Multi-Job

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing..."

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying..."
```

**Practice tasks:**
- Use `needs` to create job dependencies
- Use `if: success()` / `if: failure()` conditionals
- Upload/download artifacts between jobs with `actions/upload-artifact` and `actions/download-artifact`

### 1.4 Reusable Workflows and Composite Actions

```yaml
# .github/workflows/reusable-build.yml
name: Reusable Build

on:
  workflow_call:
    inputs:
      java-version:
        required: true
        type: string

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ inputs.java-version }}
      - run: echo "Build with Java ${{ inputs.java-version }}"
```

**Practice tasks:**
- Call a reusable workflow with `uses: ./.github/workflows/reusable-build.yml`
- Pass `inputs` and `secrets` between caller and callee
- Create a composite action under `.github/actions/my-action/action.yml`

### Phase 1 Checklist

- [ ] Trigger a workflow on push, PR, manual, and cron schedule
- [ ] Use secrets and environment variables
- [ ] Chain jobs with `needs`
- [ ] Share artifacts between jobs
- [ ] Create and call a reusable workflow

---

## Phase 2 — Elastic Beanstalk Fundamentals

**Goal:** Understand EB concepts and deploy a simple app manually.

### 2.1 Core Concepts

| Concept | Description |
|---------|-------------|
| Application | Logical container for environments, versions, configs |
| Environment | A running instance (web server or worker) |
| Platform | Runtime stack (e.g., Java 17, Node 18, Docker) |
| Application Version | A labeled deployment package in S3 |
| Environment Tier | Web Server (HTTP) or Worker (SQS) |

### 2.2 Deploy a Simple App via EB CLI

```bash
# Install EB CLI
pip install awsebcli

# Initialize
mkdir eb-demo && cd eb-demo
eb init -p "Corretto 17 running on 64bit Amazon Linux 2023" eb-demo-app \
  --region us-east-1

# Create environment
eb create eb-demo-env --single  # single instance, no load balancer (free tier)

# Open in browser
eb open

# Check status
eb status
eb health
eb logs
```

**For a minimal Java app**, create `src/main/java/com/demo/App.java` with an embedded server on port 5000 (EB default).

### 2.3 EB Configuration Files

Create `.ebextensions/01-settings.config`:

```yaml
option_settings:
  aws:elasticbeanstalk:application:environment:
    SERVER_PORT: "5000"
    SPRING_PROFILES_ACTIVE: "prod"
  aws:autoscaling:asg:
    MinSize: "1"
    MaxSize: "2"
```

**Practice tasks:**
- Set environment properties via `.ebextensions`
- Customize instance type with `aws:autoscaling:launchconfiguration`
- Use `eb config` to view/edit environment configuration live

### 2.4 EB Platform Configuration with Buildfile and Procfile

```
# Buildfile — runs during build stage
make: mvn clean package -DskipTests

# Procfile — runs the application
web: java -jar target/app.jar --server.port=5000
```

### Phase 2 Checklist

- [ ] Create an EB application and environment via EB CLI
- [ ] Deploy a simple Java/Spring Boot app
- [ ] Configure environment variables with `.ebextensions`
- [ ] Use `Buildfile` and `Procfile`
- [ ] View logs, health, and environment status

---

## Phase 3 — Spring Boot on Elastic Beanstalk via GitHub Actions

**Goal:** Build a Spring Boot app in CI and deploy to EB automatically.

### 3.1 Create the Spring Boot Project

Use [start.spring.io](https://start.spring.io) with:
- **Build:** Maven
- **Java:** 17
- **Dependencies:** Spring Web, Spring Boot Actuator

Add a simple health endpoint:

```java
@RestController
public class HealthController {
    @GetMapping("/")
    public String health() {
        return "OK";
    }
}
```

`application.properties`:
```properties
server.port=5000
management.endpoints.web.exposure.include=health,info
```

### 3.2 CI Workflow — Build & Test

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: maven

      - name: Build & Test
        run: mvn clean verify

      - name: Upload JAR
        uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: target/*.jar
```

### 3.3 Deploy Workflow — Push to Elastic Beanstalk

**Required GitHub Secrets:**

| Secret | Value |
|--------|-------|
| `AWS_ACCESS_KEY_ID` | IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key |
| `AWS_REGION` | e.g., `us-east-1` |
| `EB_APP_NAME` | EB application name |
| `EB_ENV_NAME` | EB environment name |
| `S3_BUCKET` | S3 bucket for deployment artifacts |

`.github/workflows/deploy.yml`:

```yaml
name: Deploy to Elastic Beanstalk

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: maven

      - name: Build
        run: mvn clean package -DskipTests

      - name: Generate version label
        id: version
        run: echo "label=v${{ github.run_number }}-$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT

      - name: Deploy to EB
        uses: einaregilsson/beanstalk-deploy@v22
        with:
          aws_access_key: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws_secret_key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          application_name: ${{ secrets.EB_APP_NAME }}
          environment_name: ${{ secrets.EB_ENV_NAME }}
          version_label: ${{ steps.version.outputs.label }}
          region: ${{ secrets.AWS_REGION }}
          deployment_package: target/app-0.0.1-SNAPSHOT.jar
```

### 3.4 IAM Policy for Deployment

Create an IAM user with this minimal policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "elasticbeanstalk:*",
        "s3:PutObject",
        "s3:GetObject",
        "s3:ListBucket",
        "s3:DeleteObject",
        "cloudformation:*",
        "autoscaling:*",
        "ec2:Describe*",
        "elasticloadbalancing:*",
        "logs:*"
      ],
      "Resource": "*"
    }
  ]
}
```

> **Note:** Narrow `Resource` to specific ARNs for production use.

### Phase 3 Checklist

- [ ] Spring Boot app builds and tests pass in GitHub Actions
- [ ] JAR is packaged and deployed to EB on push to `main`
- [ ] IAM user created with scoped permissions
- [ ] Environment variables set via secrets
- [ ] App is accessible via EB URL

---

## Phase 4 — Production-Grade CI/CD Pipeline

**Goal:** Add branch-based environments, testing stages, approvals, and monitoring.

### 4.1 Environment Strategy

| Branch | EB Environment | Purpose |
|--------|---------------|---------|
| `develop` | `app-dev` | Development testing |
| `staging` | `app-staging` | Pre-production QA |
| `main` | `app-prod` | Production |

### 4.2 Full Pipeline Workflow

`.github/workflows/pipeline.yml`:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop, staging]

env:
  JAVA_VERSION: '17'

jobs:
  # ─── Stage 1: Build & Unit Test ───
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ env.JAVA_VERSION }}
          cache: maven
      - run: mvn clean verify
      - uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: target/*.jar

  # ─── Stage 2: Code Quality ───
  code-quality:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ env.JAVA_VERSION }}
          cache: maven
      - name: Run Checkstyle
        run: mvn checkstyle:check
      - name: Run SpotBugs
        run: mvn spotbugs:check

  # ─── Stage 3: Integration Tests ───
  integration-test:
    needs: build
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ env.JAVA_VERSION }}
          cache: maven
      - name: Run integration tests
        run: mvn verify -Pintegration-test
        env:
          SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/testdb
          SPRING_DATASOURCE_USERNAME: test
          SPRING_DATASOURCE_PASSWORD: test

  # ─── Stage 4: Deploy to target environment ───
  deploy:
    needs: [code-quality, integration-test]
    runs-on: ubuntu-latest
    environment:
      name: ${{ github.ref_name == 'main' && 'production' || github.ref_name == 'staging' && 'staging' || 'development' }}
      url: ${{ steps.deploy.outputs.url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with:
          name: app-jar
          path: target/

      - name: Determine environment
        id: env
        run: |
          case "${{ github.ref_name }}" in
            main)    echo "eb_env=app-prod"    >> $GITHUB_OUTPUT ;;
            staging) echo "eb_env=app-staging"  >> $GITHUB_OUTPUT ;;
            *)       echo "eb_env=app-dev"      >> $GITHUB_OUTPUT ;;
          esac

      - name: Deploy to EB
        id: deploy
        uses: einaregilsson/beanstalk-deploy@v22
        with:
          aws_access_key: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws_secret_key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          application_name: ${{ secrets.EB_APP_NAME }}
          environment_name: ${{ steps.env.outputs.eb_env }}
          version_label: v${{ github.run_number }}-${{ github.sha }}
          region: ${{ secrets.AWS_REGION }}
          deployment_package: target/app-0.0.1-SNAPSHOT.jar
```

### 4.3 GitHub Environments with Protection Rules

Configure in **Settings > Environments**:

| Environment | Protection Rules |
|-------------|-----------------|
| `development` | None |
| `staging` | Require approval from 1 reviewer |
| `production` | Require approval from 2 reviewers + wait timer (5 min) |

### 4.4 Branch Protection Rules

For the `main` branch:
- Require pull request reviews (1+)
- Require status checks to pass (`build`, `code-quality`, `integration-test`)
- Require branches to be up to date before merging
- No force pushes

### 4.5 Notifications and Monitoring

Add a Slack notification step at the end of the deploy job:

```yaml
      - name: Notify Slack
        if: always()
        uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "Deploy to ${{ steps.env.outputs.eb_env }}: ${{ job.status }}"
            }
```

### Phase 4 Checklist

- [ ] Pipeline runs build → quality → integration tests → deploy
- [ ] Branch-based deployments to dev/staging/prod environments
- [ ] GitHub Environments with approval gates for staging and production
- [ ] Branch protection rules on `main`
- [ ] Slack (or email) notifications on deploy success/failure
- [ ] Deployment versioning with run number and commit SHA

---

## Phase 5 — Advanced Topics

**Goal:** Docker deployments, database migrations, blue/green, caching, and security hardening.

### 5.1 Dockerized Deployment to EB

`Dockerfile`:

```dockerfile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/app-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 5000
ENTRYPOINT ["java", "-jar", "app.jar", "--server.port=5000"]
```

EB configuration for Docker:

```bash
eb init -p docker app-name --region us-east-1
```

Update the deploy step to send a `Dockerrun.aws.json` or the Docker context as a zip.

### 5.2 Blue/Green Deployments

```bash
# Create a clone environment
eb clone app-prod --clone_name app-prod-green

# Deploy new version to green
eb deploy app-prod-green

# Swap CNAMEs (zero-downtime cutover)
eb swap app-prod --destination_name app-prod-green
```

Automate in the workflow:

```yaml
      - name: Blue/Green swap
        run: |
          aws elasticbeanstalk swap-environment-cnames \
            --source-environment-name ${{ secrets.EB_ENV_NAME }} \
            --destination-environment-name ${{ secrets.EB_ENV_NAME }}-green
```

### 5.3 Database Migrations with Flyway

Add Flyway to `pom.xml` and store migration scripts in `src/main/resources/db/migration/`:

```
V1__create_users_table.sql
V2__add_email_column.sql
```

Run migrations as part of Spring Boot startup or as a separate CI step:

```yaml
      - name: Run DB migrations
        run: mvn flyway:migrate -Dflyway.url=${{ secrets.DB_URL }} -Dflyway.user=${{ secrets.DB_USER }} -Dflyway.password=${{ secrets.DB_PASS }}
```

### 5.4 Caching and Performance

```yaml
      # Maven dependency caching (built into setup-java)
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: maven

      # Custom caching for other assets
      - uses: actions/cache@v4
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-maven-
```

### 5.5 Security Hardening

**OIDC instead of long-lived keys (recommended):**

```yaml
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsRole
          aws-region: us-east-1
```

**Additional hardening:**
- Use `dependabot` for dependency updates
- Run `trivy` or `snyk` in CI for vulnerability scanning
- Pin action versions to full SHAs, not tags
- Use `CODEOWNERS` for PR review enforcement

### 5.6 Matrix Builds for Multiple Java Versions

```yaml
  build:
    strategy:
      matrix:
        java: ['17', '21']
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ matrix.java }}
          cache: maven
      - run: mvn clean verify
```

### 5.7 Monitoring with CloudWatch

`.ebextensions/02-cloudwatch.config`:

```yaml
option_settings:
  aws:elasticbeanstalk:cloudwatch:logs:
    StreamLogs: true
    DeleteOnTerminate: false
    RetentionInDays: 30
```

Set up CloudWatch alarms for:
- CPU utilization > 80%
- Unhealthy instance count > 0
- 5xx error rate > 1%

### Phase 5 Checklist

- [ ] Deploy a Dockerized Spring Boot app to EB
- [ ] Perform a blue/green deployment with CNAME swap
- [ ] Run Flyway database migrations in CI
- [ ] Replace IAM keys with OIDC federation
- [ ] Add vulnerability scanning to the pipeline
- [ ] Enable CloudWatch log streaming and alarms
- [ ] Run matrix builds across Java 17 and 21

---

## Summary — Phase Progression

```
Phase 1 ─ GitHub Actions basics (workflows, triggers, jobs, secrets)
   │
Phase 2 ─ Elastic Beanstalk basics (EB CLI, deploy, .ebextensions)
   │
Phase 3 ─ Connect them: CI builds Spring Boot → deploys to EB
   │
Phase 4 ─ Production pipeline (multi-env, approvals, quality gates)
   │
Phase 5 ─ Advanced (Docker, blue/green, OIDC, migrations, monitoring)
```

---

## Useful References

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [AWS Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/)
- [einaregilsson/beanstalk-deploy Action](https://github.com/einaregilsson/beanstalk-deploy)
- [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials)
- [Spring Boot on Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/java-se-platform.html)
