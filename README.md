# Laptop location

This repository contains my laptop's location, updated approximately every hour.

The latest location is stored in [`location.json`](location.json). It comes from macOS Location Services and includes coordinates, accuracy, and timestamps.

A Docker container runs the hourly cron job and overwrites the same file on each update. Updates require the laptop to be awake, Docker Desktop to be running, an internet connection, and Location Services permission.

## Daily server check

[Daily server check](.github/workflows/server-check.yml) runs once a day at 00:17 UTC (04:17 Dubai time), or manually from the Actions tab. The Ubuntu runner includes Git, and the workflow sets up Python 3.13, clones the `main` branch of [yohimik/dockerfiles](https://github.com/yohimik/dockerfiles), and runs `images/laptop-location-server/function/main.py` against this repository. Each run uses the latest server source from that branch.

Add a `REPOSITORY_TOKEN` [Actions secret](https://github.com/yohimik/last-messages/settings/secrets/actions) containing a fine-grained GitHub token scoped to `yohimik/last-messages`, with **Administration: read and write** and **Metadata: read** permissions. The default workflow token cannot change repository visibility. Keep the token valid for the intended monitoring period.

After strictly more than 30 days without a repository push, the server makes this repository and its history public. After confirming public visibility, the workflow disables itself using its own workflow token. Failed checks retain the schedule for the next daily attempt. To resume after completion, re-enable the workflow in Actions. GitHub scheduled runs can be delayed.
