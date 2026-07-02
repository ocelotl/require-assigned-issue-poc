# require-assigned-issue-poc

Test bed for the `require-assigned-issue` GitHub Actions workflow proposed in
https://github.com/open-telemetry/opentelemetry-python/pull/5386.

The workflow auto-closes PRs that don't reference an issue the author is
assigned to. See `.github/workflows/require-assigned-issue.yml`.

## Testing locally

To test the workflow locally, open a PR against this repo and observe
whether the `require-assigned-issue` check closes it based on issue
linkage and assignment.
