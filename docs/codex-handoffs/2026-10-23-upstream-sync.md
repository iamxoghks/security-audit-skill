# Fork upstream synchronization

- Authorized: 2026-10-23. Public fork `iamxoghks/security-audit-skill` of `cloudflare/security-audit-skill`.
- Goal: keep fork `main` up to date with upstream `main`, preserving fork-only commits.
- Workflow: `.github/workflows/sync-upstream.yml`; hourly at minute 17 (UTC) and manual `workflow_dispatch`.
- Uses the GitHub-hosted runner's preinstalled `gh` and `jq`, with job-scoped `contents: write` and the ephemeral `GITHUB_TOKEN`. No checkout, third-party action, personal access token, or target-code execution.
- Validates the fork parent and default branch, then calls GitHub's non-force `merge-upstream` API. A conflict or permission error fails the job without intentionally discarding fork changes.

## Verification and current status

After setup, enable the workflow, dispatch it once, and check its conclusion and logs. Verify that upstream `main` is an ancestor of fork `main` and that this workflow remains present. The fork will be ahead by its own setup commit; equal HEAD hashes are not required.

A successful run with no upstream changes validates authentication and the current no-op API path, not future conflicting merges or workflow-file updates.

## Limits and recovery

- GitHub schedules may be delayed or dropped. This is hourly polling, not immediate push-event mirroring.
- GitHub may disable scheduled workflows in a public repository after 60 days with no repository activity. Successful no-op runs must not be assumed to prevent this. Re-enable via `gh workflow enable sync-upstream.yml --repo iamxoghks/security-audit-skill`, then run it manually.
- If upstream starts changing `.github/workflows`, the built-in token's workflow-modification restriction may block synchronization. Review the change and sync manually with an appropriately authorized user; do not add a broad personal token automatically.
- If a merge conflict occurs, resolve it manually while preserving this workflow. Do not use force-sync or reset unless separately authorized.
- Changes made with `GITHUB_TOKEN` do not automatically trigger normal push workflows. This sync does not run the skill or audit any repository.
- Local copies and locally installed skills are not updated by this repository workflow.

Manual run:

```sh
gh workflow run sync-upstream.yml --repo iamxoghks/security-audit-skill
```

Disable:

```sh
gh workflow disable sync-upstream.yml --repo iamxoghks/security-audit-skill
```

Official references:

- https://docs.github.com/en/rest/branches/branches#sync-a-fork-branch-with-the-upstream-repository
- https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule
- https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows
- https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow
