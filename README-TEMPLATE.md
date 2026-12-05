<!--
##
# (c) 2021-2026
#     Cloud Ops Works LLC - https://cloudops.works/
#     Find us on:
#       GitHub: https://github.com/cloudopsworks
#       WebSite: https://cloudops.works
#     Distributed Under Apache v2.0 License
#
-->

# Docker App Template

## Agent command policy

Use Tronador CLI (`tronador-cli`, installed as `tronador`) directly for project initialization, README generation,
branch management, and versioning. Do not invoke Makefile targets for these tasks.

- Run `tronador readme build` to render README output. If committed target/dependency
  documentation also needs refresh, run `tronador docs targets` first.
- Use `tronador versions` for branch and version workflows. Before starting a
  feature, verify that the active GitVersion configuration declares the intended
  `# Agents: WayOfWork=...` policy. Missing or contradictory metadata blocks a
  release, except for the verified template source described under [Release Workflow](#release-workflow--use-cw-release).
  `tronador versions feature start "<slug>"` starts from `develop` for GitFlow and
  from the configured primary branch for GitHub Flow or trunk-based development.
  Use the matching `publish` and `finish` subcommands, and use
  `tronador versions tag --publish` when creating and publishing a version tag.
- For destructive cleanup after a verified merge, use
  `tronador versions feature purge ... --allow-network`,
  `tronador versions hotfix purge ... --allow-network`, or
  `tronador versions release purge ... --allow-network`. Fail closed if the
  WayOfWork policy, merge evidence, authentication, or remote state is missing or
  contradictory; do not fall back to Make. For a GitFlow release merged into
  `support/*`, the release must also be back-integrated into `develop` before purge;
  otherwise Tronador intentionally refuses deletion. CI jobs must install the CLI first with
  `uses: cloudopsworks/install-tronador-cli@v1`.
- Run `tronador project version --generate --yes` only after verified GitHub-template
  or source-owner policy explicitly makes `_VERSION` writable. When authorized, the
  command only writes the guarded file; review, stage, and commit it through the normal
  feature-branch and pull-request flow. In downstream implementations `_VERSION` remains
  a protected template marker; marker presence or inherited prose never grants authority.

This repository is the **CloudOps Works Docker application template** for bootstrapping a containerized service with a Docker image build pipeline, GitHub Actions workflows, and CloudOps Works CI/CD delivery wiring already in place.

Use this template when you want a repository that already includes:

- a container build pipeline producing a Docker image pushed to a registry
- CloudOps Works CI/CD configuration under `.cloudopsworks/`
- GitHub Actions workflows for PR validation, main builds, deploys, and cleanup
- deployment templates spanning AWS, Azure, and GCP targets
- Azure API Management sample definitions under `apifiles/azure/`
- Dual GitVersion presets (GitFlow and GitHub Flow)
- optional security scanning via Snyk, Semgrep, Trivy, and SonarQube

---

## What gets generated from this template

### Application scaffold
- `package.json` — package metadata, name, and semver version (managed by `tronador project init --allow-network`)
- `apifiles/` — API definition placeholders and samples

### Delivery scaffold
- `.cloudopsworks/cloudopsworks-ci.yaml` — repository governance and deployment routing
- `.cloudopsworks/vars/inputs-global.yaml` — global build/deploy defaults
- `.cloudopsworks/vars/inputs-*.yaml` — deployment-target templates
- `.cloudopsworks/vars/preview/` — preview-environment defaults
- `.cloudopsworks/vars/apigw/` — API Gateway templates
- `.cloudopsworks/vars/helm/` — Helm values overrides
- `.cloudopsworks/_VERSION` — template version tracked by release automation
- `.cloudopsworks/gitversion_gitflow.yaml` — GitFlow reference configuration
- `.cloudopsworks/gitversion_githubflow.yaml` — GitHub Flow reference configuration
- `.github/workflows/` — reusable CI/CD orchestration

---

## Recommended bootstrap flow

### 1. Create a repository from this template
Create a new repository from `cloudopsworks/docker-app-template`, then clone it locally.

### 2. Initialize the package metadata
Install Tronador CLI v0.5.0 or newer and GitHub CLI, then authenticate `gh`
(`gh auth status` must succeed). Project initialization resolves the repository
owner through GitHub, so network access must be explicit:

```bash
tronador project init --allow-network
```
This sets `package.json.name` to `@<github-owner>/<repo-name>` and `package.json.version` from GitVersion.

### 3. Update application metadata
Review and replace:
- `package.json` — name, description, scripts (`build`, `test`, `start`), dependencies
- `README.md` — service description, architecture notes, runbook links

### 4. Choose a branching model
```bash
# For GitFlow (develop, feature/*, release/*, hotfix/*)
cp .cloudopsworks/gitversion_gitflow.yaml .cloudopsworks/gitversion.yaml

# For GitHub Flow (main/master, short-lived feature branches)
cp .cloudopsworks/gitversion_githubflow.yaml .cloudopsworks/gitversion.yaml
```

### 5. Configure CloudOps Works settings
Update `.cloudopsworks/cloudopsworks-ci.yaml`:
- `branchProtection`, `gitFlow.enabled`, `requiredReviewers`, `reviewers`, `owners`, `contributors`
- `cd.deployments` — branch/tag to environment mapping

### 6. Configure global inputs
Set these in `.cloudopsworks/vars/inputs-global.yaml` before the first pipeline run:
- `organization_name`, `organization_unit`, `environment_name`, `repository_owner`
- `cloud` — `aws`, `azure`, or `gcp`
- `cloud_type` — deployment mechanism matching the target
- Optional: `docker_image`, `docker_inline`, `docker_args`, `custom_run_command`
- Optional: `snyk`, `semgrep`, `trivy`, `sonarqube` — security tooling

**Artifact packaging:** The Docker workflow builds a container image and does not use
`zipGlobs` or `excludeGlobs`; remove them from `.cloudopsworks/cloudopsworks-ci.yaml`.
If you add a language-specific artifact packaging step, put any extra include patterns
(`zipGlobs`) or exclude patterns (`excludeGlobs`) in `.cloudopsworks/vars/inputs-global.yaml`.
Both lists are optional: they are merged with, not substituted for, the selected language's
defaults in `cloudopsworks/blueprints/artifacts/config/<lang>.yaml`.

---

## Choose a deployment target

Each active environment uses exactly one target file under `.cloudopsworks/vars/`.

### Kubernetes / EKS / AKS / GKE
Use `inputs-KUBERNETES-ENV.yaml`.

Key fields: `container_registry`, `cluster_name`, `namespace`, `helm_values_overrides`

### AWS Lambda
Use `inputs-LAMBDA-ENV.yaml`.

Key fields: `versions_bucket`, `aws.region`, `lambda.handler`, `lambda.runtime`

### AWS Elastic Beanstalk
Use `inputs-BEANSTALK-ENV.yaml`.

Key fields: `versions_bucket`, `container_registry`, `aws.region`

### Google App Engine
Use `inputs-APPENGINE.yaml`.

Key fields: `container_registry`, `gcp.region`, `gcp.project_id`, `appengine.runtime`

### Google Cloud Run
Use `inputs-CLOUDRUN.yaml`.

Key fields: `container_registry`, `gcp.region`, `gcp.project_id`, `cloudrun.type`

### Docker / Kubernetes (lightweight)
Use `inputs-DOCKER-ENV.yaml`.

Key fields: `container_registry`, `cluster_name`, `namespace`

---

## Docker image customization

Container build behavior is controlled from `inputs-global.yaml`. No Dockerfile is committed to the template — the pipeline generates one from the base image and optional inline instructions.

| Field | Purpose |
|-------|---------|
| `docker_image` | Base image (default: `node:18-alpine`) |
| `docker_inline` | Raw Dockerfile instructions injected at build time |
| `docker_args` | `--build-arg` values |
| `custom_run_command` | Override default container `CMD` |
| `custom_usergroup` | Non-root user/group creation for slim base images |

---

## Optional features

### Preview environments
Enable in `inputs-global.yaml`:
```yaml
preview:
  enabled: true
```
Configure from `.cloudopsworks/vars/preview/`.

### API Gateway publication
Enable in `inputs-global.yaml`:
```yaml
apis:
  enabled: true
```
Azure API Management reads specs from the shared `api_files_dir` (default
`apifiles`). The [test YAML](apifiles/azure/test.yaml) and
[status JSON](apifiles/azure/status.json) are configured through the API
inventory and environment overlays in `.cloudopsworks/vars/apigw/`.
AWS and GCP remain application-only in this template.

### Helm values overrides
For Kubernetes targets, per-environment Helm overrides live under `.cloudopsworks/vars/helm/`.

---

## GitHub Actions workflow model

Key workflows in this template:

- `main-build.yml` — build, containerize, scan, release/deploy on branch/tag events
- `pr-build.yml` — PR validation and optional preview deployment
- `deploy-container.yml` — push application container artifacts
- `deploy.yml` — standard deployment flow
- `scan.yml` — SAST/SCA orchestration
- `pr-close.yaml` — post-merge/tag cleanup
- `automerge.yml`, `process-owners.yml` — repository automation

---

## Minimum checklist before first release

- [ ] Update `package.json` name, description, scripts, and dependencies for the real service
- [ ] Choose a GitVersion preset and copy it to `.cloudopsworks/gitversion.yaml`
- [ ] Replace all placeholders in `inputs-global.yaml` (`ORG_NAME`, `ORG_UNIT`, `ENV_NAME`, `REPO_OWNER`)
- [ ] Set real `cloud` and `cloud_type` values
- [ ] Fill in exactly one target-specific `inputs-*.yaml` per active environment
- [ ] Configure GitHub environment secrets for each deployment environment
- [ ] Update `README.md` to describe the actual service
- [ ] CI passes on a pull request

---

## Notes

- `.omx/`, `.claude/`, `.opencode/`, and similar agent/tooling directories are intentionally ignored and are not part of the application template contract.
- The template is designed for CloudOps Works blueprint-backed automation; if you remove that integration, also prune the related workflows and `.cloudopsworks/` configuration.
- When adding a new deployment target, add the `# Agents:` comment header to the inputs file (e.g., `# Agents: cloud=aws ; cloud_type=newtype`) for tooling discoverability.

---

### Native Azure and DigitalOcean deployments

**Existing applications:** Azure's new federated deployments are opt-in. Set
the GitHub Actions configuration variable `AZURE_NATIVE_DEPLOYMENTS=true` at
repository or organization scope, not just on a GitHub Environment, so the
initial unprivileged job can select the Azure path. Select `cloud: azure` and
a supported target in `inputs-global.yaml`. Without the variable, legacy Azure
GHCR and client-secret registry publication keep their original credentials;
Azure application, API and preview deployment do not run. DigitalOcean uses
its native path when `cloud: digitalocean` is selected and does not use OIDC.
Close outstanding previews with their original provider, opt-in setting, state backend,
namespace and credentials before changing any of them. A template rollback does not remove a preview.

For an **Azure-only** repository that opts into native Azure, change
`id-token: none` to `write` on the shared deployment permissions in
`.github/workflows/main-build.yml`. For Azure preview image publication,
make the same change on the `deploy-container` job in
`.github/workflows/pr-build.yml`. Permissions apply to the entire job,
not to a provider step. Leave OIDC off for AWS, GCP and DigitalOcean, and
never grant it to the untrusted PR build job. Recheck these permissions
after every template upgrade: Tronador replaces the workflow files.

Custom callers of this template's reusable deployment or registry workflow must
pass `native_azure: true` and grant their Azure-only calling job
`permissions: {id-token: write}` **in addition to their other required
permissions**. Do not add this permission to shared AWS/GCP jobs or to the
PR's untrusted `code-build` job.

Set one `cloud` and `cloud_type` in `.cloudopsworks/vars/inputs-global.yaml`, then copy the matching catalog from the [upgrade mapping below](#step-2--identify-the-deployment-type-for-each-environment-file)
to `.cloudopsworks/vars/inputs-<environment>.yaml` and replace its placeholders.
Only the Kubernetes deployment catalog is shared across clouds. The existing deployment and
preview jobs call the provider-specific Blueprint actions alongside AWS and GCP. Terragrunt
uses Terraform/OpenTofu to manage only application resources; provision
the selected target and its registry/state dependencies first.

Set the GitHub Actions secret `DEPLOY_GCP_CREDENTIALS` for GCP deployments,
environment destruction, and state unlock. The workflows pass it to Blueprint as
`gcp_credentials`; Blueprint exposes it to the deployment engine as
`GOOGLE_CREDENTIALS`. Use `DEPLOY_GCP_CREDENTIALS` as the GitHub secret name, not
one of those downstream names. `BUILD_GCP_CREDENTIALS` serves builds, and
`PREVIEW_GCP_CREDENTIALS` serves previews and preview teardown.
See the [Blueprint credential table](https://github.com/cloudopsworks/blueprints/blob/v5.10/README.md#usage).

The Azure and DigitalOcean target files already identify the cloud: put the
target settings at the root under their workload key, without an outer
`azure` or `digitalocean` key. Use existing resource names where possible;
the examples show optional ID alternatives. In the shared Kubernetes and
preview inputs, put settings directly under `azure`, `digitalocean` or `gcp`.
These examples require Blueprint v5.10.117 or later. Template workflows follow the
`v5.10` tag for both the checkout action and the Blueprint code, so new patches
on that line take effect without another template upgrade.

For Kubernetes secrets, use [Azure Key Vault](https://external-secrets.io/latest/provider/azure-key-vault/)
on AKS or [Google Secret Manager](https://external-secrets.io/latest/provider/google-secrets-manager/)
on GKE with the External Secrets Operator. Use an existing store backed by
a workload identity, or configure a namespaced store with an existing
federated service account where supported. Explicit mappings in
`inputs-KUBERNETES-ENV.yaml` keep payloads out of Terraform plans and state.
Previews can reuse a platform-owned `ClusterSecretStore` scoped to trusted
preview namespaces and preview-only secrets.

- **Images:** AKS, DOKS, Azure Container Apps, Azure Web App in `image` mode, and
  DigitalOcean App Platform use the published image digest, never `latest`. DOKS needs
  DOCR image pull access in the target namespace (including ephemeral preview namespaces).
  App Platform uses the connected account's DOCR and runs a service or worker, not a Function.
- **Docker builds:** This template publishes an OCI image and does not provide
  ZIP/package Functions or a prebuilt static directory. Azure Web App uses
  `webapp.artifact_mode: image`.
- **Azure API Management:** Enable `apis.enabled: true` in `inputs-global.yaml`
  to publish APIs alongside a native Azure workload; APIM is not an application
  target. List each API's `name` and `version` in
  [`apis-global.yaml`](.cloudopsworks/vars/apigw/apis-global.yaml) and add a
  matching `azure_apim` entry in the [dev](.cloudopsworks/vars/apigw/apis-dev.yaml),
  [uat](.cloudopsworks/vars/apigw/apis-uat.yaml), or
  [prod](.cloudopsworks/vars/apigw/apis-prod.yaml) overlay. For a **new** Azure
  catalog, remove the first `# ` from lines between `BEGIN AZURE CATALOG` and
  `END AZURE CATALOG` in the chosen overlay; the nested optional examples
  remain commented. The template does not enable the catalog during an
  upgrade. If your existing repository has no API catalog directory, copy
  `apis-global.yaml` and the desired `apis-<environment>.yaml` files from this
  template into `.cloudopsworks/vars/apigw/` before opting in. Do not replace
  an active singleton overlay. New checkouts include the specs; in an existing repository, copy
  [`azure/test.yaml`](apifiles/azure/test.yaml) and, optionally,
  [`azure/status.json`](apifiles/azure/status.json) into the `azure/`
  subdirectory of your shared `api_files_dir` (default `apifiles`) before enabling
  the examples. Tronador does not copy application-owned specs during upgrades.
  Give each entry a spec stem such as `azure/test` (no extension).
  Enable the commented `status/v1` in both inventory and overlay to publish a
  second API. Set `azure.resource_group` and `azure.api_management_name` to an
  existing APIM service. The optional `service_url`, `subscription_required`,
  `required_product_ids`, and `policy_xml` under `azure` are inherited by each
  API unless overridden on its entry. Explicit `false` and `[]` override inherited
  subscriptions and product checks. Use this policy only at API scope. The
  platform Terragrunt project owns the APIM service, service-wide policies,
  products, and associations; products listed here are read-only prerequisites.
  For a test deployment, give the samples an HTTPS backend that serves
  `/test` and `/status`, or use an API-level
  [mock-response policy](https://learn.microsoft.com/azure/api-management/mock-response-policy).
  The sample gateway paths are `/test-apis/api/2.0/test` and `/status/v1/status`.
  Existing singleton `azure.apim.openapi_path` configurations retain their
  state and must not be switched to a catalog without a reviewed state handoff.
- **Previews:** Set `preview.enabled: true` and `preview.kubernetes: true` and
  configure `preview/inputs.yaml` and `preview/values.yaml` for the existing AKS
  or DOKS cluster. Previews use a PR-specific namespace and state. Do not enable
  native blue/green on these targets.
- **Unsupported on DigitalOcean:** Functions, API Gateway policies (including
  `apis.enabled: true`), and device testing. Do not select these routes.

**Environment credentials and state:** Use the protected GitHub deployment environment,
not committed inputs. In Azure, configure OIDC federation with `AZURE_CLIENT_ID`,
`AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, optional `AZURE_RESOURCE_GROUP`, and
`AZURE_REGISTRY_CLIENT_ID` for image publication. In DigitalOcean, use scoped
`DIGITALOCEAN_TOKEN` and (for DOCR publishing) `DIGITALOCEAN_REGISTRY_TOKEN`.
Set separately scoped `DO_STATE_ACCESS_KEY_ID`/`DO_STATE_SECRET_ACCESS_KEY` and,
only for Spaces uploads, `SPACES_ACCESS_KEY_ID`/`SPACES_SECRET_ACCESS_KEY`.

Set `DEPLOYMENT_STATE_CONF` in the same environment, without secrets:

```json
{"type":"azurerm","resource_group_name":"state-rg","storage_account_name":"examplestate","container_name":"tfstate"}
```

Or for DigitalOcean:

```json
{"type":"spaces","region":"nyc3","bucket":"example-dedicated-state"}
```

## Upgrading from the Template

Repositories derived from this template stay in sync with upstream releases using the
`tronador repos upgrade` command family. An agent asked to "upgrade", "update from template",
"sync with template", "apply template changes", or "bump template version" should use
these commands — never fetch or apply template changes manually.

### Available upgrade commands

| Target | When to use |
|---|---|
| `tronador repos upgrade` | **Default — patch upgrade.** Pulls the latest patch within the **same minor version**. No breaking changes. Use for routine maintenance. |
| `tronador repos upgrade major` | Pulls the latest release within the **same major version**. May include workflow-level changes. |
| `tronador repos upgrade master` | Pulls from the template's `master` branch tip. Use only when explicitly asked to track the latest unreleased template state. |
| `tronador repos upgrade develop` | Pulls from the template's `develop` branch. Use only for pre-release or preview upgrades. |
| `tronador repos available` | Lists the latest available patch and major versions without modifying anything. Run this first to see what is available. |

### Upgrade workflow for agents

1. Run `tronador repos available` to see the current and latest available versions.
2. Choose the appropriate command (default: `tronador repos upgrade` for a routine patch upgrade).
3. Review the diff — the upgrade overwrites `.github/workflows/` and selected `.cloudopsworks/` metadata; application source files are never touched.
4. Commit the result with: `chore: upgrade from <template-name> <old-version> → <new-version> +semver: patch`
5. Use `/cw-release` to create and merge the hotfix PR (see [Release Workflow — use `cw-release`](#release-workflow--use-cw-release)).

> **Note:** `Makefile`, `.github/`, `.cloudopsworks/labeler.yml`,
> and `.cloudopsworks/LICENSE` are owned by the template and will be overwritten on every upgrade.
> Do not edit these files manually in derived repositories.

---

## AI-assisted upgrade of `.cloudopsworks/vars` configuration files

This section is a machine-readable protocol for AI agents performing a seamless, non-destructive upgrade of all configuration files under `.cloudopsworks/vars/` when a new template version is released. Follow the steps below in order.

### Upgrade overview

The template version locked into this repository is recorded in `.cloudopsworks/_VERSION`. The canonical upstream source is the GitHub repository `cloudopsworks/docker-app-template`, pinned to the tag that matches the content of `_VERSION`.

An upgrade merges new keys, updated comments, and structural changes from the upstream template into local files **without overwriting values the operator has already set**.

---

### Step 1 — determine current and target versions

1. Read `.cloudopsworks/_VERSION` to get the **current locked version** (e.g., `v1.4.15`).
2. The **target version** is either supplied by the operator or is the latest release tag on `cloudopsworks/docker-app-template`.
3. Fetch any upstream file from GitHub using the pattern:
   ```
   https://raw.githubusercontent.com/cloudopsworks/docker-app-template/<version>/<path>
   ```
   Example:
   ```
   https://raw.githubusercontent.com/cloudopsworks/docker-app-template/v1.4.15/.cloudopsworks/vars/inputs-global.yaml
   ```

---

### Step 2 — identify the deployment type for each environment file

Each `inputs-<name>.yaml` file under `.cloudopsworks/vars/` maps to a specific upstream template. Determine the type using the following priority order:

**Priority 1 — `Agents:` header comment**

If the file contains an `# Agents:` line in its header block, read `cloud` and `cloud_type` directly from it:

```yaml
# Agents: cloud=aws ; cloud_type=device-farm
```

**Priority 2 — fallback to `inputs-global.yaml`**

If no `# Agents:` line is present, read the active `cloud` and `cloud_type` values from `.cloudopsworks/vars/inputs-global.yaml` and apply the mapping table below.

**`cloud` / `cloud_type` → upstream template file:**

| `cloud`                  | `cloud_type`                   | Upstream template file         |
|--------------------------|--------------------------------|--------------------------------|
| `aws`                    | `eks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `azure`                  | `aks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `gcp`                    | `gke` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `aws`                    | `lambda`                       | `inputs-LAMBDA-ENV.yaml`       |
| `aws`                    | `beanstalk`                    | `inputs-BEANSTALK-ENV.yaml`    |
| `gcp`                    | `appengine`                    | `inputs-APPENGINE.yaml`        |
| `gcp`                    | `cloudrun`                     | `inputs-CLOUDRUN.yaml`         |
| `aws` / `gcp` / `azure`  | `kubernetes` (Docker variant)  | `inputs-DOCKER-ENV.yaml`       |
| `aws` / `gcp` / `azure`  | `none` or library mode         | `inputs-LIB-ENV.yaml`          |
| `digitalocean` | `doks` or `kubernetes` | `inputs-KUBERNETES-ENV.yaml` |
| `azure` | `webapp` | `inputs-AZURE-WEBAPP-ENV.yaml` |
| `azure` | `containerapp` | `inputs-AZURE-CONTAINERAPP-ENV.yaml` |
| `digitalocean` | `appplatform` | `inputs-DIGITALOCEAN-APPPLATFORM-ENV.yaml` |

`inputs-global.yaml` always maps to the upstream `inputs-global.yaml` regardless of cloud type.

---

### Step 3 — upgrade deployment target files

The deployment target files identified by the Step 2 mapping table — such as `inputs-KUBERNETES-ENV.yaml`, `inputs-LAMBDA-ENV.yaml`, `inputs-BEANSTALK-ENV.yaml`, `inputs-APPENGINE.yaml`, `inputs-CLOUDRUN.yaml`, `inputs-LIB-ENV.yaml`, and mobile equivalents such as `inputs-ANDROID-ENV.yaml` and `inputs-XCODE-ENV.yaml` — are **scaffolding templates**. They provide placeholder structures and documented examples, not finalized operator configuration.

**Do not merge these files. Overwrite them.**

Upgrade procedure for each deployment target file:

1. **Before overwriting** — inspect the local file and record any operator-configured values (keys that have been uncommented and set to non-placeholder values).
2. **Replace the file** — overwrite the local file entirely with the upstream template version.
3. **Re-apply operator values** — after overwriting, set each previously recorded operator-configured value at its corresponding key in the new file.
4. **Copy in absent files** — if a deployment target file is present in the upstream template but absent locally, copy it in from the upstream template as a new file.

---

### Step 4 — merge `inputs-global.yaml`

`inputs-global.yaml` requires special handling because it contains mandatory operator identity fields alongside a large body of optional commented-out sections.

Merge procedure:

1. **Retain the four mandatory identity fields** verbatim at the top of the file:
   ```yaml
   organization_name: "..."
   organization_unit: "..."
   environment_name: "..."
   repository_owner: "..."
   ```
2. **Retain `cloud` and `cloud_type`** exactly as the operator set them.
3. **For every optional commented-out section** in the upstream template, check the local file:
   - If the operator **has uncommented and configured it** — keep the operator's values; update only surrounding comment text if it changed upstream.
   - If the section **is still fully commented out locally** — replace the entire commented block with the upstream version, capturing any new fields or updated documentation within it.
4. **Append new optional sections** that appear in the upstream template but are entirely absent locally, in fully commented-out form, preserving their upstream position and comments.

---

### Step 5 — upgrade subdirectory files

Apply the merge rules from Step 4 to every file in the following subdirectories, matching each local file to its corresponding upstream file at the same relative path:

- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`
- `.cloudopsworks/vars/apigw/apis-global.yaml`
- `.cloudopsworks/vars/apigw/apis-dev.yaml`
- `.cloudopsworks/vars/apigw/apis-uat.yaml`
- `.cloudopsworks/vars/apigw/apis-prod.yaml`
- `.cloudopsworks/vars/helm/values-dev.yaml`
- `.cloudopsworks/vars/helm/values-uat.yaml`
- `.cloudopsworks/vars/helm/values-prod.yaml`

---

### Step 6 — verify the protected `_VERSION` marker

Do not write `.cloudopsworks/_VERSION` during a manual downstream merge. It is a protected template-generation marker and may change only through the repository's verified, authorized template-upgrade owner (for example `tronador repos upgrade`). After all merges are verified, confirm the authorized upgrade recorded the expected template version; otherwise leave the marker unchanged and report the mismatch.

---

### Upgrade invariants

An agent performing this upgrade must **never**:

- Overwrite a field the operator has explicitly set to a non-placeholder value.
- Remove a commented-out operator value without first reporting it.
- Change the YAML structure of any active (uncommented) operator section.
- Alter a file's opening description comment (`# This file contains...`) unless the upstream version changed it.
- Modify `.cloudopsworks/cloudopsworks-ci.yaml`, `gitversion_*.yaml`, or any file under `.github/workflows/` as part of a vars upgrade — those follow their own upgrade path.
- Hand-edit or stage `_VERSION`; only the verified, authorized template-upgrade owner may change it after the file merges are complete.

---

### Conflict resolution

When a merge cannot be resolved automatically (for example, the upstream template restructured a section that the operator has customized):

1. Emit a diff showing both the upstream template block and the local operator block side by side.
2. Pause and present the conflict to the operator, asking which version to keep or whether a manual merge is needed.
3. Never silently choose one side.

---

## Release Workflow — use `cw-release`

All releases **must** be performed using the `cw-release` skill from the CloudOps Works skill set. Do **not** create release branches, hotfix branches, version tags, or release PRs manually — the skill owns the full GitFlow-aware release lifecycle for this repository.

**Template source only:** When GitHub confirms the repository is the canonical
`cloudopsworks/docker-app-template` template and `.cloudopsworks/gitversion.yaml`
is absent from the checkout, index and primary branch, release the template from
a feature branch based on `master`, using GitVersion defaults. Do not install a
preset just to release the template. For a patch, the branch calculation and
Tronador marker/tag previews must agree on the next patch after the last stable
release. After the PR merges, operator publication is permitted only if repository
Actions are disabled, no effective rules require checks, and no CI publisher owns
the release. If any condition changes, recheck release ownership before tagging.

This exception does not apply to generated applications or forks: select the
appropriate GitVersion preset there. It does not change their CI or their
`_VERSION` upgrade marker.

### When to invoke `cw-release`

Use it whenever you are asked to:
- Release, ship, or publish a new version (patch, minor, or major)
- Create a hotfix or patch release
- Create a release branch or feature-merge PR
- Tag and publish a version

### How to run it

In Claude Code (CLI, IDE extension, or web):

```
/cw-release
```

### What the skill does

1. Verifies the active GitVersion flow, or the canonical template-source exception above.
2. Reads the repo-local release policy from `.cloudopsworks/cloudopsworks-ci.yaml`.
3. Drives the shared `tronador` CLI / `gh` release path end-to-end.
4. Creates the correct branch, PR, tag, and GitHub Release in the right sequence.

> **Do not** run `git tag`, `gh release create`, or `tronador versions tag --publish` directly. Always let `cw-release` orchestrate these steps to keep version history and CI consistent.
