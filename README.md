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
