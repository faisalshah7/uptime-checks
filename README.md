# FactSync uptime check

Every 10 minutes GitHub Actions asks https://factsync.faisalshah.in and its health endpoint for a page. If either
does not answer with 200 after three tries a minute apart, the run fails and GitHub emails the repository owner.

- Emails go to the address on the GitHub account, while **Settings → Notifications → Actions** has email on
  and "Only notify for failed workflows" ticked (GitHub's default).
- A long outage sends one email per failed run, about six an hour.
- To test the alert: **Actions → uptime → Run workflow**, with an address that fails.
- A monthly commit keeps GitHub from pausing the schedule.

Nothing here is secret: it only contains the public address of the site.
