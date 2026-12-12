# Automatic profile updates

The workflow checks the public PRs listed in `contributions.json` and looks
for new merges in the same repositories. It is scheduled for minute 17 of each
hour and can also be run from the Actions tab. GitHub may delay scheduled runs
and search indexing. The workflow uses the repository's built-in `GITHUB_TOKEN`.

- Merged PRs appear under their project in the main contribution list.
- Open PRs remain in the expandable list, whose count is recalculated.
- PRs closed without merging are omitted, but stay in the configuration so a
  later reopening is detected.
- Only content between the two contribution markers is generated. The bio,
  education, award, and closing sentence remain manually editable.
- If a request fails or search returns incomplete results, the README is left unchanged. The next scheduled run
  retries. Runs with no display changes create no commit.

With `discover_merged` enabled, search is limited to public PRs authored by
the owner in repositories already listed in `pull_requests`. Personal projects
and coursework are outside that list. A newly merged PR uses its GitHub title
with the conventional commit prefix removed. To feature an open PR, add a new
project, or customize a title, add an entry to `pull_requests`. Explicit entries
take precedence. Set `discover_merged` to `false` to use only those entries.

Local checks (Node.js 24):

```sh
node --test .github/scripts/update-contributions.test.mjs
node .github/scripts/update-contributions.mjs --check
```

GitHub disables scheduled workflows in public repositories after 60 days without
repository activity. If that happens, re-enable this workflow in the Actions tab.
See [GitHub's schedule documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).
