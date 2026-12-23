# Headless Magento 2 CI/CD pipeline

SOC 2 friendly GitHub Actions pipeline for **headless** Magento 2 / Adobe Commerce projects:
PR checks, composer automation, release-please pre-release/release, build once, promote the same
artifact from staging to production, deployment through a signed OCI image and a moving environment tag, and post-deploy API checks.

Successor of [magenx/Magento-2-deployment-pipeline](https://github.com/magenx/Magento-2-deployment-pipeline),
stripped of storefront tooling (Luma, Hyva, PageSpeed) and hardened.

Magento code is project specific: copy `.github/` (plus `.editorconfig`, `.gitignore`) into a Magento
project repository and configure the variables and secrets below. In this template repository itself
`release.yml` and `composer_outdated.yml` are skipped (no Magento project, no release token); in a copy
the repository name differs and they run.

## Release flow

```
feature PR ──► CI (lint, phpcs, composer validate/audit, di:compile, tests) ──► squash merge to main
                                                                                    │
                        release.yml (release-please, prerelease config) ◄───────────┘
                                   │ opens pre-release PR; merge it
                                   ▼
          pre-release tag vX.Y.Z-alpha.N ──► build.yml
                                              ├─ composer install --no-dev, di:compile, classmap
                                              ├─ static deploy: adminhtml, plus email theme CSS only
                                              ├─ eComscan, tar.gz + sha256, build provenance attestation
                                              ├─ assets attached to the pre-release
                                              └─ deploy.yml (staging) ──► signed OCI image, staging tag
          release.yml opens release PR (status comments: build, deploy, smoke)
                                   │ test staging; merge release PR
                                   ▼
          release tag vX.Y.Z ──► promote.yml
                                   ├─ download pre-release asset, verify sha256 + attestation
                                   ├─ attach the same bytes to the release (no rebuild)
                                   └─ deploy.yml (production, environment approval) ──► signed OCI image, production tag
          servers: magenx-deputy-go watch follows the staging / production tag and deploys
          after each deploy ──► post_deploy.yml: GraphQL/REST smoke test, ZAP API scan (staging)
```

### How the two release-please configs interact

- Every push to `main` runs release-please with `prerelease-config.json`: it opens/updates the
  **pre-release PR** (`X.Y.Z-alpha.N`). Merging it tags `vX.Y.Z-alpha.N` as a GitHub pre-release.
- Only right after such a pre-release tag, release-please runs with `config.json` and opens/updates the
  **release PR** (`X.Y.Z`). Its `extra-files` also writes the version into `prerelease-manifest.json`.
- Merging the release PR pushes to `main`; the pre-release job picks it up (same `autorelease: pending`
  label and title pattern) and tags it `vX.Y.Z`. release-please marks a GitHub release as pre-release only
  when the version has a pre-release suffix or major is `0`, so `vX.Y.Z` is a full release and triggers
  `promote.yml`. Keep versions at `1.0.0` or above, otherwise production never deploys.
- `PRERELEASE_TYPE` must match `prerelease-type` in `prerelease-config.json`.

## Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `ci.yml` | PR to main | composer validate + audit, `php -l`, Magento2 phpcs on changed `app/code`, `setup:di:compile`, PHPStan (if `phpstan.neon(.dist)`), unit tests in `app/code` |
| `composer_require.yml` | PR touching composer files | sync `composer.lock` for added/changed/removed packages, full update on Magento version change, enable new modules in `config.php`, push back, sticky report comment |
| `pr_title_validate.yml` | PR | Conventional Commit title, uppercase subject |
| `labeler.yml` | PR | path labels (graphql, webapi, db schema, composer, ...) |
| `copilot_pr_review.yml` | PR | request Copilot review (on by default, `COPILOT_REVIEW_ENABLED=false` disables) |
| `release.yml` | push to main | release-please pre-release PR/tag, then release PR |
| `build.yml` | pre-release published | build once, attest, attach artifact, deploy staging |
| `promote.yml` | release published / manual | reuse verified pre-release artifact, deploy production |
| `deploy.yml` | reusable / manual redeploy | verify artifact, push signed image to `OCI_REPOSITORY`, move the environment tag, wait for deputy (optional), status PR comment or issue |
| `post_deploy.yml` | after deploy (reusable) / `repository_dispatch: deployment_completed` / manual | GraphQL + REST smoke test, ZAP GraphQL API scan |
| `composer_outdated.yml` | weekly | issue with outdated direct packages |
| `upgrade.yml` | manual | upgrade `magento/product-community-edition`, open PR |

Composite actions in `.github/actions/`: `setup-php-composer`, `magento-build`, `composer-diff`,
`composer-lock-diff`, `security-scan`, `release-pr-comment`, `oci-release`.

## Setup

### GitHub App (recommended over PAT)

Releases and pushes made with `GITHUB_TOKEN` do not trigger other workflows, so release-please,
composer push-back and upgrade PRs need another identity. Create a GitHub App installed on the
repository with **Contents**, **Issues**, **Pull requests**: read and write.

- variable `CI_APP_CLIENT_ID`, secret `CI_APP_PRIVATE_KEY`

Fallback without an App: fine-grained PAT (Contents, Issues, Pull requests: read and write, this
repository only) in secret `CI_GITHUB_TOKEN` (used by `release.yml` only). `MAGENX_CI_GITHUB_TOKEN`, the name of
the old pipeline, still works when `CI_GITHUB_TOKEN` is not set.

### Variables

| Variable | Default | Used by |
|---|---|---|
| `PHP_VERSION` | `8.3` | all PHP jobs |
| `PHP_EXTENSIONS` | Magento set | build |
| `PRERELEASE_TYPE` | `alpha` | must match `prerelease-type` in `.github/release/prerelease-config.json` |
| `STATIC_DEPLOY_ARGS` | `-f -n --no-ansi --area adminhtml --theme Magento/backend` | build (admin static content) |
| `STATIC_DEPLOY_EMAIL_THEME` | `Magento/blank` | build: frontend theme whose CSS transactional emails use; `none` skips it |
| `STATIC_DEPLOY_LOCALES` | `en_US` | build |
| `ECOMSCAN_SHA256` | empty | optional eComscan binary checksum |
| `OCI_REPOSITORY` | required | deploy: the image repository of the releases with the registry host, e.g. `ghcr.io/acme/magento-release` or `docker.io/acme/magento-release` (see [OCI registry](#oci-registry)) |
| `REGISTRY_USERNAME` | empty | deploy: registry login user for a registry other than ghcr.io (with secret `REGISTRY_PASSWORD`); empty is the workflow token |
| `DEPLOY_ISSUE_ASSIGNEE` | empty | production deployment issue assignee |
| `DEPUTY_WAIT_TIMEOUT` | `960` | seconds to wait for every server of `DEPUTY_URLS`; keep above deputy `deployment_timeout_seconds` |
| `DEPUTY_URLS` | empty | base URLs of the servers' deputy (`http://10.1.0.4:8082`, space or comma separated), see [Deploy](#deploy) |
| `GRAPHQL_URL_STAGING`, `GRAPHQL_URL_PRODUCTION` | | post-deploy checks, e.g. `https://api.example.com/graphql` |
| `GRAPHQL_SMOKE_QUERY` | `{ storeConfig { store_code base_currency_code } }` | post-deploy |
| `STORE_CODE` | `default` | post-deploy `Store` header |
| `REST_SMOKE_PATH` | empty | optional, e.g. `/rest/V1/directory/currency` |
| `ZAP_SCAN_ENABLED` | empty | `true` enables ZAP API scan on staging |
| `COPILOT_REVIEW_ENABLED` | empty | `false` disables Copilot review request (needs `COPILOT_TOKEN`) |

### Secrets

| Secret | Used by |
|---|---|
| `COMPOSER_AUTH` | `{"http-basic":{"repo.magento.com":{"username":"<public>","password":"<private>"}}}` |
| `CI_APP_PRIVATE_KEY` or `CI_GITHUB_TOKEN` | see GitHub App |
| `ECOMSCAN_KEY` | build security scan (skipped when empty) |
| `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD` | sign the release image: the same key pair as the docker configuration repository, whose public key is its committed `cosign/cosign.pub` (see [OCI registry](#oci-registry)) |
| `REGISTRY_PASSWORD` | deploy: token that may push to `OCI_REPOSITORY` on a registry other than ghcr.io (with variable `REGISTRY_USERNAME`) |
| `COPILOT_TOKEN` | Copilot review request |

Store `COSIGN_*` as **environment secrets** or organization secrets on `staging` / `production` where possible.

### Environments

Create `staging` and `production`. On `production` add required reviewers and restrict to tags
`v*`; this gives an explicit, audited approval before production deploy.

### Deploy

Moving the environment tag is the deploy: [magenx-deputy-go](https://github.com/magenxcommerce/magenx-deputy-go)
with `watch.enabled` follows `<OCI_REPOSITORY>:staging` or `:production`, from a `HEAD` of the tag every
`watch.interval_seconds`, checks the image signature and deploys the release the tag points to. No deploy
secrets, no inbound connection from GitHub runners, no server list: a new server bootstraps from the same tag
and follows it from its first start. The production approval still gates it: the tag only moves in the
approved job.

With variable `DEPUTY_URLS` (base URLs the runners can reach) the job then asks every server to check at once
(`POST /check`, no authentication, rate limited) and waits until its `GET /status` reports the release
(`code.version`), so `post_deploy.yml` tests the new release. It fails when a server reports the release in
`code.failed_version`, or after `DEPUTY_WAIT_TIMEOUT`. Without `DEPUTY_URLS` the job ends after the tag moved,
and the release goes live within the watch interval, so `post_deploy.yml` may still test the previous one.

### OCI registry

`deploy.yml` (`.github/actions/oci-release`) pushes the verified release archive
as an image whose only layer is the archive itself (`crane append`), so the layer digest is the archive's sha256:

1. `<OCI_REPOSITORY>:<tag>`, annotated `org.opencontainers.image.version=<tag>`: the pre-release tag for
   staging, the release tag for production. Both manifests hold the same layer, so promotion uploads no bytes
2. signed with `COSIGN_PRIVATE_KEY`, without transparency log (a private release is not published to the
   public Rekor log); a tag that already holds the archive and a signature that verifies are kept on a redeploy.
   Use the key pair of the docker configuration repository (the same `COSIGN_PRIVATE_KEY` / `COSIGN_PASSWORD`,
   e.g. as organization secrets): one public key, its `cosign/cosign.pub`, then verifies the images, the stack
   bundle and the Magento releases. One pair per customer keeps customers apart; one provider pair can sign for all
3. the moving tag `staging` or `production` then points to it: deputy watch deploys it, new servers
   start with `magenx-deputy-go bootstrap -tag production`

Server side ([magenx-deputy-go](https://github.com/magenxcommerce/magenx-deputy-go), OCI registry source):

```yaml
oci:
  username: <registry user>              # read-only token in REGISTRY_PASSWORD (/etc/magenx-deputy-go/env)
deploy:
  source: oci
  oci_repository: ghcr.io/acme/magento-release
  cosign_public_key: /etc/magenx-deputy-go/cosign.pub   # cosign/cosign.pub of the docker configuration repository
watch:
  enabled: true
  code_tag: production                   # staging on staging servers
```

The job logs in to the host of `OCI_REPOSITORY` (the part before the first `/`):

- ghcr.io: with `GITHUB_TOKEN` (`packages: write`). A package created by this workflow is linked to the
  repository; for an existing package, give this repository write access in the package settings (Manage
  Actions access). Servers read it with a classic PAT with `read:packages`, which reads every package of the user
- any other registry, e.g. Docker Hub (`OCI_REPOSITORY=docker.io/<namespace>/<repository>`): variable
  `REGISTRY_USERNAME` and secret `REGISTRY_PASSWORD`, a token that may push to the repository. The deploy stops
  before the push when they are missing. On Docker Hub an organization access token can be limited to the
  repositories it may push or pull, so servers get a read-only token for this repository only

### Repository settings (SOC 2)

- Squash merge only, default commit message "pull request title"; disable merge commits and rebase.
- Branch protection / ruleset on `main`: require PR, dismiss stale approvals, require status checks
  (`CI`, `PR title validation`), branches up to date, conversation resolution, linear history.
  Allow the GitHub App to bypass so release-please can commit.
- Enable private vulnerability reporting and Dependabot alerts.
- Add `.github/CODEOWNERS` for `.github/` and `app/etc/`.

## Headless notes

- No storefront theme build. Only the admin area is deployed in full.
- Transactional emails (order, invoice, password reset) are rendered by Magento with the store's frontend
  theme: `{{css file="css/email.css"}}` and `email-inline.css` read the compiled theme CSS, and without it
  emails go out unstyled in production mode. The build therefore deploys **CSS only** of
  `STATIC_DEPLOY_EMAIL_THEME` (no JS, fonts, images, HTML). Set it to your email theme if you customized one,
  or to `none` when emails come from an external service (Klaviyo, SendGrid, the headless frontend).
- The build has no database: `app/etc/config.php` must hold the `scopes` and `themes` of the shop, from
  `bin/magento app:config:dump scopes themes` (on a fresh install for a new shop), or static content deploy
  stops with "The default website isn't defined". The build checks it first. Dump again when stores or themes
  change; the deploy imports them (`app:config:import`).
- Keep `magento/theme-frontend-luma` and sample data out of the project (composer `replace`).
- Do not `replace` the `*-graph-ql` modules the frontend uses.
- PageSpeed checks belong to the frontend (PWA) repository; this pipeline tests the API.

## Changes from Magento-2-deployment-pipeline

Fixed:
- build checked out `main` instead of the release tag and had no `setup-php` step.
- production deploy downloaded from the wrong run id and sent empty artifact url/digest
  (`artifact-url` vs `artifact_url` outputs); now build once, promote verified bytes.
- AWS keys were written to `$GITHUB_ENV`; secrets and payload were interpolated into shell scripts;
  webhook `curl` ignored HTTP errors (the webhook is gone: deputy follows the environment tag).
- composer-diff flagged a Magento update on every PR, so `composer update -W` always ran; push-back
  failed with "nothing to commit" on re-runs.
- upgrade PR title `feat!(upgrade):` was invalid and PRs opened by `GITHUB_TOKEN` never ran checks.
- PR title types missed `refactor`, `perf`, `test`, `build`, `revert`.
- bug report template had a duplicate `options` key (severity choices dropped).
- Dependabot did not update action pins inside composite actions.

Removed: Hyva/Luma build, PageSpeed action, HTML ZAP baseline, theme/less/css/phtml labels,
Magento base files and 1.4 MB changelog.

Added: PR CI, build provenance attestation, sha256 verification, reusable deploy to a signed OCI image,
GraphQL/REST smoke test, ZAP GraphQL scan, least-privilege `permissions` everywhere.
