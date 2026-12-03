# CronBeat Heartbeat action

Get an alert when a **scheduled GitHub Actions workflow doesn't run**. Scheduled runs can be delayed or dropped under load, and in public repositories they are disabled after 60 days without activity. A failed run emails you; a run that never starts doesn't. This action sends a heartbeat to [CronBeat](https://yeogreenji.github.io/cronbeat/) at the end of your job. If the heartbeat doesn't arrive on time, CronBeat alerts you on Slack, Discord or your phone (ntfy).

## Setup (2 minutes)

1. Open [CronBeat](https://yeogreenji.github.io/cronbeat/#app), create a check (free, no signup) with the same period as your schedule and a grace time of 30–60 minutes.
2. Copy the check's ping key and save it as a repository secret named `CRONBEAT_KEY`.
3. Add two steps at the end of the job:

```yaml
on:
  schedule:
    - cron: "17 3 * * *"
jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - run: ./backup.sh
      - uses: yeogreenji/cronbeat-action@v1
        if: success()
        with:
          key: ${{ secrets.CRONBEAT_KEY }}
      - uses: yeogreenji/cronbeat-action@v1
        if: failure()
        with:
          key: ${{ secrets.CRONBEAT_KEY }}
          status: fail
```

| Situation | What you get |
|---|---|
| Run skipped, dropped or schedule disabled | "DOWN" alert after the grace period |
| Job fails | "DOWN" alert right away |
| Job recovers | "UP" message |

## Inputs

| Name | Required | Default | Notes |
|---|---|---|---|
| `key` | yes | | CronBeat ping key |
| `status` | no | `success` | `success`, `fail` or `start` |

Free plan: 20 checks, checked every minute. More: [guide](https://yeogreenji.github.io/cronbeat/github-actions/).

MIT License.
