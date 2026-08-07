# opentofu plugin

| Metadata                                              |                                                                                                                                                                                                                                                                                   |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Stability](/README.md#stability-levels)              | In Development                                                                                                                                                                                                                                                                    |
| Issues                                                | [![Open issues](https://img.shields.io/github/issues-search/pipe-cd/community-plugins?query=is%3Aissue%20is%3Aopen%20label%3Aplugin%2Fopentofu%20&label=open&color=orange)](https://github.com/pipe-cd/community-plugins/issues?q=is%3Aopen+is%3Aissue+label%3Aplugin%2Fopentofu) |
| [Code Owners](/CONTRIBUTING.md#becoming-a-code-owner) | [@sagnik3788](https://github.com/@sagnik3788)                                                                                                                                                                                                                                     |

## Supported Features

- QuickSync
- PipelineSync

Not implemented: Prune, LiveState View, DriftDetection, PlanPreview. `main.go` only registers a deployment plugin (`sdk.WithDeploymentPlugin`); no livestate or plan-preview plugin is registered, and there is no prune logic.

## Overview

This plugin deploys infrastructure defined as OpenTofu (`.tf`) files by running the `tofu` CLI (`plan`/`apply`) against the application's deployment source directory. For each stage it downloads the requested (or a default) OpenTofu version, runs `tofu init`, optionally selects a workspace, then runs `tofu plan` or `tofu apply` with whatever `-var`, `-var-file`, and additional flags/env vars are configured.

State storage, backend configuration, and provider credentials are entirely the responsibility of the `.tf` files themselves (e.g. a `backend` block) — the plugin does not manage OpenTofu state.

## Architecture

- [main.go](main.go) registers the deployment plugin with the piped plugin SDK: `sdk.NewPlugin("v1.0.0", sdk.WithDeploymentPlugin(&deployment.Plugin{}))`.
- [config/config.go](config/config.go) defines the plugin's configuration types:
  - `Config` — the plugin-scope config. It is an empty struct; no fields are read.
  - `DeployTargetConfig` — the Deploy Target config: `vars`, `driftDetectionEnabled`.
  - `ApplicationConfigSpec` — the application-scope config: `workspace`, `openTofuVersion`, `vars`, `varFiles`, `commandFlags`, `commandEnvs`. `Validate()` is a `// TODO` stub that always returns `nil` — no validation is actually performed.
  - `OpenTofuPlanStageOptions` (`exitOnNoChanges`) and `OpenTofuApplyStageOptions` (no fields) are the per-stage `with:` option types.
- [deployment/plugin.go](deployment/plugin.go) implements `sdk.DeploymentPlugin`:
  - `FetchDefinedStages` — returns `OPENTOFU_PLAN`, `OPENTOFU_APPLY`, `OPENTOFU_ROLLBACK`.
  - `BuildPipelineSyncStages` — passes through the stages requested for the pipeline as-is, and appends an `OPENTOFU_ROLLBACK` stage (at the minimum index of the requested stages) when rollback is requested.
  - `BuildQuickSyncStages` — always includes `OPENTOFU_APPLY`, plus `OPENTOFU_ROLLBACK` when rollback is requested.
  - `ExecuteStage` — dispatches to `executePlanStage`, `executeApplyStage`, or `executeRollbackStage` based on the stage name; returns the error `"unsupported stage"` for any other name.
  - `DetermineVersions` — loads the `.tf` files in the application directory and reports each `module` block's `version`/`name`/`source` as an artifact version; if none can be found, falls back to a single `{Version: "unknown"}` entry and logs a warning.
  - `DetermineStrategy` — returns `(nil, nil)`, the SDK's documented convention for "this plugin has no strategy-specific logic"; the sync strategy is left to piped's common logic.
- [deployment/initialize.go](deployment/initialize.go) — `initOpenTofuCommand`, shared by all three stages: installs the requested OpenTofu version via the tool registry, builds a `provider.OpenTofu` with the merged vars/var-files/flags/envs, logs the resolved `tofu version`, runs `tofu init`, then selects the configured workspace (if any). `mergeVars` concatenates deploy-target vars followed by application-level vars with a `// TODO: Validate duplication` — duplicate variable names are not deduplicated or rejected; since application vars are appended last, they take effect for `tofu` when a name collides.
- [deployment/plan.go](deployment/plan.go), [apply.go](deployment/apply.go), [rollback.go](deployment/rollback.go) implement the three stages (see [Stages](#stages)).
- [provider/opentofu.go](provider/opentofu.go) — `OpenTofu` wraps `os/exec` calls to the `tofu` binary: `Version`, `Init`, `SelectWorkspace`, `Plan`, `Apply`. `Plan` runs with `-detailed-exitcode` and parses the CLI output into a `PlanResult` (add/change/destroy/import counts). `PlanResult.Render()`, a plan-diff pretty-printer, and the exported `GetExitCode` helper are implemented but not called anywhere outside their own package/tests — the raw `tofu plan`/`apply` output is what actually gets streamed to the stage log.
- [provider/module.go](provider/module.go) — `LoadOpenTofuFiles` reads the **top level only** of a directory (not recursive) for `.tf` files and parses each with `hclparse`/`gohcl` to extract `module` blocks. `FindArtifactVersions` maps those blocks to `sdk.ArtifactVersion{Name, Version, URL: Source}`, used by `DetermineVersions`.
- [toolregistry/](toolregistry) downloads and caches the `tofu` binary. `registry.go`'s `OpenTofu(ctx, version)` calls the SDK's `InstallTool("OpenTofu", version-or-default, script)`; the default version is `1.9.1`. `script.go` holds the install script (`curl` + `unzip` of the GitHub release zip, run via the SDK's tool registry).

## Stages

### OPENTOFU_PLAN

Runs `initOpenTofuCommand` (install, `tofu init`, workspace select), then `tofu plan -lock=false -detailed-exitcode` plus any configured vars/var-files/flags/envs. If the plan reports no resource changes and no output changes, the stage succeeds; if `exitOnNoChanges` is set on the stage's `with:` options, it instead returns an "exited" status, which stops the pipeline there. Otherwise it logs the import/add/change/destroy counts and succeeds. This stage does not save a plan file (no `-out`); it is a dry run only — the diff it reports can go stale if the target state changes before `OPENTOFU_APPLY` runs.

### OPENTOFU_APPLY

Runs `initOpenTofuCommand`, then `tofu apply -auto-approve -input=false` plus the configured vars/var-files/flags/envs. `OpenTofuApplyStageOptions` currently defines no fields, so a `with:` block on this stage has no effect.

### OPENTOFU_ROLLBACK

Fails immediately with "Unable to determine the last deployed commit to rollback..." if `RunningDeploymentSource.CommitHash` is empty (i.e. there is no previous deployment to roll back to). Otherwise it runs `initOpenTofuCommand` and `tofu apply` against the **previously running** deployment source's `.tf` files (not the target ones). There is no state snapshot/backup involved — rollback simply re-applies whatever `.tf` files were part of the previous deployment, relying on the OpenTofu backend's own state to reconcile. This stage is one of the plugin's `FetchDefinedStages`, so it can be auto-appended by piped on rollback, or referenced directly in a pipeline's `stages` list.

## Plugin Configuration

### Plugin scope config

This plugin does not define any plugin-scope config fields — `config.Config` is an empty struct. A `config:` block under `spec.plugins[].config` in the Piped configuration, if present, is not read.

### Deploy Target config

Deploy Target config means 'HERE':

```yaml
kind: Piped
spec:
  plugins:
    - name: opentofu
      port: 7002
      url: file:///path/to/pipecd-plugin-opentofu
      deployTargets:
        - name: my-target
          config: # <-------- HERE
            vars:
              - "region=us-east-1"
            driftDetectionEnabled: true
```

| Field                 | Type     | Description                                                                                                                                                                                                                    | Required | Default |
| --------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ------- |
| vars                  | []string | Variables set on `tofu` commands via `-var`, formatted as `key=value` (see the field's doc comment in [config.go](config/config.go) for list/map value syntax). Merged with, and applied before, the application-scope `vars`. | No       |         |
| driftDetectionEnabled | bool     | Declared as a toggle for drift detection. **Not implemented**: no code in this plugin reads this field — setting it has no effect. See [Limitations](#limitations).                                                            | No       | `true`  |

## Application Configuration

### Application scope options

'Application scope options' means 'HERE':

```yaml
kind: Application
spec:
  plugins:
    opentofu:
      workspace: staging
      openTofuVersion: "1.9.1"
      vars:
        - "instance_count=2"
      varFiles:
        - "envs/staging.tfvars"
      commandFlags:
        shared: ["-no-color"]
        init: []
        plan: []
        apply: []
      commandEnvs:
        shared: []
        init: []
        plan: []
        apply: []
```

| Field           | Type                                          | Description                                                                                                          | Required | Default                                      |
| --------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------- |
| workspace       | string                                        | OpenTofu workspace to select after `init` (`tofu workspace select <workspace>`). The workspace must already exist.   | No       | current/default workspace (no select is run) |
| openTofuVersion | string                                        | Version of the `tofu` binary to install and use.                                                                     | No       | `1.9.1`                                      |
| vars            | []string                                      | Variables set via `-var`, applied after (and so taking precedence over, on name collision) the deploy-target `vars`. | No       |                                              |
| varFiles        | []string                                      | Files set via `-var-file`.                                                                                           | No       |                                              |
| commandFlags    | [OpenTofuCommandFlags](#opentofucommandflags) | Additional raw CLI flags per subcommand.                                                                             | No       |                                              |
| commandEnvs     | [OpenTofuCommandEnvs](#opentofucommandenvs)   | Additional environment variables per subcommand.                                                                     | No       |                                              |

##### OpenTofuCommandFlags

| Field  | Type     | Description                                                          | Required | Default |
| ------ | -------- | -------------------------------------------------------------------- | -------- | ------- |
| shared | []string | Flags appended to every `tofu` invocation (`init`, `plan`, `apply`). | No       |         |
| init   | []string | Flags appended only to `tofu init`.                                  | No       |         |
| plan   | []string | Flags appended only to `tofu plan`.                                  | No       |         |
| apply  | []string | Flags appended only to `tofu apply`.                                 | No       |         |

##### OpenTofuCommandEnvs

| Field  | Type     | Description                                                           | Required | Default |
| ------ | -------- | --------------------------------------------------------------------- | -------- | ------- |
| shared | []string | Environment variables (`KEY=VALUE`) added to every `tofu` invocation. | No       |         |
| init   | []string | Environment variables added only to `tofu init`.                      | No       |         |
| plan   | []string | Environment variables added only to `tofu plan`.                      | No       |         |
| apply  | []string | Environment variables added only to `tofu apply`.                     | No       |         |

### Stage options

'Stage options' means 'HERE':

```yaml
kind: Application
spec:
  pipeline:
    stages:
      - name: OPENTOFU_PLAN
        with: # <-------- HERE
          exitOnNoChanges: true
      - name: OPENTOFU_APPLY
```

#### OPENTOFU_PLAN stage

| Field           | Type | Description                                                                                                     | Required | Default |
| --------------- | ---- | --------------------------------------------------------------------------------------------------------------- | -------- | ------- |
| exitOnNoChanges | bool | If `true`, the stage returns an "exited" status (instead of "success") when the plan detects no changes at all. | No       | `false` |

#### OPENTOFU_APPLY stage

`OpenTofuApplyStageOptions` defines no fields — a `with:` block on this stage is currently a no-op.

#### OPENTOFU_ROLLBACK stage

This stage does not unmarshal any stage config at all — a `with:` block here has no effect.

## Required Environment

- Go 1.24.3 (see [go.mod](go.mod)) to build the plugin.
- `curl` and `unzip` available on the piped host's `PATH` — the install script in [toolregistry/script.go](toolregistry/script.go) shells out to both to fetch and unpack the OpenTofu release zip.
- Network access from the piped host to `github.com/opentofu/opentofu` releases, to download the `tofu` binary the first time a given version is needed (cached afterward by the SDK's tool registry).
- Network access from the piped host to whatever OpenTofu backend and providers the `.tf` files' own configuration targets (e.g. a remote state backend, cloud provider APIs) — this plugin does not manage or validate that connectivity itself.
- No plugin-specific environment variables are read by the plugin's own Go code.

## Authentication

The plugin does not integrate with any secret manager or credential provider, and has no config fields of its own for cloud/backend credentials. Every `tofu` subprocess is launched with `os.Environ()` (the piped process's own environment) plus the configured `commandEnvs`, so any credentials already present in the piped host's environment (e.g. `AWS_ACCESS_KEY_ID`, `GOOGLE_APPLICATION_CREDENTIALS`) are passed straight through to `tofu`. Beyond that, authentication to whatever backend/provider the `.tf` files declare is entirely OpenTofu's own responsibility (environment variables, `provider`/`backend` blocks, credential files, etc.).

`vars` (both deploy-target and application scope) are passed to `tofu` as literal `-var=key=value` command-line arguments, so values placed there — including anything sensitive — may be visible to other processes on the piped host that can read that process's command line (e.g. via `ps`).

## Examples

### Piped Deploy Target

```yaml
kind: Piped
spec:
  plugins:
    - name: opentofu
      port: 7002
      url: file:///path/to/pipecd-plugin-opentofu
      deployTargets:
        - name: my-target
          config:
            vars:
              - "region=us-east-1"
```

### QuickSync application

The application directory should contain the `.tf` files describing the desired infrastructure.

```yaml
apiVersion: pipecd.dev/v1beta1
kind: Application
spec:
  name: my-infra
  plugins:
    opentofu: {}
```

Without an explicit `pipeline`, QuickSync runs `OPENTOFU_APPLY` directly against the `.tf` files in the application directory.

### Pipeline with an explicit plan step

```yaml
apiVersion: pipecd.dev/v1beta1
kind: Application
spec:
  name: my-infra
  plugins:
    opentofu:
      workspace: production
      openTofuVersion: "1.9.1"
      varFiles:
        - "envs/production.tfvars"
  pipeline:
    stages:
      - name: OPENTOFU_PLAN
        with:
          exitOnNoChanges: true
      - name: OPENTOFU_APPLY
```

`OPENTOFU_PLAN` logs the pending diff and, with `exitOnNoChanges: true`, stops the pipeline early if there is nothing to apply. `OPENTOFU_APPLY` then re-runs `tofu plan`/`apply` independently, so its result can differ if the target state changed between the two stages.

## Troubleshooting

- **`Failed to initialize OpenTofu command`**: wraps a failure from downloading/installing the `tofu` binary, `tofu init`, or workspace selection — check the error text logged alongside it.
- **`failed to select workspace ... You might need to create the workspace before using by command "opentofu workspace new <name>"`**: `workspace` in the application config must already exist; this plugin does not create workspaces.
- **`OPENTOFU_ROLLBACK` fails with `Unable to determine the last deployed commit to rollback...`**: there is no previous deployment to roll back to (`RunningDeploymentSource.CommitHash` is empty) — this is expected on a first deployment.
- **`ExecuteStage` returns `unsupported stage`**: the stage name in the pipeline doesn't match `OPENTOFU_PLAN`, `OPENTOFU_APPLY`, or `OPENTOFU_ROLLBACK` exactly.
- **`DetermineVersions` logs `unable to determine target versions` and reports version `unknown`**: no `.tf` files were found in the top level of the application directory, or none of them contain a `module` block. Note that `LoadOpenTofuFiles` only scans the top-level directory, not subdirectories.
- **Plan stage fails with `unable to parse OpenTofu plan result` / `unable to parse plan output`**: the `tofu plan` output didn't match the expected `Plan: ... to add, ... to change, ... to destroy.` or `Changes to Outputs:` text. This can happen if a given `openTofuVersion` changes that output format from what `parsePlanResult`'s regex expects.
- **A configured `driftDetectionEnabled` value appears to have no effect**: this is expected — the field is declared but not read by any code in this plugin (see [Limitations](#limitations)).

## Development

- Module: `github.com/pipe-cd/community-plugins/plugins/opentofu` (Go 1.24.3).
- Build: `make build/go PLUGINS=opentofu` from the repository root (or `go build ./...` inside this directory).
- Lint: `make lint/go MODULES=./plugins/opentofu` from the repository root.
- [Makefile](Makefile) includes the shared `Makefile.common` and does not currently override any targets for this plugin.
- Before submitting a PR, run `make precommit` from the repository root (lint, build, test, and sync of the plugins list/CODEOWNERS), and sign off commits per the [DCO requirement](/CONTRIBUTING.md#license-on-contribution).

## Testing

Unit tests exist for:

- `deployment/initialize_test.go` — `mergeVars` (including a case documenting, via a `// TODO`, that duplicate variable names are not currently deduplicated).
- `deployment/plugin_test.go` — `FetchDefinedStages`, `BuildPipelineSyncStages`, `BuildQuickSyncStages`.
- `provider/opentofu_test.go` — the plan-output regex, `parsePlanResult`, and `PlanResult.Render()`.
- `provider/module_test.go` — `LoadOpenTofuFiles` and `FindArtifactVersions` against the HCL fixtures under `provider/testdata/`.
- `toolregistry/registry_test.go` — `Registry.OpenTofu`, which downloads a real OpenTofu `1.9.1` release via the SDK's `toolregistrytest` package and runs `tofu version` against it; this test needs network access.

There are currently no tests for `executePlanStage`/`executeApplyStage`/`executeRollbackStage`, `initOpenTofuCommand`/`selectWorkspace`/`showUsingVersion`, the `Plugin.ExecuteStage`/`DetermineVersions`/`DetermineStrategy` methods, or the `provider.OpenTofu` methods that actually invoke the `tofu` binary (`Init`, `SelectWorkspace`, `Apply`) — only plan-output parsing/rendering and stage-building logic are covered.

Run with `go test ./...` inside this directory, or `make test/go PLUGINS=opentofu` / `make precommit` from the repository root.

## Limitations

- No LiveState plugin, PlanPreview plugin, or Prune logic is implemented — only deployment stages (`sdk.WithDeploymentPlugin`) are registered.
- `DeployTargetConfig.DriftDetectionEnabled` is declared (with the doc comment noting it is "a temporary option because drift detection is buggy and has performance issues") but is never read by any code in this plugin — drift detection is not implemented, and the field currently has no effect.
- `ApplicationConfigSpec.Validate()` is a `// TODO` stub that always returns `nil` — no application config validation is performed.
- `DetermineStrategy` is a stub returning `(nil, nil)`; the plugin has no OpenTofu-specific deployment strategy logic and defers entirely to piped's built-in heuristics.
- `mergeVars` does not validate or deduplicate variable names across deploy-target and application scope (explicit `// TODO` in the code); on a name collision, both `-var` flags are passed to `tofu`, with the application-scope one appended last.
- `OPENTOFU_PLAN` does not save a plan file (no `-out`); its reported diff can go stale before `OPENTOFU_APPLY` independently re-plans and applies.
- `PlanResult.Render()` (a plan-diff pretty-printer) and the exported `GetExitCode` helper are implemented but not called by any stage — stage logs show the raw `tofu` CLI output instead.
- `LoadOpenTofuFiles` only scans the top level of the application directory (not recursive), so `.tf` files in subdirectories are not considered when determining artifact versions.
- No secret-reference mechanism exists in this plugin's own config; credentials for the OpenTofu backend/providers must come from the piped host's own environment or the `.tf` files' configuration, and `vars` values are passed to `tofu` as literal CLI arguments (see [Authentication](#authentication)).
- `OPENTOFU_ROLLBACK` re-applies the `.tf` files from the previously running deployment source; it does not use a state snapshot/backup, so correctness depends on the OpenTofu backend's state reconciling to that prior configuration.
- No automated tests exist yet for stage execution (`executePlanStage`/`executeApplyStage`/`executeRollbackStage`), the shared `initOpenTofuCommand` helper, or the `provider.OpenTofu` methods that actually shell out to `tofu` (`Init`, `SelectWorkspace`, `Apply`).
- The plugin is at the **In Development** stability level; breaking changes are possible.
