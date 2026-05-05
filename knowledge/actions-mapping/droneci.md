# DroneCI to GitHub Actions Mapping Guide

This guide provides a mapping of common DroneCI syntax and configurations to their equivalent GitHub Actions. Use this as a reference when migrating your CI/CD pipelines from DroneCI to GitHub Actions.

Drone and GitHub Actions solve similar problems, but they use different execution models:

- Drone pipelines are usually defined as a sequence of `steps` inside one pipeline object.
- GitHub Actions workflows are split into one or more `jobs`, each running on a runner.
- Drone plugins are normally Docker images with `settings:` keys.
- GitHub Actions typically uses `uses:` actions plus explicit `run:` steps.
- Drone clone, workspace, and runner behavior often needs to be translated explicitly in GitHub Actions.

## Common Commands Mapping

| DroneCI Command/Concept                | GitHub Actions Equivalent                        | Description                           |
| -------------------------------------- | ------------------------------------------------ | ------------------------------------- |
| `pipeline`                             | `workflow`                                       | Top-level definition of CI/CD process |
| `kind: pipeline`                       | `name:` in workflow file                         | Defines the pipeline/workflow type    |
| `steps:`                               | `jobs:`                                          | Collection of execution steps         |
| `- name: build`                        | `jobs.<job_id>:`                                 | Individual step/job definition        |
| `commands:`                            | `run:`                                           | Shell commands to execute             |
| `image: node:16`                       | `container: node:16` or `runs-on: ubuntu-latest` | Execution environment                 |
| `when:`                                | `if:`                                            | Conditional execution                 |
| `trigger:`                             | `on:`                                            | Event triggers for pipeline           |
| `trigger: branch: main`                | `on: push: branches: [main]`                     | Branch-specific triggers              |
| `trigger: event: [push, pull_request]` | `on: [push, pull_request]`                       | Multiple event triggers               |
| `depends_on:`                          | `needs:`                                         | Job dependencies                      |
| `environment:`                         | `env:`                                           | Environment variables                 |
| `secrets:`                             | `secrets:`                                       | Secret management                     |
| `volumes:`                             | `services:` or persistent storage                | Volume mounting                       |
| `services:`                            | `services:`                                      | Service containers (databases, etc.)  |
| `clone: disable: true`                 | `actions/checkout` with custom settings          | Repository cloning control            |
| `workspace:`                           | `working-directory:`                             | Working directory configuration       |
| `failure: ignore`                      | `continue-on-error: true`                        | Error handling                        |
| `detach: true`                         | Background job pattern                           | Detached process execution            |
| `privileged: true`                     | Docker-in-Docker setup                           | Privileged container mode             |
| `pull: always`                         | `container: options:`                            | Image pull policy                     |
| `settings:`                            | Action inputs or `with:`                         | Plugin/action configuration           |
| `drone/git` plugin                     | `actions/checkout`                               | Git checkout action                   |
| `drone/docker` plugin                  | `docker/build-push-action`                       | Docker build and push                 |
| `plugins/slack`                        | `slackapi/slack-github-action`                   | Slack notifications                   |
| `drone exec`                           | Local testing not directly supported             | Local pipeline execution              |
| `.drone.yml`                           | `.github/workflows/*.yml`                        | Pipeline configuration file           |
| `kind: exec`                           | Self-hosted runner job                           | Pipeline intended for an exec runner  |
| `kind: ssh`                            | SSH-based deployment step or self-hosted runner  | Remote execution over SSH             |
| `kind: kubernetes`                     | Self-hosted Kubernetes runner or `container:`    | Kubernetes-backed execution           |
| `matrix:`                              | `strategy.matrix:`                               | Multi-axis job expansion              |
| `node_selector:`                       | `runs-on:` labels                                | Route work to a matching runner       |
| `server:`                              | Runner registration / self-hosted runner target  | Drone exec runner target host         |
| `platform:`                            | `runs-on:` + `container:` platform choice        | OS/architecture selection             |
| `concurrency:`                         | `concurrency:`                                   | Limit overlapping runs                |
| `skip_clone:`                          | Omit `actions/checkout@v4`                       | Skip repository checkout              |
| `depth:`                               | `actions/checkout@v4` `fetch-depth:`             | Shallow clone depth                   |
| `lfs:`                                 | `actions/checkout@v4` `lfs: true`                | Git LFS checkout                      |
| `tags:`                                | `tags:` input on `docker/build-push-action@v6`   | Docker image tags                     |
| `auto_tag:`                            | Compute tags in a step or `docker/metadata-action` | Automatic tag generation            |
| `cache_from:`                          | `cache-from:` input on Docker build action       | Reuse prior image layers              |
| `type: docker`                         | GitHub-hosted or self-hosted runner + `container:` | Docker-based pipeline execution    |
| `type: exec`                           | Self-hosted runner without container             | Native host command execution         |
| `type: kubernetes`                     | ARC/self-hosted Kubernetes runner                | Pod-based execution                   |
| `type: ssh`                            | SSH action or remote script                      | Run commands on remote machine        |
| `trigger: ref:`                        | `on.push.tags` / `on.push.branches`              | Ref-specific triggering               |
| `trigger: target:`                     | `on.pull_request.branches`                       | PR target branch filtering            |
| `event: tag`                           | `on.push.tags`                                   | Tag build trigger                     |
| `event: promote`                       | `workflow_dispatch` + environment input          | Manual promotion flow                 |
| `event: cron`                          | `on.schedule`                                    | Scheduled execution                   |
| `status: [success, failure]`           | `if: success()` / `if: failure()`                | Result-based execution                |
| `when: branch:`                        | `if:` using `github.ref_name` or `on.push.branches` | Branch condition                  |
| `when: event:`                         | `if:` using `github.event_name`                  | Event condition                       |
| `when: tag:`                           | `if: startsWith(github.ref, 'refs/tags/')`       | Tag condition                         |
| `when: matrix:`                        | `if:` against `matrix.*`                         | Matrix-specific branch logic          |
| `when: status:`                        | `if: success()`, `failure()`, `cancelled()`      | Status gate                           |
| `workspace: path:`                     | `defaults.run.working-directory` or step `working-directory:` | Default execution path      |
| `workspace: base:`                     | Checkout path or manual directory setup          | Alternate workspace root              |
| `clone:`                               | `actions/checkout@v4`                            | Source clone configuration            |
| `clone: depth: 1`                      | `fetch-depth: 1`                                 | Shallow clone                         |
| `clone: lfs: true`                     | `lfs: true`                                      | Git LFS files                         |
| `clone: tags: true`                    | `fetch-depth: 0` + `git fetch --tags`            | Full tag history                      |
| `workspace` volumes                    | Artifact/cache handoff                           | Pass files between jobs               |
| `temp:` volume                         | Runner filesystem or artifact storage            | Temporary shared storage              |
| `commands` in plugin step              | `run:` after action setup                        | Plugin wrapper often becomes shell    |
| `pull_secret:`                         | Registry auth via `docker/login-action`          | Private image authentication          |
| `user:`                                | `container.options: --user`                      | Container user override               |
| `entrypoint:`                          | `container.options` or shell script              | Custom container entrypoint           |
| `dns:` / `dns_search:`                 | Container options on self-hosted only            | Custom DNS config                     |
| `extra_hosts:`                         | Container options / runner config                | Host mapping                          |
| `network_mode:`                        | Service container networking                     | Custom network mode                   |
| `oom_kill_disable:`                    | Self-hosted runner container tuning              | Kernel/container tuning               |
| `shm_size:`                            | `container.options: --shm-size`                  | Shared memory tuning                  |
| `resource_limit:`                      | Larger runner or self-hosted runner              | CPU/memory allocation                 |
| `timeout:`                             | `timeout-minutes:`                               | Pipeline or job timeout               |
| `retry:`                               | Manual retry logic or workflow rerun             | Automatic retries                     |
| `group:`                               | Reusable workflow or naming convention           | Group related pipelines               |
| `workspace` reuse                      | `actions/cache` or artifacts                     | Carry state between jobs              |

## Trigger and Condition Translation Notes

| DroneCI Pattern | GitHub Actions Pattern | Notes |
| --- | --- | --- |
| `trigger: event: [push]` | `on: push` | Direct translation for push builds. |
| `trigger: event: [pull_request]` | `on: pull_request` | Use PR workflows for validation. |
| `trigger: branch: [main, release/*]` | `on.push.branches: [main, 'release/**']` | Use GitHub glob syntax for branches. |
| `trigger: ref: refs/tags/*` | `on.push.tags: ['*']` | Tag filters live under `push.tags`. |
| `when: event: [pull_request]` | `if: github.event_name == 'pull_request'` | Good for individual jobs or steps. |
| `when: branch: [main]` | `if: github.ref_name == 'main'` | Use branch name for runtime checks. |
| `when: status: [failure]` | `if: failure()` | Common for notifications and cleanup. |
| `when: status: [success]` | `if: success()` | Run only after upstream success. |
| `when: status: [changed]` | No exact native equivalent | Usually replaced by path filters or custom diff logic. |
| `when: target: [main]` | `if: github.base_ref == 'main'` | Useful for pull request policies. |
| `when: cron:` | `if: github.event_name == 'schedule'` | Schedule name is not exposed exactly like Drone cron names. |
| `event: promote` | `workflow_dispatch` with inputs | Promotion flows are modeled manually. |

## Runner and Execution Model Mapping

Drone often keeps many steps inside a single pipeline container graph, while GitHub Actions encourages splitting work into jobs. The most important execution model translations are:

| DroneCI Concept | GitHub Actions Equivalent | Migration Guidance |
| --- | --- | --- |
| Docker pipeline on Linux | `runs-on: ubuntu-latest` with optional `container:` | Best default translation for most builds. |
| Exec pipeline | `runs-on: [self-hosted, linux, x64]` | Use self-hosted runners for host-level tools or hardware. |
| Kubernetes pipeline | ARC/self-hosted Kubernetes runners | GitHub-hosted runners do not expose pod-level scheduling controls. |
| SSH pipeline | `appleboy/ssh-action` or deploy job on self-hosted runner | Prefer SSH action only for deployment, not full CI. |
| `node_selector:` | Runner labels | Convert selectors to runner labels like `linux`, `arm64`, `gpu`. |
| `platform:` | Separate jobs or matrix by OS/arch | Explicitly model Linux, Windows, macOS, x64, arm64. |
| Shared workspace across Drone steps | Same job workspace in GitHub Actions | Keep tightly coupled work in one job if files must stay local. |
| Cross-step shared services | Job `services:` | Services are available only within the same job. |
| Cross-pipeline promotion | `workflow_dispatch`, `workflow_call`, environments | Promotions are more explicit in GitHub Actions. |

## Clone, Workspace, and Checkout Mapping

Drone has built-in clone behavior that is often configured under `clone:` or with booleans like `skip_clone`. In GitHub Actions you usually model this with `actions/checkout@v4`.

| DroneCI Setting | GitHub Actions Equivalent | Notes |
| --- | --- | --- |
| Default clone behavior | `- uses: actions/checkout@v4` | Add this unless the job does not need repository contents. |
| `skip_clone: true` | Omit checkout entirely | Common for notification or remote deploy jobs. |
| `clone: disable: true` | Omit checkout or manually `git clone` | Same intent as `skip_clone`. |
| `depth: 1` | `fetch-depth: 1` | Faster but no full history. |
| `depth: 0` or full history | `fetch-depth: 0` | Required for changelogs, tags, semantic versioning. |
| `lfs: true` | `lfs: true` | Pull Git LFS objects during checkout. |
| `clone: tags: true` | `fetch-depth: 0` and `git fetch --tags --force` | GitHub checkout fetches tags only with full history or explicit fetch. |
| `workspace: path: src` | `defaults.run.working-directory: src` | Applies to shell commands, not actions. |
| `workspace: base:` | `path:` in checkout or `mkdir -p` | Use a checkout path if you need a non-default folder. |

### Example checkout translation

**DroneCI:**
```yaml
clone:
  depth: 20
  lfs: true
```

**GitHub Actions:**
```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 20
    lfs: true
```

## DRONE_* Environment Variables to GitHub Context Mapping

Drone injects many `DRONE_*` variables automatically. GitHub Actions exposes similar metadata through the `github`, `runner`, `job`, `env`, and `secrets` contexts.

| DroneCI Variable | GitHub Actions Equivalent | Notes |
| --- | --- | --- |
| `DRONE_COMMIT_SHA` | `${{ github.sha }}` | Full commit SHA for the current run. |
| `DRONE_BRANCH` | `${{ github.ref_name }}` | Branch name for branch events. |
| `DRONE_BUILD_NUMBER` | `${{ github.run_number }}` | Monotonic workflow run number. |
| `DRONE_REPO` | `${{ github.repository }}` | `owner/repo` string. |
| `DRONE_REPO_NAME` | `${{ github.event.repository.name }}` | Repository name only. |
| `DRONE_REPO_OWNER` | `${{ github.repository_owner }}` | Owner or organization name. |
| `DRONE_TAG` | `${{ github.ref_name }}` | Equivalent only on tag-triggered runs. |
| `DRONE_TARGET_BRANCH` | `${{ github.base_ref }}` | Pull request base branch. |
| `DRONE_SOURCE_BRANCH` | `${{ github.head_ref }}` | Pull request source branch. |
| `DRONE_BUILD_EVENT` | `${{ github.event_name }}` | Event type such as `push` or `pull_request`. |
| `DRONE_PULL_REQUEST` | `${{ github.event.number }}` | PR number on pull request events. |
| `DRONE_COMMIT_MESSAGE` | `${{ github.event.head_commit.message }}` | Best match for push events; may be absent on PRs or manual runs. |
| `DRONE_BUILD_LINK` | `${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}` | Direct link to the workflow run. |
| `CI` | `${{ env.CI }}` or shell `CI` | GitHub Actions also sets `CI=true`. |
| `DRONE_COMMIT_BRANCH` | `${{ github.ref_name }}` | Similar to branch name on branch events. |
| `DRONE_COMMIT_REF` | `${{ github.ref }}` | Full ref, such as `refs/heads/main`. |
| `DRONE_COMMIT_BEFORE` | `${{ github.event.before }}` | Previous SHA on push events. |
| `DRONE_COMMIT_AFTER` | `${{ github.sha }}` | Current SHA after the push. |
| `DRONE_COMMIT_AUTHOR` | `${{ github.event.head_commit.author.name }}` | Push-event only, when available. |
| `DRONE_COMMIT_AUTHOR_EMAIL` | `${{ github.event.head_commit.author.email }}` | Push-event only, when available. |
| `DRONE_COMMIT_LINK` | `${{ github.server_url }}/${{ github.repository }}/commit/${{ github.sha }}` | Commit URL. |
| `DRONE_BUILD_STATUS` | `${{ job.status }}` or status functions | Usually consumed at job/step runtime. |
| `DRONE_BUILD_STARTED` | `${{ github.run_id }}` + API lookup | No direct timestamp variable; use API or runtime date if needed. |
| `DRONE_DEPLOY_TO` | `inputs.environment` or `${{ job.environment.name }}` | Promotion target must usually be modeled explicitly. |
| `DRONE_FAILED_STAGES` | No direct equivalent | Use separate jobs and inspect `needs.*.result`. |
| `DRONE_SYSTEM_HOST` | `${{ github.server_url }}` | Host URL of the GitHub instance. |
| `DRONE_SYSTEM_PROTO` | Derived from `${{ github.server_url }}` | No direct named variable. |
| `DRONE_RUNNER_OS` | `${{ runner.os }}` | Runner operating system. |
| `DRONE_RUNNER_ARCH` | `${{ runner.arch }}` | Runner architecture. |
| `DRONE_NETRC_USERNAME` / `DRONE_NETRC_PASSWORD` | `secrets.GITHUB_TOKEN` or custom secrets | Use GitHub credentials and secrets instead of netrc injection. |

### Example environment variable migration

**DroneCI:**
```yaml
steps:
  - name: print-metadata
    image: alpine
    commands:
      - echo "$DRONE_REPO"
      - echo "$DRONE_BRANCH"
      - echo "$DRONE_COMMIT_SHA"
```

**GitHub Actions:**
```yaml
steps:
  - name: Print metadata
    run: |
      echo "${{ github.repository }}"
      echo "${{ github.ref_name }}"
      echo "${{ github.sha }}"
```

## Popular Plugin Mappings

Drone plugins are commonly Docker images that accept parameters under `settings:`. In GitHub Actions, the same flow is usually split into one or more setup actions plus explicit shell commands.

| Drone Plugin | Docker Image | GitHub Actions Equivalent | Typical Use |
| --- | --- | --- | --- |
| `plugins/docker` | `plugins/docker` | `docker/build-push-action@v6` | Build and publish container images |
| `plugins/ecr` | `plugins/ecr` | `aws-actions/amazon-ecr-login@v2` + `docker/build-push-action@v6` | Push images to Amazon ECR |
| `plugins/helm` | `plugins/helm` | `azure/setup-helm@v4` + `helm upgrade` | Helm packaging and deployment |
| `plugins/s3` | `plugins/s3` | `aws-actions/configure-aws-credentials@v4` + `aws s3 sync` | Publish files to S3 |
| `plugins/slack` | `plugins/slack` | `slackapi/slack-github-action@v2` | Slack notifications |
| `plugins/github-release` | `plugins/github-release` | `softprops/action-gh-release@v2` | Create GitHub releases |
| `plugins/cache` | `plugins/cache` | `actions/cache@v4` | Restore/save dependency caches |
| `plugins/git-action` | `plugins/git-action` | `actions/checkout@v4` + git CLI | Tagging or repository writes |
| `appleboy/drone-ssh` | `appleboy/drone-ssh` | `appleboy/ssh-action@v1` | Remote SSH execution |
| `plugins/webhook` | `plugins/webhook` | `peter-evans/repository-dispatch@v3` or `curl` | Trigger webhooks or downstream automation |

### `plugins/docker` → `docker/build-push-action@v6`

**Typical DroneCI usage:** build an image, tag it, and push it to a registry.

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `repo` | `tags:` with full image name | Example: `ghcr.io/org/app:sha-123`. |
| `registry` | `docker/login-action@v3` `registry:` | Authenticate before build/push. |
| `username` | `docker/login-action@v3` `username:` | Usually from secrets. |
| `password` | `docker/login-action@v3` `password:` | Usually from secrets. |
| `tags` | `tags:` input | Multi-line or CSV tags are supported. |
| `auto_tag` | `docker/metadata-action@v5` or custom script | Good for semver and branch tagging. |
| `dockerfile` | `file:` | Path to Dockerfile. |
| `context` | `context:` | Build context directory. |
| `target` | `target:` | Multi-stage Docker target. |
| `build_args` | `build-args:` | Pass build arguments. |
| `cache_from` | `cache-from:` | Reuse registry or local cache. |
| `cache_to` | `cache-to:` | Optional GitHub Actions enhancement. |
| `squash` | No first-class equivalent | Requires custom build engine support. |
| `platforms` | `platforms:` | Multi-platform build with Buildx. |
| `mtu` | Usually not needed | Only relevant in specialized networking setups. |
| `pull_image` | `pull: true` | Always pull base layers. |
| `custom_dns` | No direct hosted-runner equivalent | Usually only on self-hosted runners. |
| `mirror` | Registry mirror in daemon config | Normally managed on self-hosted runners. |

**GitHub Actions pattern:**
```yaml
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}

- uses: docker/build-push-action@v6
  with:
    context: .
    file: ./Dockerfile
    push: true
    tags: |
      ghcr.io/${{ github.repository }}:${{ github.sha }}
      ghcr.io/${{ github.repository }}:latest
    cache-from: type=registry,ref=ghcr.io/${{ github.repository }}:buildcache
```

### `plugins/ecr` → ECR login + Docker build/push

Drone's ECR plugin often wraps both registry authentication and image publishing. In GitHub Actions it is usually clearer to separate credentials, login, and build.

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `registry` | ECR registry output or explicit account URI | Example: `123456789012.dkr.ecr.us-east-1.amazonaws.com`. |
| `repo` | `tags:` image repository portion | Use full ECR image name in tags. |
| `region` | `aws-region:` on AWS credential/login steps | Required for ECR auth. |
| `access_key` | `aws-access-key-id:` | Prefer OIDC instead of long-lived keys. |
| `secret_key` | `aws-secret-access-key:` | Prefer OIDC instead of long-lived keys. |
| `create_repository` | Separate AWS CLI command | Example: `aws ecr describe-repositories || aws ecr create-repository`. |
| `tags` | `tags:` | Same as Docker build action. |
| `auto_tag` | `docker/metadata-action@v5` or shell | Same tagging strategy as Docker plugin. |
| `dockerfile` | `file:` | Dockerfile path. |
| `context` | `context:` | Build context. |
| `cache_from` | `cache-from:` | Registry cache reuse. |
| `build_args` | `build-args:` | Build-time variables. |

**Recommended GitHub Actions building blocks:**
- `aws-actions/configure-aws-credentials@v4`
- `aws-actions/amazon-ecr-login@v2`
- `docker/build-push-action@v6`

### `plugins/helm` → `azure/setup-helm@v4` + `helm` commands

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `chart` | `helm upgrade --install <release> <chart>` | Chart path or repo/chart reference. |
| `release` | Shell variable or workflow input | Release name. |
| `namespace` | `--namespace` | Namespace target. |
| `values` | `-f values.yaml` | Multiple files can be passed. |
| `values_files` | Multiple `-f` arguments | Translate into shell command. |
| `set` | `--set key=value` | Inline Helm values. |
| `set_string` | `--set-string` | Preserve string typing. |
| `atomic` | `--atomic` | Roll back on failure. |
| `wait` | `--wait` | Wait for resources to be ready. |
| `timeout` | `--timeout` | Release timeout. |
| `skip_tls_verify` | `--insecure-skip-tls-verify` where applicable | Use with care. |
| `host` / `api_server` | Kubernetes context configuration | Usually handled by kubeconfig action. |
| `username` / `password` | Registry or chart repo auth steps | Often split into separate setup steps. |

**Common companion actions:**
- `azure/setup-helm@v4`
- cloud-specific auth action such as `aws-actions/configure-aws-credentials@v4`, `azure/login@v2`, or `google-github-actions/auth@v2`
- Kubernetes context setup action or raw `kubectl config` commands

### `plugins/s3` → AWS credentials + `aws s3 sync`

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `bucket` | `aws s3 sync <source> s3://bucket/...` | Destination bucket. |
| `region` | `aws-region:` | AWS region. |
| `access_key` | `aws-access-key-id:` | Prefer OIDC when possible. |
| `secret_key` | `aws-secret-access-key:` | Prefer OIDC when possible. |
| `source` | Local path argument | Files to upload. |
| `target` | S3 destination prefix | Target path in bucket. |
| `strip_prefix` | Shell preprocessing or sync path layout | No direct flag equivalent. |
| `acl` | `--acl` | Example: `public-read`. |
| `cache_control` | `--cache-control` | Useful for static assets. |
| `metadata` | `--metadata` | Comma-delimited metadata entries. |
| `delete` | `--delete` | Mirror mode. |
| `encryption` | `--sse` or `--sse-kms-key-id` | Server-side encryption. |
| `endpoint` | `--endpoint-url` | Useful for S3-compatible storage. |
| `path_style` | AWS CLI config/flags | Relevant for MinIO and some S3 clones. |

### `plugins/slack` → `slackapi/slack-github-action@v2`

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `webhook` | `webhook:` input or secret env | Incoming webhook URL. |
| `channel` | Payload field | Usually included in JSON payload. |
| `username` | Payload field | Slack display name. |
| `icon_url` | Payload field | Optional icon. |
| `icon_emoji` | Payload field | Emoji avatar. |
| `template` | Compose JSON payload in `payload:` | Translate Drone template fields manually. |
| `link_names` | Payload field | Rarely needed. |
| `attachments` | JSON payload | Use Block Kit or legacy attachments. |
| `message` | Payload text | Direct text mapping. |

**Common migration pattern:** use a dedicated notification job with `always()` plus `needs.<job>.result == 'failure'`, then send a compact JSON payload containing repository, workflow, branch, and run URL.

### `plugins/github-release` → `softprops/action-gh-release`

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `api_key` | `GITHUB_TOKEN` or PAT in `token:` | Releases can usually use `GITHUB_TOKEN`. |
| `files` | `files:` | Glob or newline-separated file list. |
| `title` | `name:` | Release title. |
| `note` / `notes` | `body:` | Release notes text. |
| `draft` | `draft:` | Draft release. |
| `prerelease` | `prerelease:` | Pre-release flag. |
| `checksum` | Separate shell step | No built-in checksum generation. |
| `target` | `target_commitish:` | Commit to tag. |

### `plugins/cache` → `actions/cache@v4`

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `mount` | `path:` | Cache directories. |
| `restore` | `key:` / `restore-keys:` | Restore lookup strategy. |
| `rebuild` | Post-build save with same key | GitHub cache save occurs automatically on success for matching action usage. |
| `flush` | Change the cache key | No direct delete-on-step behavior. |
| `bucket` / remote backend | Usually unnecessary | GitHub cache storage is managed by the platform. |
| `cache_key` | `key:` | Static or computed cache key. |
| `fallback_keys` | `restore-keys:` | Prefix-based fallbacks. |

### `plugins/git-action` → checkout + git commands

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `action: tag` | `run: git tag ... && git push ...` | Manual Git commands are usually clearer. |
| `author_name` | `git config user.name` | Configure commit identity. |
| `author_email` | `git config user.email` | Configure commit identity. |
| `remote` | `git remote set-url` or push target | Usually `origin`. |
| `tags` | `git push --tags` | Push new tags. |
| `force` | `git push --force` | Use carefully. |
| `annotated` | `git tag -a` | Annotated tags. |

### `appleboy/drone-ssh` → `appleboy/ssh-action@v1`

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `host` | `host:` | Target host or hosts. |
| `port` | `port:` | SSH port. |
| `username` | `username:` | SSH user. |
| `password` | `password:` | Prefer SSH keys instead. |
| `key` | `key:` | Private key secret. |
| `passphrase` | `passphrase:` | Optional key passphrase. |
| `script` | `script:` | Remote shell script body. |
| `command_timeout` | `command_timeout:` | Execution timeout. |
| `timeout` | `timeout:` | Connection timeout. |
| `envs` | `envs:` | Comma-separated env vars to pass through. |
| `proxy_host` | `proxy_host:` | Bastion host support. |
| `sync` | Separate sequencing logic | Usually one SSH step per target stage. |

### `plugins/webhook` → repository dispatch or `curl`

| Drone `settings:` key | GitHub Actions mapping | Notes |
| --- | --- | --- |
| `urls` | `curl` target URL or dispatch action | One or more webhook targets. |
| `method` | `curl -X` | HTTP method. |
| `headers` | `curl -H` | Custom headers. |
| `content_type` | `Content-Type` header | JSON is the common default. |
| `body` / `template` | `curl --data` or dispatch payload | Build body explicitly. |
| `skip_verify` | `curl -k` if absolutely necessary | Avoid when possible. |
| `username` / `password` | Basic auth in `curl` or secret headers | Use secrets. |

## Additional Mapping for Common Plugin `settings:` Keys

The same Drone concept often appears across multiple plugins. These patterns can help during bulk migrations.

| Drone `settings:` pattern | GitHub Actions equivalent | Example |
| --- | --- | --- |
| `username` / `password` | `with:` inputs from `secrets.*` | Docker login, Slack webhook auth, AWS keys |
| `token` / `api_key` | `token:` input or `env:` secret | GitHub release, API clients |
| `repo` | Resource identifier in `with:` or shell command | Docker image repo, target repository |
| `region` | Cloud action `aws-region:` or env var | AWS plugins |
| `tags` | Direct action input or generated metadata | Docker build action tags |
| `auto_tag` | `docker/metadata-action` or shell logic | Release/tag-driven image versioning |
| `cache_from` | Docker `cache-from:` or language package cache restore | Layer or dependency cache |
| `files` | `path:` or `files:` | Artifact upload, release upload |
| `bucket` | CLI destination argument | `aws s3 sync build/ s3://bucket` |
| `endpoint` | CLI option or service URL input | S3-compatible storage, custom APIs |
| `namespace` | CLI flag | Helm or kubectl commands |
| `script` | `run:` or action `script:` | SSH and webhook-like plugins |
| `debug` | `ACTIONS_STEP_DEBUG` or verbose CLI flags | Increase runtime logging |

## Configuration Examples

### Basic Pipeline Structure

**DroneCI:**
```yaml
kind: pipeline
name: default

steps:
  - name: build
    image: node:16
    commands:
      - npm install
      - npm test
```

**GitHub Actions:**
```yaml
name: default

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 16
      - run: npm install
      - run: npm test
```

### Stage-Like Job Dependencies

Drone often chains steps with `depends_on:`. In GitHub Actions, model those as separate jobs when they need distinct runners, permissions, or environments.

**DroneCI:**
```yaml
kind: pipeline
name: default

steps:
  - name: build
    image: golang:1.22
    commands:
      - go build ./...

  - name: test
    image: golang:1.22
    depends_on:
      - build
    commands:
      - go test ./...
```

**GitHub Actions:**
```yaml
name: Go CI

on:
  push:
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go build ./...

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go test ./...
```

### Matrix Build (Multi-Version)

Drone's `matrix:` expands the pipeline across a set of variables. In GitHub Actions, translate this to `strategy.matrix`.

**DroneCI:**
```yaml
kind: pipeline
name: test

matrix:
  GO_VERSION:
    - '1.21'
    - '1.22'

steps:
  - name: test
    image: golang:${GO_VERSION}
    commands:
      - go test ./...
```

**GitHub Actions:**
```yaml
name: Matrix Test

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        go-version: ['1.21', '1.22']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: ${{ matrix.go-version }}
      - run: go test ./...
```

### Service Containers (Postgres + App)

Drone services and GitHub Actions service containers are conceptually similar, but GitHub Actions exposes services only within a single job.

**DroneCI:**
```yaml
kind: pipeline
name: integration

steps:
  - name: test
    image: node:20
    environment:
      DATABASE_URL: postgres://postgres:postgres@postgres:5432/app_test
    commands:
      - npm ci
      - npm run test:integration

services:
  - name: postgres
    image: postgres:16
    environment:
      POSTGRES_DB: app_test
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
```

**GitHub Actions:**
```yaml
name: Integration Tests

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: app_test
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    env:
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/app_test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run test:integration
```

### Docker Build and Push with ECR

**DroneCI:**
```yaml
kind: pipeline
name: publish

steps:
  - name: docker
    image: plugins/ecr
    settings:
      region: us-east-1
      repo: my-service
      registry: 123456789012.dkr.ecr.us-east-1.amazonaws.com
      tags:
        - latest
        - ${DRONE_COMMIT_SHA}
```

**GitHub Actions:**
```yaml
name: Publish Image

on:
  push:
    branches: [main]

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-region: us-east-1
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}

      - uses: aws-actions/amazon-ecr-login@v2
        id: login-ecr

      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            123456789012.dkr.ecr.us-east-1.amazonaws.com/my-service:latest
            123456789012.dkr.ecr.us-east-1.amazonaws.com/my-service:${{ github.sha }}
          cache-from: type=registry,ref=123456789012.dkr.ecr.us-east-1.amazonaws.com/my-service:buildcache
```

### Slack Notification on Failure

**DroneCI:**
```yaml
kind: pipeline
name: notify

steps:
  - name: notify
    image: plugins/slack
    when:
      status:
        - failure
    settings:
      webhook:
        from_secret: slack_webhook
      channel: builds
      message: "Build failed for ${DRONE_REPO} #${DRONE_BUILD_NUMBER}"
```

**GitHub Actions:**
```yaml
name: Build

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test

  notify:
    runs-on: ubuntu-latest
    needs: test
    if: ${{ always() && needs.test.result == 'failure' }}
    steps:
      - uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "Build failed for ${{ github.repository }} run #${{ github.run_number }}: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
            }
```

### SSH Deploy Step

**DroneCI:**
```yaml
kind: pipeline
name: deploy

steps:
  - name: deploy
    image: appleboy/drone-ssh
    when:
      branch:
        - main
    settings:
      host:
        from_secret: ssh_host
      username:
        from_secret: ssh_user
      key:
        from_secret: ssh_key
      script:
        - cd /srv/myapp
        - git pull
        - docker compose up -d --build
```

**GitHub Actions:**
```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /srv/myapp
            git pull
            docker compose up -d --build
```

### Exec Runner / Self-Hosted Host Commands

Drone exec pipelines run directly on the host instead of inside a container. The closest GitHub Actions equivalent is a self-hosted runner.

**DroneCI:**
```yaml
kind: pipeline
type: exec
name: build-on-host

platform:
  os: linux
  arch: amd64

node_selector:
  runner: metal

steps:
  - name: build
    commands:
      - make build
      - make test
```

**GitHub Actions:**
```yaml
name: Build on Self-Hosted Runner

on:
  push:

jobs:
  build:
    runs-on: [self-hosted, linux, x64]
    steps:
      - uses: actions/checkout@v4
      - run: make build
      - run: make test
```

### Skip Clone / Notification-Only Job

**DroneCI:**
```yaml
kind: pipeline
name: notify-only

clone:
  disable: true

steps:
  - name: ping
    image: plugins/webhook
    settings:
      urls:
        - https://example.com/hook
```

**GitHub Actions:**
```yaml
name: Notify Only

on:
  workflow_dispatch:

jobs:
  ping:
    runs-on: ubuntu-latest
    steps:
      - name: Send webhook
        run: |
          curl -X POST https://example.com/hook \
            -H 'Content-Type: application/json' \
            -d '{"repository":"${{ github.repository }}","run_id":"${{ github.run_id }}"}'
```

## Migration Tips and Gotchas

### 1. Decide when a Drone step should stay a step versus become a job

If Drone steps share the same workspace, cache, and services, they may be easiest to translate into multiple GitHub Actions `steps` inside one job. Split them into separate jobs only when you need:

- different runners
- environment protection rules
- separate permissions
- parallel execution
- artifact boundaries

### 2. Convert plugin-heavy pipelines into explicit actions plus CLI commands

A Drone plugin often hides several operations in one image. During migration, make those operations explicit:

- authentication action
- setup action
- build/test/deploy CLI command
- artifact upload or notification step

This makes GitHub Actions workflows easier to debug than a single opaque plugin container.

### 3. Translate secrets intentionally

Drone secrets are often injected via `from_secret`. In GitHub Actions, map them to:

- repository or organization secrets with `${{ secrets.NAME }}`
- repository or organization variables with `${{ vars.NAME }}` for non-sensitive values
- OIDC-based cloud authentication where possible instead of static credentials

### 4. Re-check event behavior for pull requests

Drone branch variables and GitHub PR contexts differ:

- use `github.ref_name` for branch pushes
- use `github.head_ref` for PR source branches
- use `github.base_ref` for PR target branches
- do not assume `github.event.head_commit` exists on every event

### 5. Understand service networking differences

In Drone, service containers are usually addressable by service name inside the step network. In GitHub Actions:

- when the job runs directly on the host, connect through `localhost:<mapped-port>`
- when the job itself runs in a container, service names are available via Docker network DNS
- always add health checks for stateful services like PostgreSQL, MySQL, Redis, or Elasticsearch

### 6. Review caching strategy separately from Docker layer cache

Drone plugins may combine dependency caching and Docker caching in ways that do not map 1:1. In GitHub Actions, keep them separate:

- `actions/cache@v4` for package caches such as npm, pip, Gradle, Maven, Cargo, Go modules
- `cache-from:` / `cache-to:` for Docker layer reuse
- artifacts for build outputs shared across jobs

### 7. Promotion pipelines need an explicit GitHub design

Drone promotion flows can use special events like `promote` and target environments. In GitHub Actions, choose among:

- `workflow_dispatch` with inputs
- reusable workflows via `workflow_call`
- protected `environment:` deployments with required reviewers
- release-based workflows triggered on tags

### 8. Be careful with Docker-in-Docker and privileged mode

`privileged: true` and host-mounted Docker socket patterns may need redesign:

- use `docker/build-push-action` on GitHub-hosted runners where possible
- use self-hosted runners only when privileged containers or custom daemons are required
- avoid assuming runner-level Docker daemon customization on hosted runners

## Quick Migration Checklist

- Identify each Drone pipeline `type` (`docker`, `exec`, `kubernetes`, `ssh`).
- Convert `trigger:` and `when:` to `on:` and `if:`.
- Translate `matrix:` to `strategy.matrix`.
- Translate `node_selector:` and `platform:` to runner labels and job selection.
- Recreate clone behavior with `actions/checkout@v4`.
- Replace Drone plugins with marketplace actions plus shell commands.
- Map `DRONE_*` variables to `github.*`, `runner.*`, `job.*`, or explicit env vars.
- Split pipelines into multiple jobs only when it improves isolation or parallelism.
- Rework promotions, approvals, and notifications with native GitHub Actions features.
- Validate secrets, permissions, and required cloud authentication flows.

## Summary

DroneCI maps cleanly to GitHub Actions for core concepts like steps, triggers, conditions, services, and environment variables, but plugin-heavy pipelines require more explicit modeling. The biggest migration differences usually involve runner selection, clone behavior, plugin `settings:` translation, and event/context variables. Use this guide as a reference when converting `.drone.yml` pipelines into maintainable `.github/workflows/*.yml` workflows.

