# Security hardening applied

This is a security-focused patch. It does not attempt to improve chart-answer accuracy.

## Changes

- **No third-party dashboard token target:** the dashboard no longer hardcodes another person's repository. `index.html` ships with `ga6-repository` set to `OWNER/REPO`; configure it to a repository you own before enabling GitHub controls. Until then, token controls remain disabled.
- **Short-lived dashboard token storage:** the GitHub token is stored only in `sessionStorage`, old `localStorage` copies are removed, the “remember on this device” option is removed, and only fine-grained `github_pat_` tokens are accepted.
- **Restricted outbound hosts:** the watcher only permits HTTPS requests to the official GA6, GitHub API, and Google Generative Language API hosts. HTTP loopback endpoints are allowed only when `GA6_TESTING=1` is explicitly set by the test harness.
- **Redirect protection:** authenticated outbound requests block cross-origin redirects so authorization headers or chart secrets are not forwarded to another host.
- **Configuration validation:** validates the assessment query shape, expected question ID, repository name, and base URL origins before the watcher runs.
- **GitHub Actions pinning:** `actions/checkout` and `actions/setup-python` are pinned to immutable commit SHAs.
- **Safer repository defaults:** `check.sh` requires an explicit user-owned `REPO` and no longer defaults to the original author's repository/dashboard. Dashboard checks run only when an HTTPS `PAGE_URL` is explicitly supplied.
- **Secret hygiene:** `.gitignore` now excludes environment files, credentials, browser profiles and local runtime artifacts. Documentation now says not to paste secrets into AI chat and to inspect downloaded installer scripts before executing them.

## Required setup after unpacking

1. Create/use your own repository; do not enter credentials into another person's dashboard.
2. Edit the `ga6-repository` meta tag in `index.html` to your own `OWNER/REPO`.
3. Store `GA6_QUERY`, GitHub credentials, and optional AI keys in your host's secret store, never in tracked files or chat.
4. Run `python -m py_compile dump_chart.py watchdog.py tests/test_watcher.py`, `node --check app.js`, and `bash -n check.sh deploy/aws/ga6-set-link.sh deploy/aws/ga6-set-claude-token.sh`.

## Remaining security considerations

- The optional Claude Code CLI is installed by package name in the workflow and its version is not locked by this patch. Review and pin the version using a verified release before high-assurance use.
- Public `logs.txt`, `events.json`, `status.json`, `report.json`, and `extract.txt` are intentionally used by the dashboard/grader workflow. Continue checking them for personal data and secrets before publication.
- This is a focused hardening pass, not a complete third-party dependency audit or cloud-configuration audit.
