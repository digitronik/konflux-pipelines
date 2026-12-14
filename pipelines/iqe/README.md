# IQE Plugin Konflux Pipelines

Konflux build instructions for IQE test-plugin images (`iqe-*-plugin`
repositories published under
`quay.io/redhat-services-prod/insights-management-tenant/iqe-plugins/`).

**There are no IQE-specific pipeline files here.** Both the push and PR
pipelines reference the shared
[`docker-build-oci-ta.yaml`](../docker-build-oci-ta.yaml) directly. The only
IQE-specific behavior — stamping a non-empty OCI `version` label required by
the `iqe-plugins-prod` ReleasePlanAdmission (`{{ labels.version }}` tag
template) — lives in that pipeline's `compute-labels` task and is **opt-in via
the `target-branch` param**:

| `target-branch` value | `version` label | `SETUPTOOLS_SCM_PRETEND_VERSION` build-arg |
|---|---|---|
| *(unset — default)* | `""` (harmless empty label) | `""` (ignored by Dockerfiles that don't reference it) |
| `main` (branch push) | short commit SHA, e.g. `199a7d0` | `""` — setuptools-scm resolves from `.git` |
| `refs/tags/v2026.12.14.0` | `v2026.12.14.0` | `v2026.12.14.0` — wheel version pinned to the tag |

The `version` label is **never empty when `target-branch` is set** — the
Release Service aborts a Release whose `{{ labels.version }}` template
resolves to an empty string, hence the short-SHA fallback on branch pushes.

## Onboarding a new plugin

Create two small `.tekton/` PipelineRuns in the plugin repo (substitute
`<plugin>`, `<default-branch>` and the pipeline `<ref>`). That is the whole
change — no pipelineSpec, no per-repo task bundle maintenance.

### `.tekton/<plugin>-push.yaml`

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
      https://github.com/RedHatInsights/konflux-pipelines/raw/<ref>/pipelines/docker-build-oci-ta.yaml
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
  - name: build-source-image
    value: "false"
  # Opt in to version labelling — passes the PaC {{target_branch}} variable
  # ("refs/tags/<tag>" on tag runs, plain branch name on branch pushes).
  - name: target-branch
    value: '{{target_branch}}'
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

### `.tekton/<plugin>-pull-request.yaml`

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
  # PR images are ephemeral: expire after 5 days, skip source image.
  - name: image-expires-after
    value: 5d
  - name: build-source-image
    value: "false"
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

### konflux-release-data side

Register the component exactly as for the
[`iqe-platform-ui-plugin`](https://gitlab.cee.redhat.com/releng/konflux-release-data/-/blob/main/tenants-config/cluster/stone-prod-p02/tenants/insights-management-tenant/iqe/iqe-platform-ui-plugin.yaml)
pilot: Component + ImageRepository + IntegrationTestScenario under the
`iqe-plugins` Application, a `kustomization.yaml` entry, a
`build-manifests.sh` run (commit the `auto-generated/` output), CODEOWNERS
entries, and the plugin's entry in the `iqe-plugins-prod` ReleasePlanAdmission
`mapping.components` (tags: `latest`, `{{ git_sha }}`, `{{ labels.version }}`).

## Why the task is always-run but conditionally effective

Tekton cannot resolve references to the results of a `when`-skipped task
(see [tektoncd/pipeline#6139](https://github.com/tektoncd/pipeline/issues/6139)),
and `build-container` statically references `compute-labels`' results. The
task therefore always executes (~seconds) and its script emits empty results
when `target-branch` is unset — which downstream tasks forward as an empty
`version=` label and an empty `SETUPTOOLS_SCM_PRETEND_VERSION` build-arg.
Both are harmless: buildah accepts empty label values, and build args that a
Dockerfile does not reference have no effect.
