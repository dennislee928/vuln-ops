# vuln-ops

Private operations repo for the [Vuln Sentinel](https://github.com/marketplace/actions/vuln-sentinel) action (`dennislee928/vuln-sentinel`).

- `reports/{date}.md`: the daily intel report and the exposure status of every repository I own or reach through my orgs
- `archive/{date}/`: a day's report, advisories, findings and resolution metrics, moved here once all its findings are resolved
- `state/findings.json`: tracked findings across days
- Private repositories are out of scope for fixes: their CI can't run on this account's Actions plan. The bot only remediates public repos (`fix-bot.yml` skips anything else). This repo is private too, so these workflows can't start on the current plan.
- Report-only: these workflows run with `dry-run`, so a personal token never writes to GitHub. Per-package issues and fix PRs (with dennislee928 as **reviewer**) come from `vuln-sentinel-fix-bot[bot]` via [`dennislee928/vuln-sentinel` fix-bot.yml](https://github.com/dennislee928/vuln-sentinel/blob/main/.github/workflows/fix-bot.yml), which also verifies after you merge.

Workflows: `daily.yml` (01:00 UTC, the full pipeline) and `verify.yml` (every 4 h: re-check, archive).
Secrets: `SENTINEL_TOKEN` (classic PAT: repo, workflow, read:org); optionally `NVD_API_KEY`, `VULNERS_API_KEY`, `ATTACKERKB_API_KEY`.
