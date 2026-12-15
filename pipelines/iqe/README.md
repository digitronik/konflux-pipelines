# IQE Plugin Konflux Pipelines

Shared Konflux build pipeline for IQE test-plugin images. Every `iqe-*-plugin`
repository that publishes images to
`quay.io/redhat-services-prod/insights-management-tenant/iqe-plugins/`
references the pipeline in this folder remotely instead of embedding a
~550-line inline `pipelineSpec` in its own `.tekton/` directory.

## Pipelines

| Event | Pipeline | Definition |
|---|---|---|
| Push to default branch **and** calver tags (`refs/tags/v*`) | `iqe-plugin-push` | [`iqe-plugin-push.yaml`](iqe-plugin-push.yaml) — this folder |
| Pull request / merge request | `docker-build-oci-ta` | [`pipelines/docker-build-oci-ta.yaml`](../docker-build-oci-ta.yaml) — referenced directly, no IQE-specific file |

## Why only one IQE-specific file

### Push side — a dedicated pipeline is unavoidable

The `compute-labels` task derives the OCI `version` label and the wheel
version **at run time** (from the tag ref and commit SHA), and those results
must be wired into `build-container`'s `LABELS` and `BUILD_ARGS` *inside the
pipeline definition*: PipelineRun params are evaluated before any task runs
and cannot reference task results. The task and its wiring therefore live in
`iqe-plugin-push.yaml`.

### PR side — nothing IQE-specific is needed

PR images are ephemeral (5-day expiry) and never reach the Release Service,
so no `version` label is required. MR PipelineRuns reference the shared
upstream [`docker-build-oci-ta.yaml`](../docker-build-oci-ta.yaml) directly,
pinned to a release tag, passing a few params — the same pattern as
[remediations-consumer](https://github.com/RedHatInsights/remediations-consumer/blob/master/.tekton/remediations-consumer-pull-request.yaml).
The PR side automatically tracks upstream pipeline evolution at
pinned-version bumps, with zero IQE maintenance.

## What `iqe-plugin-push` adds over `docker-build-oci-ta`

### `compute-labels` task

The `iqe-plugins` ReleasePlanAdmission (RPA) uses `{{ labels.version }}` in
its image tag templates. The Release Service raises `ValueError` and aborts
the entire Release when that variable resolves to an empty string.

`iqe-plugin-push` adds an inline `compute-labels` task (runs in parallel with
`clone-repository` after `init`) that derives two Tekton results:

| Result | Tag-triggered run | Branch push |
|---|---|---|
| `version` | Full calver tag, e.g. `v2026.12.14.0` | Short commit SHA (7 chars) — **never empty** |
| `wheel-version` | Same calver tag | `""` — setuptools-scm resolves from `.git` |

`build-container` then receives:
- `LABELS` += `version=$(tasks.compute-labels.results.version)` — stamps the OCI label
- `BUILD_ARGS` += `SETUPTOOLS_SCM_PRETEND_VERSION=$(tasks.compute-labels.results.wheel-version)` — pins the Python wheel version on tag builds

## Onboarding a new plugin

### Prerequisites

1. The plugin repo has a `Dockerfile` that builds `FROM quay.io/redhat-services-prod/insights-management-tenant/iqe-core/iqe-base:latest`
2. A Konflux Component entry exists in `konflux-release-data` under `tenants-config/cluster/stone-prod-p02/tenants/insights-management-tenant/iqe/<plugin>.yaml`
3. The plugin is listed in the `iqe-plugins-prod` ReleasePlanAdmission `mapping.components`

### Step 1 — Add `.tekton/` files to the plugin repo

Create these two files, substituting `<plugin>` for the actual plugin name
(e.g. `iqe-advisor-plugin`), `<default-branch>` for the repo's default branch
(`main` or `master` — check with `git remote show origin | grep "HEAD branch"`),
and `<ref>` for the pinned pipeline version tag (e.g. `v1.81.0`):

> **Tip:** Pin a version tag rather than `main` so MintMaker auto-bumps it
> via PR when a new release is published — no manual SHA chasing required.

**`.tekton/<plugin>-push.yaml`**

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  annotations:
    build.appstudio.openshift.io/repo: https://gitlab.cee.redhat.com/insights-qe/<plugin>/-/tree/{{revision}}
    build.appstudio.redhat.com/commit_sha: '{{revision}}'
    build.appstudio.redhat.com/target_branch: '{{target_branch}}'
    pipelinesascode.tekton.dev/cancel-in-progress: "false"
    pipelinesascode.tekton.dev/max-keep-runs: "3"
    pipelinesascode.tekton.dev/on-event: "[push]"
    pipelinesascode.tekton.dev/on-target-branch: "[<default-branch>, refs/tags/v*]"
    pipelinesascode.tekton.dev/pipeline: >-
      https://github.com/RedHatInsights/konflux-pipelines/raw/<ref>/pipelines/iqe/iqe-plugin-push.yaml
  labels:
    appstudio.openshift.io/application: iqe-plugins
    appstudio.openshift.io/component: <plugin>
    pipelines.appstudio.openshift.io/type: build
  name: <plugin>-on-push
  namespace: insights-management-tenant
spec:
  params:
  - name: git-url
    value: '{{source_url}}'
  - name: revision
    value: '{{revision}}'
  - name: output-image
    value: quay.io/redhat-user-workloads/insights-management-tenant/iqe-plugins/<plugin>:{{revision}}
  # Pass PaC {{target_branch}} so compute-labels can distinguish tag runs
  # (refs/tags/vYYYY.MM.DD.P) from branch pushes (plain branch name).
  - name: target-branch
    value: '{{target_branch}}'
  pipelineRef:
    name: iqe-plugin-push
  taskRunTemplate:
    serviceAccountName: build-pipeline-<plugin>
  workspaces:
  - name: git-auth
    secret:
      secretName: '{{ git_auth_secret }}'
status: {}
```

**`.tekton/<plugin>-pull-request.yaml`**

References the shared upstream pipeline directly — no IQE-specific pipeline
file exists for PR events.

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  annotations:
    build.appstudio.openshift.io/repo: https://gitlab.cee.redhat.com/insights-qe/<plugin>/-/tree/{{revision}}
    build.appstudio.redhat.com/commit_sha: '{{revision}}'
    build.appstudio.redhat.com/pull_request_number: '{{pull_request_number}}'
    build.appstudio.redhat.com/target_branch: '{{target_branch}}'
    pipelinesascode.tekton.dev/cancel-in-progress: "true"
    pipelinesascode.tekton.dev/max-keep-runs: "3"
    pipelinesascode.tekton.dev/on-cel-expression: event == "pull_request" && target_branch == "<default-branch>"
    pipelinesascode.tekton.dev/pipeline: >-
      https://github.com/RedHatInsights/konflux-pipelines/raw/<ref>/pipelines/docker-build-oci-ta.yaml
  labels:
    appstudio.openshift.io/application: iqe-plugins
    appstudio.openshift.io/component: <plugin>
    pipelines.appstudio.openshift.io/type: build
  name: <plugin>-on-pull-request
  namespace: insights-management-tenant
spec:
  params:
  - name: git-url
    value: '{{source_url}}'
  - name: revision
    value: '{{revision}}'
  - name: output-image
    value: quay.io/redhat-user-workloads/insights-management-tenant/iqe-plugins/<plugin>:on-pr-{{revision}}
  # Ephemeral PR images: expire after 5 days, skip source image, skip
  # Coverity (targets C/C++; Python plugins gain nothing from it).
  - name: image-expires-after
    value: 5d
  - name: build-source-image
    value: "false"
  - name: skip-sast-coverity-check
    value: "true"
  pipelineRef:
    name: docker-build-oci-ta
  taskRunTemplate:
    serviceAccountName: build-pipeline-<plugin>
  workspaces:
  - name: git-auth
    secret:
      secretName: '{{ git_auth_secret }}'
status: {}
```

### Step 2 — Add Component entry in `konflux-release-data`

Create `tenants-config/cluster/stone-prod-p02/tenants/insights-management-tenant/iqe/<plugin>.yaml`:

```yaml
apiVersion: appstudio.redhat.com/v1alpha1
kind: Component
metadata:
  name: <plugin>
  annotations:
    build.appstudio.openshift.io/request: configure-pac
    build.appstudio.openshift.io/pipeline: '{"name":"docker-build-oci-ta","bundle":"latest"}'
    git-provider: gitlab
    git-provider-url: https://gitlab.cee.redhat.com
    image-controller.appstudio.redhat.com/update-component-image: 'true'
spec:
  application: iqe-plugins
  componentName: <plugin>
  skipGitOpsResourceGeneration: true
  source:
    git:
      revision: <default-branch>
      url: https://gitlab.cee.redhat.com/insights-qe/<plugin>.git
      dockerfileUrl: Dockerfile
      context: ./
---
apiVersion: appstudio.redhat.com/v1alpha1
kind: ImageRepository
metadata:
  annotations:
    image-controller.appstudio.redhat.com/update-component-image: true
  name: <plugin>
  namespace: insights-management-tenant
  labels:
    appstudio.redhat.com/application: iqe-plugins
    appstudio.redhat.com/component: <plugin>
spec:
  image:
    name: insights-management-tenant/iqe-plugins/<plugin>
    visibility: private
  notifications:
    - config:
        url: https://bombino.api.redhat.com/v1/sbom/quay/push
      event: repo_push
      method: webhook
      title: SBOM-event-to-Bombino
---
apiVersion: appstudio.redhat.com/v1beta2
kind: IntegrationTestScenario
metadata:
  name: <plugin>-enterprise-contract
  namespace: insights-management-tenant
spec:
  params:
    - name: POLICY_CONFIGURATION
      value: rhtap-releng-tenant/registry-insights-management-iqe-core-prod
    - name: SINGLE_COMPONENT
      value: 'true'
  application: iqe-plugins
  # MUST be `application` — see the warning below this template.
  contexts:
    - description: Execute for all Snapshot types
      name: application
  resolverRef:
    params:
      - name: url
        value: 'https://github.com/conforma/tekton-catalog'
      - name: revision
        value: main
      - name: pathInRepo
        value: pipelines/enterprise-contract/0.1/enterprise-contract.yaml
    resolver: git
```

> **⚠️ ITS context must be `application`, not `component_<plugin>`.**
> The Integration Service matches ITS against Snapshot event-type contexts
> (`push`, `pull_request`, `application`). A component-scoped context alone
> does not match `pull_request` Snapshots: the ITS is skipped, the Snapshot
> sits with no conditions set, and Enterprise Contract shows as *pending*
> forever on MR builds. This bit the `iqe-platform-ui-plugin` pilot (root
> cause confirmed with the Konflux team; fix in konflux-release-data,
> IQE-4578).

Add the component to `kustomization.yaml` in the same directory:

```yaml
resources:
  - iqe/<plugin>.yaml   # add this line
```

### Step 3 — Register in the ReleasePlanAdmission

Add an entry to the `mapping.components` list in
`config/stone-prod-p02.hjvn.p1/service/ReleasePlanAdmission/insights-management/iqe-plugins-prod.yaml`:

```yaml
        - name: <plugin>
          public: false
          repositories:
            - url: "quay.io/redhat-services-prod/insights-management-tenant/iqe-plugins/<plugin>"
              tags:
                - latest
                - "{{ git_sha }}"
                - "{{ labels.version }}"
          pushSourceContainer: false
```

### Step 4 — Open PRs

1. PR to the **plugin repo** adding the two `.tekton/` files (Step 1)
2. PR to **`konflux-release-data`** with the Component + RPA changes (Steps 2–3)

Merge the `konflux-release-data` PR first so the Component is registered before
the first PipelineRun fires.

## Migrating an existing plugin from inline pipelineSpec

If the plugin's `.tekton/` files already contain a full inline `pipelineSpec`
(the generated default), replace the `pipelineSpec:` block and add the
remote-pipeline annotation:

**Before** (inline — ~550 lines):
```yaml
  pipelineSpec:
    description: |
      This pipeline is ideal for building...
    params: [...]
    tasks: [...]
    workspaces: [...]
```

**After** (remote reference):
```yaml
    pipelinesascode.tekton.dev/pipeline: >-
      https://github.com/RedHatInsights/konflux-pipelines/raw/<ref>/pipelines/iqe/iqe-plugin-push.yaml
  ...
  pipelineRef:
    name: iqe-plugin-push
```

Also ensure the push PipelineRun passes `target-branch`:
```yaml
  - name: target-branch
    value: '{{target_branch}}'
```

## Maintenance

- **Task bundle SHAs** in `iqe-plugin-push.yaml` are bumped automatically by
  MintMaker/Renovate ([example](https://github.com/RedHatInsights/konflux-pipelines/pull/327)),
  the same as every other pipeline in this repo. With automerge enabled
  ([#263](https://github.com/RedHatInsights/konflux-pipelines/pull/263)) those
  bumps are zero-touch.
- **Version pinning:** plugin repos pin the pipeline URL to a release tag
  (e.g. `raw/v1.81.0/...`), the pattern already used by
  [remediations-consumer](https://github.com/RedHatInsights/remediations-consumer/blob/master/.tekton/remediations-consumer-pull-request.yaml).
  When a new release is published, MintMaker opens a small PR in each
  consuming repo to bump the tag.
- **The PR side needs no IQE maintenance at all** — it references the shared
  `docker-build-oci-ta.yaml`, which this repo already maintains.
