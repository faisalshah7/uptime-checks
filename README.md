# Uptime checks

Every 10 minutes GitHub Actions asks these addresses for a page:

| Site | Addresses |
|---|---|
| FactSync | https://factsync.faisalshah.in/ and `/api/v1/health` (must report ok) |
| Atrium | https://crm.faisalshah.in/login and `/health` (must report its database up) |
| faisalshah.in | https://faisalshah.in/ and `/tools/` |
| LocalDemand | https://localdemand.in/ and `/api/status` (must report its database and data service up) |

If any does not answer with 200 (and the expected text, where one is set) after three tries 20 seconds apart, the run fails and GitHub emails the repository
owner. The run's log says which address is down.

- Emails go to the address on the GitHub account, while **Settings → Notifications → Actions** has email on
  and "Only notify for failed workflows" ticked (GitHub's default).
- A long outage sends one email per failed run, about six an hour.
- To test the alert: **Actions → uptime → Run workflow**, with an address that fails.
- To add a site, add its addresses to `URLS` in `.github/workflows/uptime.yml`; `address|text` also requires the page to contain the text.
- A monthly commit keeps GitHub from pausing the schedule.

Nothing here is secret: it only contains public addresses.

## Atrium server checks

Atrium's server also checks itself every 5 minutes and publishes the result at
https://crm.faisalshah.in/ops-status as true or false per check:

| Check | Fails when |
|---|---|
| backup | the nightly backup has not finished in 26 hours, or its newest file is empty |
| sheetSync | a linked Google Sheet has failed 5 times in a row, or a sync run is stuck for 30 minutes |
| appBackups | the newest backup run started from the app in the last 48 hours failed |
| errors | the API logged 5 or more errors in the last hour |
| containers | a container is stopped or unhealthy, or restarted on its own in the last 2 hours |
| disk | the server's disk is 85% full or more |

The `ops` workflow reads that address once an hour. It fails, and GitHub emails, when a check is
false or the result is more than 25 minutes old (the monitor itself has stopped). The reason for
a failed check is in `/var/log/atrium-monitor.log` on the server.
