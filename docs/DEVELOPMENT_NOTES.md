# Development Notes

Last updated: 2026-07-25

## What changed in the UI/plots

- Remove long licks control moved below the microstructure stats table.
- Graph heights were reduced to a more compact layout.
- First-n ILIs slider alignment behavior was fixed by using a matching spacer in the adjacent graph column only when needed.
- Plot styling was modernized:
  - cleaner grid/axis defaults
  - updated colorway
  - plot background set to white to match app background
- Weibull observed data is now rendered as a staircase step line (not circle markers).

## Dependency/deployment decisions

- Dash was updated to 4.4.1.
- Azure staging deploy installs dependencies from requirements.txt.
- requirements.txt is treated as deployment source of truth.
- environment.yml was aligned to reduce drift:
  - dash-bootstrap-components >= 1.5.0
  - trompy >= 0.17.1

### Dependency maintenance

- Dependabot checks pip requirements and GitHub Actions monthly. Review and test
  its pull requests; merging them does not by itself update a running deployment.
- The Dependency maintenance workflow audits a fresh Python 3.12/Linux
  resolution of `requirements.txt` on relevant pull requests and monthly. Every
  two months, it mentions @jaimemcc in a reminder issue, creating one or
  commenting on an existing open reminder. A manual run also sends a reminder.
- To receive reminder emails, enable email delivery for participating and
  mentioned notifications in [GitHub notification settings](https://github.com/settings/notifications)
  and ensure the repository is not ignored or muted. GitHub sends the email;
  the workflow does not send email directly.
- Relevant pull requests also install the requirements and run calculation and
  app smoke tests with Python 3.11 and 3.12. Review Dependabot minimum-version
  updates against these checks before merging.
- Enable the dependency graph, Dependabot alerts, and Dependabot security
  updates in the repository's Code security settings. An administrator may
  need to enable them. Configure GitHub notifications to receive the reminder
  and alerts.
- The audit does not inspect the versions already installed in Azure, or
  `environment.yml` and `pixi.lock`. Those environments need separate review
  and updates. Since deployment requirements use lower bounds rather than a
  lockfile, a fresh resolution may differ from the running deployment.
- Updating an environment file does not upgrade an existing installation.
  Update or recreate local environments and redeploy after reviewing changes.
- Scheduled workflows must be present on the default branch and can be disabled
  after repository inactivity. Check the Actions tab if reminders stop.

## Future continuation checklist

1. If continuing visual polish, tune one area at a time:
   - graph grid/axis contrast
   - color accents
   - table/control styling
2. If adding dark mode later, do it in two phases:
   - phase 1: app background + Plotly theme toggle
   - phase 2: controls/tables/tooltips polish
3. Before each release/deploy, run a smoke check:
   - upload and parse sample files
   - confirm all five core graphs render and update
   - confirm results table append and export still work

## Files touched in this phase

- layout.py
- callbacks/data_callbacks.py
- callbacks/graph_callbacks.py
- requirements.txt
- environment.yml
- CHANGELOG.md
