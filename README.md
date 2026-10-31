# Laptop location

This repository contains my laptop's location, updated approximately every hour.

The latest location is stored in [`location.json`](location.json). It comes from macOS Location Services and includes coordinates, accuracy, and timestamps.

A Docker container runs the hourly cron job and overwrites the same file on each update. Updates require the laptop to be awake, Docker Desktop to be running, an internet connection, and Location Services permission.
