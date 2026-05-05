# Migrating Secrets from DroneCI to GitHub Actions

When migrating CI/CD pipelines from DroneCI to GitHub Actions, handling secrets securely is a critical aspect. This guide outlines the best practices and steps to effectively migrate secrets.

## Encrypted Secrets in DroneCI

**Example of defining and encrypted secrets in DroneCI**

```yaml
kind: pipeline
name: default

steps:
  - name: build
    image: alpine
    environment:
      USERNAME:
        from_secret: username

---
kind: secret
name: username
data: hl3v+FODjduX0UpXBHgYzPzVTppQblg51CVgCbgDk4U=
```

**Example of GitHub Actions Equivalent**

```yaml
name: Build
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Use secret
        run: echo "Username is ${{ secrets.USERNAME }}"
```

### Encrypted Inline Secrets

Drone can store encrypted secret objects directly alongside pipeline definitions by using `kind: secret` with a `data:` payload. The `data:` value is an encrypted blob, not a value that GitHub Actions can import or decrypt automatically. GitHub Actions has no equivalent inline secret object inside workflow YAML, so the migration path is always to move the secret value into GitHub's managed secret stores.

**DroneCI inline secret pattern**

```yaml
kind: pipeline
name: publish

steps:
  - name: publish-image
    image: plugins/docker
    settings:
      repo: acme/api
      username:
        from_secret: docker_username
      password:
        from_secret: docker_password

---
kind: secret
name: docker_username
data: AbCdEf123EncryptedBlob==

---
kind: secret
name: docker_password
data: ZyXwVu456EncryptedBlob==
```

**GitHub Actions migration target**

```yaml
name: Publish
on:
  push:
    branches:
      - main

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: docker.io/acme/api:${{ github.sha }}
```

**Migration path**

1. Inventory every `kind: secret` object and every `from_secret:` reference that consumes it.
2. Recover the plaintext secret from the current Drone secret store or from the team that owns it. Do not copy the encrypted `data:` blob into GitHub.
3. Decide whether the secret belongs at the repository, organization, or environment scope in GitHub.
4. Create the GitHub secret with the same or a normalized uppercase name.
5. Replace `from_secret: secret_name` with `${{ secrets.SECRET_NAME }}` in the migrated workflow.

## Repository and Organization Secrets

A DroneCI pipeline can access secrets defined at both the repository and organization levels. They are referenced by use of the `from_secret` keyword. They will not have an associated secret definition in the pipeline file.

**Example of using organization-level secrets in DroneCI**

```yaml
kind: pipeline
name: default

steps:
  - name: build
    image: alpine
    environment:
      USERNAME:
        from_secret: docker_username
      PASSWORD:
        from_secret: docker_password
    commands:
      - echo "You can call the secrets like this examples below."
      - echo $USERNAME
      - echo $PASSWORD
      - echo "In both cases, and for security reasons, you will see asteriks '*******' instead the value under the echo command."
```

**Example of GitHub Actions Equivalent**

```yaml
name: Build
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Use organization secrets
        run: |
          echo "Docker Username is ${{ secrets.DOCKER_USERNAME }}"
          echo "Docker Password is ${{ secrets.DOCKER_PASSWORD }}"
```

## External Secret Backends

Drone deployments often fetch secrets from centralized systems such as HashiCorp Vault or AWS Secrets Manager. In GitHub Actions, the equivalent pattern is to authenticate to the backend at runtime and pull only the secrets needed for the job.

### HashiCorp Vault

**DroneCI pattern**

```yaml
kind: pipeline
name: deploy

steps:
  - name: deploy
    image: alpine:3.20
    environment:
      VAULT_TOKEN:
        from_secret: vault_token
      DATABASE_URL:
        from_secret: production_database_url
    commands:
      - ./deploy.sh
```

**GitHub Actions equivalent**

```yaml
name: Deploy
on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4

      - name: Import secrets from Vault
        id: vault
        uses: hashicorp/vault-action@v3
        with:
          url: https://vault.example.com
          method: approle
          roleId: ${{ secrets.VAULT_ROLE_ID }}
          secretId: ${{ secrets.VAULT_SECRET_ID }}
          secrets: |
            secret/data/apps/api production_database_url | DATABASE_URL ;
            secret/data/apps/api deploy_token | DEPLOY_TOKEN

      - name: Deploy application
        env:
          DATABASE_URL: ${{ steps.vault.outputs.DATABASE_URL }}
          DEPLOY_TOKEN: ${{ steps.vault.outputs.DEPLOY_TOKEN }}
        run: ./deploy.sh
```

### AWS Secrets Manager

**DroneCI pattern**

```yaml
kind: pipeline
name: release

steps:
  - name: release
    image: amazon/aws-cli:2
    environment:
      AWS_ACCESS_KEY_ID:
        from_secret: aws_access_key_id
      AWS_SECRET_ACCESS_KEY:
        from_secret: aws_secret_access_key
      NPM_TOKEN:
        from_secret: npm_token
    commands:
      - npm publish
```

**GitHub Actions equivalent**

```yaml
name: Release
on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-release
          aws-region: us-east-1

      - name: Read secrets from AWS Secrets Manager
        uses: aws-actions/aws-secretsmanager-get-secrets@v2
        with:
          secret-ids: |
            NPM_TOKEN,prod/shared/npm
            SENTRY_AUTH_TOKEN,prod/shared/sentry

      - name: Publish package
        env:
          NPM_TOKEN: ${{ env.NPM_TOKEN }}
        run: npm publish
```

**Migration guidance**

- Prefer short-lived federated authentication such as GitHub OIDC for Vault or AWS instead of long-lived static credentials when possible.
- Keep the system of record in Vault or AWS Secrets Manager if teams already manage rotation there.
- Only mirror a value into GitHub Secrets when runtime access to the external backend is not practical.

## Docker Build Args vs Environment Variables

Drone's Docker plugin commonly accepts secrets through `settings.build_args`, but build arguments are not a safe place for secrets because they can leak into image history, layer metadata, or build logs. In GitHub Actions, `docker/build-push-action` supports both `build-args` and BuildKit `secrets`; use `secrets` for sensitive values.

**DroneCI pattern**

```yaml
kind: pipeline
name: image

steps:
  - name: docker
    image: plugins/docker
    environment:
      NPM_TOKEN:
        from_secret: npm_token
      APP_ENV: production
    settings:
      repo: acme/web
      tags:
        - latest
      build_args:
        - APP_ENV=production
        - NPM_TOKEN=${NPM_TOKEN}
```

**GitHub Actions equivalent**

```yaml
name: Image
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/acme/web:latest
          build-args: |
            APP_ENV=production
            BUILD_VERSION=${{ github.sha }}
          secrets: |
            npm_token=${{ secrets.NPM_TOKEN }}
```

**Dockerfile pattern using BuildKit secrets**

```yaml
# syntax=docker/dockerfile:1.7
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN --mount=type=secret,id=npm_token \
    sh -c 'echo "//registry.npmjs.org/:_authToken=$(cat /run/secrets/npm_token)" > ~/.npmrc && npm ci'
COPY . .
RUN npm run build
```

**Rule of thumb**

- Use `build-args` for non-sensitive build configuration such as versions, flags, and environment names.
- Use the `secrets` input for tokens, passwords, SSH keys, and credentials.
- Never pass GitHub secrets as Docker build args unless there is no alternative and the security tradeoff has been explicitly accepted.

## Environment-Scoped Secrets

Drone secrets can be restricted to a deployment target by setting the `target` field. The closest GitHub Actions equivalent is a GitHub Environment with environment-scoped secrets, required reviewers, wait timers, and branch restrictions.

**DroneCI pattern**

```yaml
kind: pipeline
name: deploy

steps:
  - name: deploy-production
    image: alpine
    environment:
      DEPLOY_KEY:
        from_secret: deploy_key
    commands:
      - ./deploy.sh production

---
kind: secret
name: deploy_key
target:
  - production
data: AbCdEf123EncryptedBlob==
```

**GitHub Actions equivalent**

```yaml
name: Deploy
on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://app.example.com
    steps:
      - uses: actions/checkout@v4

      - name: Deploy application
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
        run: ./deploy.sh production
```

**Migration guidance**

- Create a GitHub Environment for each Drone deployment target such as `development`, `staging`, and `production`.
- Store same-named secrets per environment when the value changes by target.
- Use protection rules to enforce manual approvals or branch restrictions before a job can read production secrets.

## Organization vs Repository vs Environment Secrets in GitHub

Use this decision tree when deciding where a migrated secret should live:

1. **Is the value non-sensitive?** Use a GitHub variable instead of a secret.
2. **Is the same secret shared across many repositories?** Store it as an organization secret.
3. **Is it only used by one repository?** Store it as a repository secret.
4. **Does the value change by deployment target such as staging vs production?** Store it as an environment secret.
5. **Does the secret need approval gates before use?** Prefer an environment secret with protection rules.

| Scope | Best for | Example | Notes |
| --- | --- | --- | --- |
| Organization secret | Shared credentials reused by many repos | `DOCKER_HUB_TOKEN` | Can be limited to selected repositories |
| Repository secret | App-specific credentials | `PAYMENTS_API_KEY` | Simplest default for single-repo use |
| Environment secret | Deployment-target-specific values | `DATABASE_URL` in `production` | Supports approvals and branch restrictions |
| Variable | Non-sensitive config | `AWS_REGION` | Exposed in logs, not masked |

**Examples with `gh` CLI**

```yaml
# Repository secret
$ gh secret set PAYMENTS_API_KEY --repo octo-org/payments-service

# Organization secret limited to selected repositories
$ gh secret set DOCKER_HUB_TOKEN --org octo-org --repos payments-service,checkout-service

# Environment secret
$ gh secret set DATABASE_URL --repo octo-org/payments-service --env production

# Variable for non-sensitive config
$ gh variable set AWS_REGION --repo octo-org/payments-service --body us-east-1
```

## Secret Masking and Log Safety

Drone automatically masks recognized secret values in logs. GitHub Actions also masks repository, organization, and environment secrets automatically, but masking only helps if the platform knows the exact value. Scripts can still leak secrets through command traces, transformed output, or by writing them into artifacts and images.

**Safer GitHub Actions pattern**

```yaml
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Call external API without printing token
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          set +x
          curl -sSf \
            -H "Authorization: Bearer $API_TOKEN" \
            https://api.example.com/health
```

**Patterns to avoid**

```yaml
- name: Unsafe examples
  env:
    API_TOKEN: ${{ secrets.API_TOKEN }}
  run: |
    set -x
    echo "$API_TOKEN"
    docker build --build-arg API_TOKEN=$API_TOKEN .
    printf 'token=%s\n' "$API_TOKEN" >> debug.log
```

**Recommended practices**

- Pass secrets through `env:` or action inputs instead of inlining them into shell commands where possible.
- Disable shell tracing with `set +x` before commands that use secrets.
- Use `::add-mask::value` for sensitive runtime values fetched dynamically from an API or generated in a step.
- Never upload files containing secrets as build artifacts.
- Prefer purpose-built actions such as `docker/login-action`, `aws-actions/configure-aws-credentials`, and `hashicorp/vault-action` over handwritten login commands.

## Migration Checklist

Use this checklist to inventory Drone secrets and migrate them safely into GitHub.

### 1. Find every secret reference in Drone

Search the repository for `from_secret:` references and for inline secret objects.

```yaml
$ rg -n "from_secret:|kind:\s*secret|target:" .drone.yml .drone/**/*.yml
```

Capture at least these details for each secret:

- Secret name in Drone
- Steps and commands that consume it
- Whether the value is sensitive or just configuration
- Whether the value is shared across repositories
- Whether the value differs by environment

### 2. Identify the right GitHub scope

Use these questions:

- **Shared across many repos?** Move to an organization secret.
- **Only used in one repo?** Move to a repository secret.
- **Different value in staging vs production?** Move to environment secrets.
- **Not sensitive?** Move to a GitHub variable.

### 3. Create secrets and variables in GitHub

```yaml
# Repository secret
$ gh secret set DOCKER_USERNAME --repo octo-org/example-app

# Organization secret
$ gh secret set SONAR_TOKEN --org octo-org --repos example-app,example-worker

# Environment secret
$ gh secret set DEPLOY_KEY --repo octo-org/example-app --env production

# Repository variable
$ gh variable set API_BASE_URL --repo octo-org/example-app --body https://api.example.com
```

For automation, pipe the value from a secure source instead of typing it into shell history.

```yaml
$ printf '%s' "$DOCKER_PASSWORD" | gh secret set DOCKER_PASSWORD --repo octo-org/example-app --body -
```

### 4. Update the workflow syntax

Replace Drone secret references with GitHub contexts.

```yaml
# DroneCI
steps:
  - name: test
    image: node:20
    environment:
      NPM_TOKEN:
        from_secret: npm_token
    commands:
      - npm ci
```

```yaml
# GitHub Actions
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        env:
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: npm ci
```

### 5. Verify the migration

```yaml
# Confirm the secret exists at the expected scope
$ gh secret list --repo octo-org/example-app
$ gh secret list --org octo-org
$ gh secret list --repo octo-org/example-app --env production
```

Verification steps:

1. Confirm each migrated workflow reference resolves to the expected `${{ secrets.* }}` or `${{ vars.* }}` name.
2. Run the workflow in a safe branch or test environment.
3. Verify the job succeeds without printing secret values.
4. Confirm environment-protected jobs require approvals when expected.
5. Remove obsolete inline Drone secret objects and document the new GitHub secret scope.

## GitHub Variables for Non-Sensitive Config

Not everything referenced from Drone should become a GitHub secret. If the value is configuration rather than a credential, move it to GitHub Variables (`vars`) or plain workflow `env` blocks.

**DroneCI non-sensitive environment pattern**

```yaml
kind: pipeline
name: build

steps:
  - name: test
    image: node:20
    environment:
      NODE_ENV: production
      API_BASE_URL: https://api.example.com
      AWS_REGION: us-east-1
    commands:
      - npm test
```

**GitHub Actions variable-based equivalent**

```yaml
name: Test
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    env:
      NODE_ENV: ${{ vars.NODE_ENV }}
      API_BASE_URL: ${{ vars.API_BASE_URL }}
      AWS_REGION: ${{ vars.AWS_REGION }}
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

Use `vars.*` for values such as regions, hostnames, feature flags, image names, or log levels. Use `secrets.*` only for credentials, tokens, private keys, certificates, and other sensitive data.

---

*For security best practices, migration checklists, and troubleshooting guidance, refer to [Migration Guardrails](docs/migration-guardrails.md) and [Migration Standards](docs/migration-standards.md) in the knowledge base.*
