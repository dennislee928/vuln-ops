# vuln-ops

Private operations repo for [vuln-sentinel](https://github.com/BabyGrootCICD/cve_validator_patcher).

- `reports/{date}.md`: the daily intel report and the exposure status of every repository I own or reach through my orgs
- `archive/{date}/`: a day's report, advisories, findings and resolution metrics, moved here once all its findings are resolved
- `state/findings.json`: tracked findings across days
- Daily tracker issues are opened in this repo; per-package issues and fix PRs go to the affected repos.

Workflows: `daily.yml` (01:00 UTC, the full pipeline) and `verify.yml` (every 4 h: merge green PRs, re-check, archive).
Secrets: `SENTINEL_TOKEN` (classic PAT: repo, workflow, read:org); optionally `NVD_API_KEY`, `VULNERS_API_KEY`, `ATTACKERKB_API_KEY`.
