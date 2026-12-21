---
name: cron-and-timers
description: "Schedule jobs that fail loudly, not silently."
---

# Cron and Systemd Timers

Schedule jobs that fail loudly, not silently.

## Workflow

1. Use absolute paths; cron has a minimal environment.
2. Capture output to a log and alert on non-zero exit.
3. Add locking so overlapping runs cannot corrupt each other.
4. Prefer systemd timers when you need journal logging and dependencies.
5. Test the exact command as the job user before scheduling it.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.
