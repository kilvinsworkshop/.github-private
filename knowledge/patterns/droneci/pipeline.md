# Drone CI Pipeline Conversion Patterns

This guide gives migration-ready patterns for converting `.drone.yml` pipelines to GitHub Actions. Each section includes a representative Drone example, a GitHub Actions equivalent, and a short migration caveat.

## 1. Basic Pipeline Structure

A simple Drone pipeline with sequential commands usually becomes a single GitHub Actions job with sequential steps.

### Drone CI
```yaml
kind: pipeline
type: docker
name: default
steps:
  - name: install
    image: node:20
    commands: [npm ci]
  - name: build
    image: node:20
    depends_on: [install]
    commands: [npm run build]
  - name: test
    image: node:20
    depends_on: [build]
    commands: [npm test]
trigger:
  event: [push, pull_request]
```

### GitHub Actions
```yaml
name: basic-ci
on:
  push:
  pull_request:
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: npm
      - run: npm ci
      - run: npm run build
      - run: npm test
```

Gotcha: Drone step order often collapses into one Actions job; use separate jobs only when you need isolation or parallelism.

## 2. Docker Plugin

`plugins/docker` generally maps to checkout, registry login, Buildx setup, and `docker/build-push-action`.

### Drone CI
```yaml
kind: pipeline
type: docker
name: docker-publish
steps:
  - name: docker
    image: plugins/docker
    settings:
      repo: ghcr.io/acme/api
      dockerfile: Dockerfile
      context: .
      tags: [latest, ${DRONE_COMMIT_SHA:0:7}]
      username:
        from_secret: registry_username
      password:
        from_secret: registry_password
    when:
      branch: [main]
      event: [push]
```

### GitHub Actions
```yaml
name: docker-publish
on:
  push:
    branches: [main]
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ghcr.io/acme/api:latest
            ghcr.io/acme/api:${{ github.sha }}
```

Gotcha: Drone plugins hide behavior; Actions makes it explicit. Compute a short SHA separately if the tag format must match exactly.

## 3. Matrix / Parallel Builds

Separate Drone pipelines created with `---` often translate cleanly to a GitHub Actions matrix when the structure is identical.

### Drone CI
```yaml
kind: pipeline
type: docker
name: test-node-18
steps:
  - name: test
    image: node:18
    commands: [npm ci, npm test]
trigger:
  event: [push, pull_request]
---
kind: pipeline
type: docker
name: test-node-20
steps:
  - name: test
    image: node:20
    commands: [npm ci, npm test]
trigger:
  event: [push, pull_request]
---
kind: pipeline
type: docker
name: test-node-22
steps:
  - name: test
    image: node:22
    commands: [npm ci, npm test]
trigger:
  event: [push, pull_request]
```

### GitHub Actions
```yaml
name: matrix-tests
on:
  push:
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        node-version: ['18', '20', '22']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm
      - run: npm ci
      - run: npm test
```

Gotcha: if the Drone pipelines differ in steps, secrets, or environments, keep separate jobs instead of forcing a matrix.

## 4. Privileged Containers (Docker-in-Docker)

Drone can run privileged containers directly; GitHub-hosted Actions runners cannot. True DinD usually means a self-hosted runner.

### Drone CI
```yaml
kind: pipeline
type: docker
name: dind-tests
services:
  - name: docker
    image: docker:24-dind
    privileged: true
    command: [--tls=false]
steps:
  - name: build-and-smoke-test
    image: docker:24-cli
    environment:
      DOCKER_HOST: tcp://docker:2375
    commands:
      - docker build -t acme/api:test .
      - docker run --rm acme/api:test ./smoke-test.sh
```

### GitHub Actions
```yaml
name: dind-tests
on:
  push:
  pull_request:
jobs:
  build-and-smoke-test:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v4
      - name: Start DinD
        run: |
          docker rm -f gha-dind || true
          docker run -d --privileged --name gha-dind             -e DOCKER_TLS_CERTDIR= -p 2375:2375 docker:24-dind
          until docker --host tcp://127.0.0.1:2375 info; do sleep 2; done
      - name: Build and smoke test
        env:
          DOCKER_HOST: tcp://127.0.0.1:2375
        run: |
          docker build -t acme/api:test .
          docker run --rm acme/api:test ./smoke-test.sh
      - name: Stop DinD
        if: always()
        run: docker rm -f gha-dind
```

Gotcha: if the Drone job only builds images, use the runner's Docker daemon or `docker/build-push-action` instead of recreating DinD.

## 5. Service Containers

Drone services map well to Actions `services:`. The main differences are hostname handling and explicit health checks.

### Drone CI
```yaml
kind: pipeline
type: docker
name: integration-tests
services:
  - name: postgres
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
  - name: redis
    image: redis:7
  - name: mysql
    image: mysql:8
    environment:
      MYSQL_DATABASE: app
      MYSQL_ROOT_PASSWORD: rootsecret
steps:
  - name: integration
    image: node:20
    environment:
      PGHOST: postgres
      PGUSER: app
      PGPASSWORD: secret
      PGDATABASE: app
      REDIS_HOST: redis
      MYSQL_HOST: mysql
      MYSQL_PASSWORD: rootsecret
    commands:
      - until pg_isready -h postgres -p 5432 -U app; do sleep 2; done
      - until redis-cli -h redis ping; do sleep 2; done
      - until mysqladmin ping -h mysql -uroot -prootsecret --silent; do sleep 2; done
      - npm ci
      - npm run test:integration
```

### GitHub Actions
```yaml
name: integration-tests
on:
  push:
  pull_request:
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: app
          POSTGRES_USER: app
          POSTGRES_PASSWORD: secret
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready -U app -d app" --health-interval 10s --health-timeout 5s --health-retries 5
      redis:
        image: redis:7
        ports: ['6379:6379']
        options: >-
          --health-cmd "redis-cli ping" --health-interval 10s --health-timeout 5s --health-retries 5
      mysql:
        image: mysql:8
        env:
          MYSQL_DATABASE: app
          MYSQL_ROOT_PASSWORD: rootsecret
        ports: ['3306:3306']
        options: >-
          --health-cmd "mysqladmin ping -prootsecret --silent" --health-interval 10s --health-timeout 5s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: npm
      - run: sudo apt-get update && sudo apt-get install -y postgresql-client redis-tools mysql-client
      - env:
          PGHOST: 127.0.0.1
          PGUSER: app
          PGPASSWORD: secret
          PGDATABASE: app
          REDIS_HOST: 127.0.0.1
          MYSQL_HOST: 127.0.0.1
          MYSQL_PASSWORD: rootsecret
        run: |
          until pg_isready -h 127.0.0.1 -p 5432 -U app; do sleep 2; done
          until redis-cli -h 127.0.0.1 ping; do sleep 2; done
          until mysqladmin ping -h 127.0.0.1 -uroot -prootsecret --silent; do sleep 2; done
          npm ci
          npm run test:integration
```

Gotcha: on normal runner jobs, services are usually reached through `localhost`; in container jobs, the service label can be the hostname.

## 6. Path-Based Conditions

Drone path filters are often step-scoped. GitHub Actions natively filters at workflow scope, so split workflows if needed.

### Drone CI
```yaml
kind: pipeline
type: docker
name: app-only
steps:
  - name: test-app
    image: node:20
    commands: [npm ci, npm test]
    when:
      paths:
        include: [src/**, package.json, package-lock.json]
        exclude: [docs/**]
```

### GitHub Actions
```yaml
name: app-only
on:
  push:
    paths: ['src/**', 'package.json', 'package-lock.json']
  pull_request:
    paths: ['src/**', 'package.json', 'package-lock.json']
jobs:
  test-app:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: npm
      - run: npm ci
      - run: npm test
```

Gotcha: exact `when: paths:` behavior may need `dorny/paths-filter` because native `on.paths` is workflow-level.

## 7. Branch & Event Conditions

Use `on:` for broad branch and event rules and `if:` for the final job guard.

### Drone CI
```yaml
kind: pipeline
type: docker
name: branch-and-event
steps:
  - name: unit-test
    image: node:20
    commands: [npm ci, npm test]
    when:
      event: [push, pull_request]
  - name: deploy
    image: alpine:3.20
    commands: [./scripts/deploy.sh production]
    when:
      branch: [main]
      event: [push]
```

### GitHub Actions
```yaml
name: branch-and-event
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
jobs:
  unit-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: npm
      - run: npm ci
      - run: npm test
  deploy:
    runs-on: ubuntu-latest
    needs: unit-test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/deploy.sh production
```

Gotcha: GitHub ref comparisons use full refs like `refs/heads/main`, not just `main`.

## 8. Cron / Scheduled Triggers

Drone often references named cron schedules; GitHub Actions stores the cron expression in the workflow itself.

### Drone CI
```yaml
kind: pipeline
type: docker
name: nightly
steps:
  - name: nightly-regression
    image: golang:1.22
    commands:
      - go test ./... -count=1
      - ./scripts/nightly-report.sh
trigger:
  event: [cron]
  cron: [nightly]
```

### GitHub Actions
```yaml
name: nightly
on:
  schedule:
    - cron: '0 2 * * *'
  workflow_dispatch:
jobs:
  nightly-regression:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: |
          go test ./... -count=1
          ./scripts/nightly-report.sh
```

Gotcha: scheduled workflows run from the default branch context unless you explicitly check out a different ref.

## 9. Depends_on / Job Dependencies

Pipeline-level `depends_on` is a strong signal to use multiple jobs and artifacts in GitHub Actions.

### Drone CI
```yaml
kind: pipeline
type: docker
name: build
steps:
  - name: package
    image: golang:1.22
    commands:
      - go test ./...
      - go build -o dist/app ./cmd/app
---
kind: pipeline
type: docker
name: publish
depends_on: [build]
steps:
  - name: publish-image
    image: plugins/docker
    settings:
      repo: ghcr.io/acme/app
      tags: [latest, ${DRONE_BUILD_NUMBER}]
      username:
        from_secret: registry_username
      password:
        from_secret: registry_password
```

### GitHub Actions
```yaml
name: build-and-publish
on:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: |
          mkdir -p dist
          go test ./...
          go build -o dist/app ./cmd/app
      - uses: actions/upload-artifact@v4
        with:
          name: app-binary
          path: dist/app
  publish:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with:
          name: app-binary
          path: dist
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/acme/app:latest
            ghcr.io/acme/app:${{ github.run_number }}
```

Gotcha: `needs:` preserves ordering, but files still need `upload-artifact` and `download-artifact`.

## 10. Workspace and Clone Customization

Drone workspace and clone settings usually become `actions/checkout` options plus `working-directory`.

### Drone CI
```yaml
kind: pipeline
type: docker
name: custom-workspace
workspace:
  base: /go
  path: src/github.com/acme/platform
clone:
  disable: true
steps:
  - name: manual-clone
    image: alpine/git
    commands:
      - git clone --depth 20 "$DRONE_GIT_HTTP_URL" .
      - git checkout "$DRONE_COMMIT_SHA"
  - name: test
    image: golang:1.22
    commands: [go test ./...]
```

### GitHub Actions
```yaml
name: custom-workspace
on:
  push:
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: src/github.com/acme/platform
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 20
          path: src/github.com/acme/platform
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go test ./...
```

Gotcha: Actions cannot redefine the global workspace root the same way Drone can; it only checks out into subdirectories under `${{ github.workspace }}`.

## 11. Artifacts and Caching

Drone often uses temp volumes for same-run reuse. GitHub Actions improves this with caches for dependencies and artifacts for build outputs.

### Drone CI
```yaml
kind: pipeline
type: docker
name: build-and-test
volumes:
  - name: npm-cache
    temp: {}
steps:
  - name: build
    image: node:20
    volumes:
      - name: npm-cache
        path: /drone/cache/npm
    commands:
      - npm config set cache /drone/cache/npm --global
      - npm ci
      - npm run build
      - tar -czf dist.tgz dist
  - name: test
    image: node:20
    depends_on: [build]
    volumes:
      - name: npm-cache
        path: /drone/cache/npm
    commands:
      - npm config set cache /drone/cache/npm --global
      - npm ci
      - tar -xzf dist.tgz
      - npm test
```

### GitHub Actions
```yaml
name: build-and-test
on:
  push:
  pull_request:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
          restore-keys: ${{ runner.os }}-npm-
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
          restore-keys: ${{ runner.os }}-npm-
      - run: npm ci
      - uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      - run: npm test
```

Gotcha: cache dependencies, not opaque build outputs; use artifacts for outputs that must move between jobs.

## 12. Environment Promotion / Multi-environment Deploy

Drone often models staging and production as separate pipelines with promotion events. In Actions, use environments plus `workflow_dispatch` or another explicit release gate.

### Drone CI
```yaml
kind: pipeline
type: docker
name: deploy-staging
trigger:
  branch: [develop]
  event: [push]
steps:
  - name: deploy
    image: alpine:3.20
    environment:
      STAGE_API_TOKEN:
        from_secret: stage_api_token
    commands: [./scripts/deploy.sh staging]
---
kind: pipeline
type: docker
name: deploy-production
depends_on: [deploy-staging]
trigger:
  event: [promote]
  target: [production]
steps:
  - name: deploy
    image: alpine:3.20
    environment:
      PROD_API_TOKEN:
        from_secret: prod_api_token
    commands: [./scripts/deploy.sh production]
```

### GitHub Actions
```yaml
name: deploy-environments
on:
  push:
    branches: [develop]
  workflow_dispatch:
    inputs:
      promote_to_production:
        description: Promote the current revision to production
        required: true
        type: boolean
jobs:
  deploy-staging:
    if: github.event_name == 'push' && github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - env:
          STAGE_API_TOKEN: ${{ secrets.STAGE_API_TOKEN }}
        run: ./scripts/deploy.sh staging
  deploy-production:
    if: github.event_name == 'workflow_dispatch' && inputs.promote_to_production
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - env:
          PROD_API_TOKEN: ${{ secrets.PROD_API_TOKEN }}
        run: ./scripts/deploy.sh production
```

Gotcha: Drone `promote` is a first-class event; in Actions the closest match is `workflow_dispatch`, a release workflow, or environment approvals with required reviewers.
