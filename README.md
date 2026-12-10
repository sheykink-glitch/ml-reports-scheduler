# Public scheduler for private ml-reports

GitHub Free often does **not** fire `on.schedule` inside **private** repositories.
This **public** repo runs the cron and calls `workflow_dispatch` on `sheykink-glitch/ml-reports`.

Daily ML link monitor: **13:00 Europe/Moscow** (`0 10 * * *` UTC) on the send day (day after conversion). If GitHub starts the job before 13:00 MSK (delayed cron past midnight), the dispatcher passes **yesterday** as the send day so the sheet is not filled with zeros. Column A in the sheet is conversion date (send day minus 1).

## Secret

Set Actions secret `DISPATCH_TOKEN` to a classic PAT / fine-grained token with access to private repo `ml-reports` (`actions: write` / `workflow`).

## Inactivity

GitHub disables `on.schedule` in a public repository after 60 days without a commit (`disabled_inactivity`). Workflow `keepalive.yml` commits every Monday so the Tuesday trigger stays enabled.
