# .github

Org-wide defaults for the [`mod-sod`](https://github.com/mod-sod) organization.
GitHub serves these to any repo in the org that doesn't supply its own.

- **`profile/README.md`** — the org profile page shown at
  [github.com/mod-sod](https://github.com/mod-sod).
- **`.github/ISSUE_TEMPLATE/`**, **`.github/PULL_REQUEST_TEMPLATE.md`** — default
  issue forms and PR checklist. A repo's own templates always take precedence; these
  are the fallback for repos without them (the class skeletons keep their own
  class-specific ones).

Edit here once and every repo without its own copy inherits the change. Note: this
mechanism covers **community-health files only** — it does not share Actions
workflows (those use reusable `workflow_call` workflows instead) or code.
