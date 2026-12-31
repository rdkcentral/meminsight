# Automated Release Workflow

Automates main release and hotfix flows via GitHub Actions.

## Workflows

### 1. Component Release (`component-release.yml`)

Triggered manually from the **Actions** tab via `workflow_dispatch`.

#### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `release_version` | Yes | Release version (for example: `5.2.0`, `5.2.0-rc1`) |
| `release_type` | Yes | `main` or `hotfix` |
| `release_mode` | Yes | `approvable` or `auto-complete` (ignored for hotfix) |
| `source_branch` | Hotfix only | Support branch for hotfix (for example: `support/5.0`) |

#### Concurrency

Runs are serialized per release key:

- `component-release-<release_type>-<release_version>`

This prevents two runs for the same version/type from racing on branches/tags.

#### Release Modes

**Main release - auto-complete**
1. Validates version format.
2. Runs `git flow release start` -> changelog -> `release publish` -> `release finish`.
3. Pushes `main`, `develop`, and tags, then deletes `release/<version>` only if it still points at the commit this run published.

**Main release - approvable**
1. Validates version format.
2. Runs `git flow release start` -> changelog -> `release publish`.
3. Creates a PR: `release/<version>` -> `main`.
4. Stops and waits for PR approval.
5. On approval, the second workflow finishes the release.

**Hotfix (always auto-complete)**
1. Requires `source_branch` input.
2. Validates `source_branch` against `^support/[A-Za-z0-9._/-]+$` (so `main`/`develop` are rejected).
3. Creates or reuses `hotfix/<version>` (local or existing on origin) from `source_branch`, updates changelog, merges back into `source_branch` only. A reused hotfix branch is rejected if it contains commits from `main`, `develop` or another `support/*` line.
4. Creates tag `<version>`.
5. Pushes only `source_branch` and tag (`main`/`develop` are not pushed).

### 2. Component Release Finish On Approval (`component-release-finish-on-approval.yml`)

Triggered on approved review for `release/*` PRs targeting `main`.

#### What it does
1. Verifies PR review decision is `APPROVED`.
2. If tag `<version>` already exists: treats the release as finished only when the approved commit is already on `main`; otherwise fails (for example, the tag was created by a hotfix) and leaves the PR open.
3. Checks out the exact reviewed commit (`review.commit_id`); aborts if `release/<version>` on origin has moved.
4. Runs `git flow release finish` (merge to `main` + `develop`, create tag).
5. Re-checks that the PR is still `OPEN`, still targets `main`, has the same head commit and is still `APPROVED`, then pushes `main`, `develop`, and tags.
6. Deletes remote `release/<version>` branch only if it still points at the approved commit (commits pushed after approval are preserved).
7. Closes the release PR only after the release is confirmed finished.

## Authentication and Secrets

Both workflows use:

- `RDKCM_DEPLOY_KEY`: SSH private key used by checkout and git push operations.
- `github.token`: built-in GitHub Actions token used by `gh` API/CLI calls.

Why `github.token`:

- It is automatically provided for each workflow run.
- It avoids introducing a custom repository secret for API access.
- It works with the workflow permissions already declared in these jobs.

## Failure Cleanup Safety

On failure, cleanup only removes refs created by the current run:

- Deletes the local tag only if the run created it. Remote tags are never deleted: pushes are atomic, so a failed publish never creates the remote tag, and deleting it could remove a release published by another run.
- Deletes remote `release/<version>` only if this run successfully published it, and only if it still points at the commit this run pushed (`--force-with-lease`). An existing release branch from another run is never deleted.
- `hotfix/<version>` is never pushed, so no remote hotfix cleanup is needed.
- Skips cleanup if repository checkout is unavailable.

## Prerequisites

### Repository Settings

- **Settings -> Actions -> General -> Workflow permissions**: set to **Read and write permissions**.
- **Settings -> Actions -> General**: enable **Allow GitHub Actions to create and approve pull requests**.

### Branch Protection

- For approvable flow: enforce required PR reviews on `main` (release PRs target `main`; without a review rule `reviewDecision` stays empty and the release never finishes).
- Both main-release modes push directly to `main` and `develop`; hotfix pushes directly to `support/*`. The `RDKCM_DEPLOY_KEY` deploy key must have write access and bypass rights in branch protection / repository rules for `main`, `develop`, and `support/*`.

## Version Format

Accepted examples:

- `5.2.0`
- `5.2.0-rc1`
- `5.2.0v1`
- `5.2.0.beta2`

Rule: `major.minor.patch` digits with optional suffix.
